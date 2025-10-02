# 🧩 AZ-204 – Ściąga wzorców projektowych (cloud-native)

Krótka, praktyczna ściąga najczęściej wykorzystywanych **wzorców w Azure** z mapowaniem na usługi i tipami implementacyjnymi w C#/.NET.

---

## 1) Retry z wykładniczym narastaniem (Exponential Backoff + Jitter)
**Kiedy**: Nietrwałe błędy sieciowe/429/5xx.  
**Azure**: Wszystkie SDK (`Azure.*`), App Service, Functions, Storage, Cosmos DB, Service Bus.  
**C#**:
```csharp
// Polly: Install-Package Polly
var jitter = new Random();
var retry = Policy
  .Handle<HttpRequestException>()
  .OrResult<HttpResponseMessage>(r => (int)r.StatusCode >= 500 || r.StatusCode == (HttpStatusCode)429)
  .WaitAndRetryAsync(5, i => TimeSpan.FromSeconds(Math.Pow(2, i)) + TimeSpan.FromMilliseconds(jitter.Next(0, 250)));
```
**Pułapki**: Brak limitu czasu (Timeout), *thundering herd* bez jittera, brak logowania.  
**Checklist**: retry + timeout + jitter + telemetry (App Insights).

---

## 2) Circuit Breaker (bezpiecznik)
**Kiedy**: Niestabilne usługi zależne powodują kaskady błędów.  
**Azure**: APIM (polityki), Functions/ASP.NET (Polly).  
**C#**:
```csharp
var breaker = Policy
  .Handle<Exception>()
  .CircuitBreakerAsync(handledEventsAllowedBeforeBreaking: 5, durationOfBreak: TimeSpan.FromSeconds(30));
```
**Pułapki**: Zbyt czuła konfiguracja = częste otwarcia.  
**Checklist**: metryki otwarć, fallback, health-checki zależności.

---

## 3) Bulkhead (grodzie)
**Kiedy**: Izoluj pule zasobów dla różnych funkcji, by awaria jednego nie zablokowała wszystkich.  
**Azure**: Oddzielne plany App Service, osobne Function Apps, partycjonowanie w Service Bus.  
**C#**: Limit równoległości (semafory), osobne `HttpClientFactory` dla usług.

---

## 4) Queue-Based Load Leveling (wygładzanie obciążenia kolejką)
**Kiedy**: Skoki ruchu, wolne operacje I/O.  
**Azure**: **Service Bus Queue/Topic**, **Storage Queue**, **Event Grid → Queue**.  
**Implementacja**: Producent wrzuca do kolejki, konsumenci skalują się automatycznie (Functions trigger).  
**Pułapki**: Brak idempotencji i DLQ.  
**Checklist**: retry, DLQ, idempotentne handlery, metryki długości kolejki.

---

## 5) Competing Consumers (rywalizujący konsumenci)
**Kiedy**: Wiele instancji pobiera z jednej kolejki, zwiększa przepustowość.  
**Azure**: Functions (Service Bus trigger, `maxConcurrentCalls`), App Service workers.  
**Uwagi**: Uważaj na porządek przetwarzania (FIFO).

---

## 6) Publisher–Subscriber (Pub/Sub)
**Kiedy**: Luźne powiązanie nadawców i wielu subskrybentów.  
**Azure**: **Service Bus Topics**, **Event Grid (push, filtrowanie)**, **Event Hubs (streaming)**.  
**Dobór**: Event Grid – integracje zdarzeń; Service Bus – biznesowe wiadomości; Event Hubs – telemetry/stream.

---

## 7) Fan-out / Fan-in
**Kiedy**: Równoległe zadania i agregacja wyników.  
**Azure**: **Durable Functions** (orchestrator + activity), Batch.  
**Pułapki**: Limity czasu orchestratora, duży stan.  
**Checklist**: dbać o *determinism* orchestratora, trzymać stan lekki.

---

## 8) CQRS (Command Query Responsibility Segregation)
**Kiedy**: Różne profile odczytu/zapisu, duża skala zapytań.  
**Azure**: Write → Service Bus/Event Grid → write model; Read → Cosmos DB (materialized view).  
**Pułapki**: Eventual consistency.  
**Checklist**: Idempotentne komendy, projekcje dla read modelu.

---

## 9) Event Sourcing
**Kiedy**: Audyt, odtwarzanie stanu z logu zdarzeń.  
**Azure**: Event Store (np. Azure Table/Cosmos), Event Hubs/Service Bus + magazyn.  
**Pułapki**: Migracje schematu zdarzeń, rozrost logu.  
**Checklist**: wersjonowanie zdarzeń, snapshoty.

---

## 10) Saga – Orchestration vs Choreography
**Kiedy**: Długie transakcje rozproszone bez 2PC.  
**Azure**: **Durable Functions (orchestrator)**, ewentualnie choreografia przez Event Grid/Service Bus.  
**Pułapki**: Brak kompensacji.  
**Checklist**: Definiuj kroki kompensujące, idempotencja.

---

## 11) Cache-Aside (lazy loading cache)
**Kiedy**: Odciążenie bazy, szybkie odczyty.  
**Azure**: **Azure Cache for Redis**.  
**C#**:
```csharp
var cacheKey = $"user:{id}";
var cached = await redis.StringGetAsync(cacheKey);
if (cached.IsNullOrEmpty)
{
    var user = await db.GetUserAsync(id);
    await redis.StringSetAsync(cacheKey, JsonSerializer.Serialize(user), TimeSpan.FromMinutes(5));
    return user;
}
return JsonSerializer.Deserialize<User>(cached);
```
**Pułapki**: Cache stampede – użyj *locking* lub *request coalescing*.  
**Checklist**: TTL, invalidacja, rozmiar kluczy.

---

## 12) Strangler Fig (dławik)
**Kiedy**: Stopniowa migracja monolitu do mikroserwisów.  
**Azure**: **API Management** jako fasada/proxy + routowanie do nowych/legacy endpointów.  
**Pułapki**: Podwójne źródła prawdy.  
**Checklist**: Telemetria ruchu, testy A/B.

---

## 13) Blue‑Green / Canary Releases
**Kiedy**: Bezpieczne wdrożenia.  
**Azure**: **App Service deployment slots**, **Traffic Splitting w APIM/Front Door**, **AKS** z rollout strategy.  
**Checklist**: smoke tests, automatyczny rollback, alerty.

---

## 14) Feature Flags
**Kiedy**: Włączanie funkcji bez deployu.  
**Azure**: **Azure App Configuration + Feature Management**.  
**C#**: `Microsoft.FeatureManagement`.  
**Checklist**: domyślne wartości, telmetria użycia flag.

---

## 15) Idempotent Consumers & Exactly‑Once (praktycznie: at‑least‑once + idempotencja)
**Kiedy**: Przetwarzanie komunikatów, które mogą być dostarczone wielokrotnie.  
**Azure**: **Service Bus** (at-least-once), **Event Grid** (co najmniej raz).  
**C#**: Deduplication key, *upsert*, *MERGE*, transakcyjny outbox/inbox.  
**Pułapki**: Założenie „exactly once” – w praktyce unikaj.

---

## 16) Transactional Outbox (+ Inbox)
**Kiedy**: Publikuj zdarzenia atomowo wraz z zapisem do bazy.  
**Azure**: DB (SQL/Cosmos) tabela *outbox* → procesor wysyłający do Service Bus/Event Grid.  
**Checklist**: znacznik przetworzenia, retry, idempotencja po stronie konsumenta.

---

## 17) Dead‑Lettering & Poison Message Handling
**Kiedy**: Nieprzetwarzalne wiadomości.  
**Azure**: **Service Bus DLQ**, **Event Grid dead-letter** (Storage).  
**Checklist**: alerty na DLQ, procedura reprocess, limity retry.

---

## 18) Throttling & Backpressure
**Kiedy**: Ochrona przed przeciążeniem.  
**Azure**: **APIM** (polityki limitów), **Functions** (concurrency), **Front Door/WAF**.  
**C#**: Token Bucket, SemaphoreSlim.

---

## 19) Health Endpoint Monitoring
**Kiedy**: Szybka diagnoza stanu aplikacji i zależności.  
**Azure**: **App Service Health Checks**, **AKS liveness/readiness**, **Application Insights availability tests**.  
**C#**: `AspNetCore.Diagnostics.HealthChecks`.  
**Checklist**: osobne checki dla zależności (DB, queue, blob).

---

## 20) Sekrety i konfiguracja
**Kiedy**: Bezpieczne przechowywanie tajemnic/ustawień.  
**Azure**: **Key Vault**, **Managed Identity**, **App Configuration**.  
**C#**:
```csharp
builder.Configuration.AddAzureAppConfiguration(options =>
    options.Connect(new Uri(appConfigUrl), new DefaultAzureCredential())
           .ConfigureRefresh(r => r.Register("Sentinel", refreshAll: true)));
```
**Checklist**: brak sekretów w repo, rotacja, tożsamości zarządzane.

---

## 21) Data Partitioning & Sharding (szczególnie Cosmos DB)
**Kiedy**: Skalowanie zapisu/odczytu.  
**Azure**: **Cosmos DB** – dobór klucza partycji, *logical partition < 20GB*.  
**Checklist**: równomierna dystrybucja, zapytania *single-partition*.

---

## 22) Eventual Consistency & Read Your Own Writes
**Kiedy**: Modele rozproszone.  
**Azure**: Cosmos DB – poziomy spójności, read modely w CQRS.  
**Checklist**: dokumentuj SLA spójności, *retry with backoff* na odczytach tuż po zapisie.

---

## 23) Twelve‑Factor App
**Kiedy**: Dobre praktyki aplikacji chmurowych.  
**Azure**: Containery/App Service/Functions – logi do stdout, stateless, config przez env.  
**Checklist**: build/release/run, immutability, telemetry centralna.

---

## 24) Observability (Traces, Metrics, Logs)
**Kiedy**: Diagnoza i wydajność.  
**Azure**: **Application Insights**, **Azure Monitor**, **Log Analytics** (KQL).  
**C#**: `ILogger`, OpenTelemetry, *correlation IDs*.

---

## 25) Security by Default
**Kiedy**: Minimalizacja powierzchni ataku.  
**Azure**: Private Endpoints, Defender for Cloud, Managed Identity, RBAC.  
**Checklist**: brak kluczy w kodzie, least privilege, audit.

---

# 📌 Szybkie mapowanie usług
- **Kolejki i Pub/Sub**: Service Bus (biznes), Event Grid (integracje), Event Hubs (stream).  
- **Compute**: App Service (PaaS), Functions (serverless), AKS (kontenery).  
- **Dane**: Blob (pliki), Cosmos DB (NoSQL), Azure SQL (relacyjne), Redis (cache).  
- **Front/Proxy**: API Management, Front Door, Application Gateway + WAF.  
- **Konfiguracja/Sekrety**: App Configuration, Key Vault.  
- **Monitorowanie**: App Insights, Azure Monitor, Log Analytics.

---

# ✅ Mini‑checklista wdrożenia produkcyjnego
- [ ] Feature flags + sloty + smoke tests + rollback.  
- [ ] Retry + timeout + circuit breaker + idempotencja.  
- [ ] DLQ + alerty + runbook reprocess.  
- [ ] Health checks + dashboards + SLO/SLI.  
- [ ] Secrets w Key Vault, tożsamości zarządzane.  
- [ ] Autoscaling + limity (APIM/Functions).  
- [ ] Telemetria z korelacją (traceId).  
- [ ] Backup/restore (dane) i DR runbooki.

