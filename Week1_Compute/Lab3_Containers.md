# Lab 3 – Kontenery: ACI i wstęp do AKS

## 🎯 Cel
Zbudować obraz Docker, uruchomić go w **Azure Container Instances**, a następnie przygotować podstawowe manifesty dla AKS.

## Kroki
1. **Dockerfile** (minimalny .NET/Node) – dodaj w swoim projekcie.
2. **ACR** (Azure Container Registry):
   ```bash
   az acr create -g rg-az204 -n <unikalna_nazwa_acr> --sku Basic
   az acr login -n <unikalna_nazwa_acr>
   docker build -t <unikalna_nazwa_acr>.azurecr.io/az204app:1 .
   docker push <unikalna_nazwa_acr>.azurecr.io/az204app:1
   ```
3. **ACI**:
   ```bash
   az container create -g rg-az204 --name az204-aci --image <acr>.azurecr.io/az204app:1 --registry-login-server <acr>.azurecr.io --registry-username <user> --registry-password <pass> --dns-name-label az204-aci --ports 80
   az container show -g rg-az204 -n az204-aci -o table
   ```
4. **AKS (opcjonalnie)**: utwórz klaster, `kubectl apply -f deployment.yaml`.

## ✅ Weryfikacja
- ACI public FQDN odpowiada na porcie 80.
