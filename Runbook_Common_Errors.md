# 🛠️ Runbook – Najczęstsze błędy w Azure i szybkie rozwiązania (AZ-204)

Praktyczna ściąga do diagnozy i naprawy typowych problemów spotykanych w scenariuszach AZ-204. Używaj razem z Application Insights, Azure Monitor i Log Analytics.

---

## 🔁 Uniwersalny schemat diagnostyczny (PI-O-SEE w pigułce)
1. **Problem**: jaki kod/komunikat? (HTTP, SDK, Azure portal).  
2. **Information**: logi z App Insights (`traces`, `exceptions`, `requests`), `az monitor` metryki, `Activity Log`.  
3. **Options**: retry/backoff, poprawa uprawnień, zmiana konfiguracji, skalowanie.  
4. **Select**: najbezpieczniejsze rozwiązanie z najmniejszym wpływem.  
5. **Execute**: wdrożenie (IaC/CLI), smoke test.  
6. **Evaluate**: metryki po fixie, alert na przyszłość.

---

## 🌐 App Service / ASP.NET Core

### 401/403 – brak dostępu / token/MI
**Objaw**: `401 Unauthorized` lub `403 Forbidden` przy dostępie do API/KV/Storage.  
**Przyczyny**: brak roli RBAC, brak/niepoprawny token OAuth, wyłączone EasyAuth.  
**Naprawa**:
- Włącz **Managed Identity** i nadaj rolę do zasobu (np. `Storage Blob Data Contributor`).  
- Sprawdź audience (aud) i scope w tokenie.  
- Zaktualizuj `AzureAd` settings i redirect URL w AAD.

### 500 – błąd aplikacji
**Szybka ścieżka**: App Service → **Diagnose and Solve Problems** → „Availability and Performance”.  
**Telemetry**: Application Insights → `exceptions` i `requests`.  
**Krok**: sprawdź `WEBSITE_RUN_FROM_PACKAGE`, connection strings (slot settings).

### 503 – brak dostępnego worker’a / scaling
**Naprawa**: powiększ plan (SKU), włącz autoscale, sprawdź **Health Check** endpoint i warmup slotów.

---

## ⚙️ Azure Functions

### Cold start / wolne starty
- **Consumption**: rozważ Premium/Always On, redukuj rozmiar pakietu, trimming publikacji .NET.  
- Pre-warming: Minimal API dla health checka / ping scheduler.

### Queue trigger nie pobiera komunikatów
- Connection string/MI nie ma roli do Storage/Service Bus.  
- Zbyt niska **concurrency** (`extensions.json`) lub włączony **poison message** blokuje.
- Sprawdź DLQ i retry policies.

### Durable Functions – „Non-deterministic behavior”
- Upewnij się, że orchestrator nie używa `DateTime.UtcNow`, I/O, random – tylko **deterministyczne** operacje.

---

## 📦 Storage (Blob/Queue/Table)

### 403 / AuthorizationFailure przy Blob
- Brak roli **Storage Blob Data Reader/Contributor** dla MI.  
- SAS/token wygasł lub brak podpisu.  
**CLI**:
```bash
az role assignment create --assignee <principalId-MI> --role "Storage Blob Data Contributor" --scope <storage-scope>
```

### 409 – konflikt / równoległość
- Użyj ETag/`If-Match` lub generuj unikalne nazwy blobów.  

---

## 📨 Service Bus

### 401/403 – brak uprawnień
- MI potrzebuje roli **Azure Service Bus Data Sender/Receiver**.  
- Sprawdź connection string (Manage vs Listen/Send).

### Duplikaty wiadomości / at-least-once
- Zaimplementuj **idempotencję**: klucz deduplikacji, UPSERT, transakcyjny outbox/inbox.  
**C# (sender)**:
```csharp
var msg = new ServiceBusMessage(body) { MessageId = correlationId };
await sender.SendMessageAsync(msg);
```

### DLQ (dead-letter queue) rośnie
- Włącz alerty, przeglądaj przyczynę (`DeadLetterReason`).  
**CLI**: brak natywnego peek – użyj ServiceBus Explorer lub SDK.  
**C# (peek DLQ)**:
```csharp
var receiver = client.CreateReceiver("queue", new ServiceBusReceiverOptions { SubQueue = SubQueue.DeadLetter });
var msg = await receiver.PeekMessageAsync();
Console.WriteLine(msg.DeadLetterReason);
```

---

## 🔔 Event Grid

### Brak dostarczania do webhook/Function
- Sprawdź **event subscription** status i endpoint validation (HTTP 200/OK).  
- W razie błędów – Event Grid używa **retry z backoff** i dead-letter do Storage (jeśli skonfigurowany).

---

## 🌌 Cosmos DB (SQL API)

### 429 – Request rate is large (Throttle)
- Zwiększ RU/s lub włącz autoscale, optymalizuj zapytania na **single partition**, dobierz lepszy **partition key**.  
- Retry z backoff w SDK – włączone domyślnie, ale loguj.  
**KQL (App Insights – telemetry SDK)**:
```kql
traces
| where message has "TooManyRequests"
| summarize count() by bin(timestamp, 5m)
```

### 404 – nie znaleziono dokumentu (po zapisie)
- Sprawdź **spójność** i propagację – przy eventual consistency użyj retry/backoff.

---

## 🗄️ Azure SQL Database

### 40501 – Throttling / „The service is currently busy”
- Włącz **retry** z backoff (ADO.NET `EnableRetryOnFailure`).  
- Sprawdź DTU/vCore limity, długi lock/transaction.

### 18456 – błędna autoryzacja
- MI dla App Service: utwórz **contained user from external provider** w bazie.  
**T-SQL**:
```sql
CREATE USER [app-mi] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [app-mi];
ALTER ROLE db_datawriter ADD MEMBER [app-mi];
```

---

## 🔐 Key Vault / Sekrety

### 403 – Forbidden
- Nadaj MI rolę **Key Vault Secrets User** (lub użyj RBAC dla KV).  
- Sprawdź **firewalle / private endpoints** w KV.

### „Secret not found / disabled”
- Weryfikuj **version** sekretu, daty „not before”/„expires”.

**C# (DefaultAzureCredential)**:
```csharp
var client = new SecretClient(new Uri(vaultUrl), new DefaultAzureCredential());
var secret = await client.GetSecretAsync("MySecret");
```

---

## 👤 Managed Identity / RBAC

### MI nie widzi zasobu
- Sprawdź **typ MI** (system-assigned vs user-assigned) i **scope** roli.  
- Re-autoryzuj: wyłącz/włącz MI, odczekaj kilka minut na propagację.

**Audyt ról**:
```bash
az role assignment list --assignee <principalId/Microsoft Entra objectId> -o table
```

---

## 📈 Application Insights / Monitor / KQL

### Szybkie zapytania KQL
- Błędy HTTP:
```kql
requests
| where resultCode >= "400"
| summarize count() by resultCode
```
- Najczęstsze wyjątki:
```kql
exceptions
| summarize count() by type
| top 10 by count_
```
- Powiązanie trace → request:
```kql
traces
| where operation_Id == "<operationId>"
```

### Alerty (progi startowe)
- `requests >= 500` z `resultCode in ("500","502","503")` w 5 minut.  
- DLQ > 0 przez 5 minut.  
- Cosmos DB `429` > X/min.

---

## 🔄 CI/CD (GitHub Actions / Azure DevOps)

### Błąd publikacji do App Service
- Sprawdź sekret `AZUREAPPSERVICE_PUBLISHPROFILE` i `app-name`.  
- Slot `staging` istnieje? Upewnij się, że `slot-name: 'staging'` jest poprawny.

### Brak uprawnień do zasobów w kroku IaC
- Użyj **OIDC** z `azure/login@v2` i przypisz rolę do `federated credential` w Entra ID.

---

## 🔒 Sieć / Endpointy prywatne

### Aplikacja nie łączy do Storage/DB
- Private Endpoint/Firewall – dozwolone **VNet/subnet**?  
- `WEBSITE_VNET_ROUTE_ALL=1` i integracja VNet w App Service.  
- DNS dla prywatnych stref (np. `privatelink.blob.core.windows.net`).

---

## 🧪 Reference – retry & timeout w C# (Polly)
```csharp
var timeout = Policy.TimeoutAsync<HttpResponseMessage>(TimeSpan.FromSeconds(10));
var retry = Policy
    .Handle<HttpRequestException>()
    .OrResult<HttpResponseMessage>(r => (int)r.StatusCode >= 500 || (int)r.StatusCode == 429)
    .WaitAndRetryAsync(5, i => TimeSpan.FromMilliseconds(200 * Math.Pow(2, i)));
var policy = Policy.WrapAsync(retry, timeout);
```

---

## ✅ Checklist – co ustawić „od ręki”
- [ ] Application Insights + KQL dashboard + alerty krytyczne.  
- [ ] Retry/backoff + timeout + circuit breaker w kluczowych wywołaniach.  
- [ ] MI + RBAC + Key Vault (zero sekretów w repo).  
- [ ] DLQ monitoring i runbook reprocess.  
- [ ] Health checks + autoscale.  
- [ ] Sloty + smoke tests + szybki rollback.  
- [ ] Observability: correlation IDs, `ILogger` w całym łańcuchu wywołań.
