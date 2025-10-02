# Lab 1 – Deploy aplikacji do Azure App Service

## 🎯 Cel
Wdrożyć prostą aplikację web API do Azure App Service z użyciem GitHub Actions i slotów wdrożeniowych.

## 🔧 Kroki
1. **Resource Group**:
   ```bash
   az group create --name rg-az204 --location westeurope
   ```

2. **App Service Plan + Web App** (Linux, .NET 8):
   ```bash
   az appservice plan create --name plan-az204 --resource-group rg-az204 --sku B1 --is-linux
   az webapp create --resource-group rg-az204 --plan plan-az204 --name <twoja-nazwa-app> --runtime "DOTNET:8"
   ```

3. **Slot wdrożeniowy** `staging`:
   ```bash
   az webapp deployment slot create -g rg-az204 -n <twoja-nazwa-app> --slot staging
   ```

4. **Sekrety repo** (GitHub → Settings → Secrets and variables → Actions):
   - `AZUREAPPSERVICE_PUBLISHPROFILE` – eksport z portalu (Web App → Get publish profile).
   - (opcjonalnie) `APPINSIGHTS_CONNECTION_STRING` jeśli korzystasz z APM.

5. **Skonfiguruj GitHub Actions** – plik `.github/workflows/deploy.yml` (już w repo).

6. **Deploy**: `git add . && git commit -m "appservice deploy" && git push`

7. **Swap** staging → production (po testach):
   ```bash
   az webapp deployment slot swap -g rg-az204 -n <twoja-nazwa-app> --slot staging --target-slot production
   ```

## ✅ Weryfikacja
- Strona działa pod `https://<twoja-nazwa-app>.azurewebsites.net`.
- Historia wdrożeń widoczna w GitHub Actions i w App Service → Deployment Center.

## 🧹 Cleanup (opcjonalnie)
```bash
az group delete -n rg-az204 -y
```

## 📚 Źródła
- App Service Quickstart (.NET): https://learn.microsoft.com/azure/app-service/quickstart-dotnetcore
