# ✅ Checklista instalacji VS Code i rozszerzeń (AZ-204 + C#)

## 1. Pobranie i instalacja
- [ ] Wejdź na stronę: https://code.visualstudio.com/
- [ ] Pobierz wersję dla Windows (User Installer 64-bit).
- [ ] Zainstaluj z domyślnymi opcjami:
  - [x] Dodaj do PATH
  - [x] Rejestracja jako edytor dla plików
  - [x] Dodaj „Otwórz w Code” w menu kontekstowym

---

## 2. Instalacja .NET i Azure CLI (przed rozszerzeniami)
- [ ] **.NET SDK 8.0** → https://dotnet.microsoft.com/download
- [ ] **Azure CLI** → https://learn.microsoft.com/cli/azure/install-azure-cli
- [ ] **Node.js LTS** (dla Functions JS/TS) → https://nodejs.org
- [ ] **Docker Desktop** → https://www.docker.com/products/docker-desktop

---

## 3. Najważniejsze rozszerzenia VS Code
Instalacja: `Ctrl+Shift+X` → wyszukaj nazwę  
lub w terminalu: `code --install-extension <id>`

### Core (C# i .NET)
- [ ] `ms-dotnettools.csharp` – obsługa C# i IntelliSense
- [ ] `ms-dotnettools.csdevkit` – C# Dev Kit (debug, projekty, testy)
- [ ] `formulahendry.dotnet-test-explorer` – testy jednostkowe

### Azure
- [ ] `ms-azuretools.vscode-azureappservice`
- [ ] `ms-azuretools.vscode-azurefunctions`
- [ ] `ms-azuretools.vscode-azureresourcegroups`
- [ ] `ms-azuretools.vscode-docker`
- [ ] `ms-vscode.vscode-node-azure-pack`

### Monitoring i IaC
- [ ] `hashicorp.terraform` – Terraform
- [ ] `ms-azuretools.vscode-bicep` – Bicep DSL
- [ ] `ms-kubernetes-tools.vscode-kubernetes-tools` – AKS

### Productivity
- [ ] `ms-vscode.powershell` – PowerShell
- [ ] `yzhang.markdown-all-in-one` – Markdown
- [ ] `esbenp.prettier-vscode` – formatowanie
- [ ] `dbaeumer.vscode-eslint` – linting JS/TS
- [ ] `eamodio.gitlens` – Git historia

---

## 4. Konfiguracja
- [ ] Ustaw `dotnet` jako domyślny framework (C# Dev Kit → Workspace).
- [ ] Zaloguj się do Azure:  
  ```bash
  az login
  ```
- [ ] Włącz **Settings Sync** w VS Code.

---

## 5. Weryfikacja
- [ ] `dotnet --version` pokazuje wersję 8.x
- [ ] `az version` działa poprawnie
- [ ] Utwórz projekt testowy:
  ```bash
  dotnet new webapi -o DemoApi
  code DemoApi
  ```
- [ ] IntelliSense i debug działają w C#.
- [ ] Rozszerzenia widoczne w `Ctrl+Shift+X`.
