# Lab 2 – Azure Functions (HTTP + Queue + Durable)

## 🎯 Cel
Napisać Function z triggerem HTTP, która publikuje wiadomość do **Queue Storage**, oraz Durable orchestrator przetwarzający zadanie.

## Wymagania lokalne
- Node.js lub .NET SDK (wybierz stos)
- Azure Functions Core Tools
- Azurite (emulator) lub konto Storage w chmurze

## Kroki (dotnet izolowany – przykładowo)
1. **Utwórz Function App lokalnie**:
   ```bash
   func init Az204Funcs --dotnet-isolated
   cd Az204Funcs
   func new --name HttpIngress --template "HTTP trigger"
   func new --name QueueWorker --template "Queue trigger"
   func new --name Orchestrator --template "Durable Functions Orchestrator"
   func new --name Activity --template "Durable Functions Activity"
   ```

2. **Ustaw zmienne** w `local.settings.json` (UseDevelopmentStorage=true lub connection string do Storage).

3. **Logika**:
   - `HttpIngress` zapisuje payload do kolejki `tasks`.
   - `QueueWorker` startuje instancję `Orchestrator`.
   - `Orchestrator` wywołuje `Activity`, łączy wyniki i zapisuje do Blob.

4. **Uruchom lokalnie**:
   ```bash
   func start
   ```

5. **Wdrożenie**:
   ```bash
   az storage account create -g rg-az204 -n <unikalna_nazwa_sa> -l westeurope --sku Standard_LRS
   az functionapp create -g rg-az204 -n <unikalna_nazwa_func> --storage-account <unikalna_nazwa_sa> --consumption-plan-location westeurope --functions-version 4 --runtime dotnet-isolated
   func azure functionapp publish <unikalna_nazwa_func>
   ```

## ✅ Weryfikacja
- Wywołaj endpoint HTTP i sprawdź, czy kolejka `tasks` otrzymuje wiadomości.
- W Application Insights zobacz ścieżkę orchestracji.

## 📚 Źródła
- Azure Functions docs: https://learn.microsoft.com/azure/azure-functions/
