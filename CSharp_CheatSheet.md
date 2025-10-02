# 📝 C# Cheat Sheet – pod kątem AZ-204

## Async / Await
```csharp
public async Task<string> GetDataAsync(string url)
{
    using HttpClient client = new HttpClient();
    HttpResponseMessage response = await client.GetAsync(url);
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadAsStringAsync();
}
```

- `async` + `await` do obsługi I/O bez blokowania wątków.
- Obsługa wyjątków w `try/catch`.

---

## LINQ – zapytania do kolekcji
```csharp
var users = new List<User>
{
    new User { Name = "Jan", Age = 25 },
    new User { Name = "Ewa", Age = 30 }
};

var adults = users
    .Where(u => u.Age >= 18)
    .Select(u => u.Name);
```

- `Where`, `Select`, `OrderBy`, `GroupBy`, `Join`.

---

## Kolekcje generyczne
```csharp
var dict = new Dictionary<string, int>();
dict["A"] = 1;
dict["B"] = 2;

foreach (var kv in dict)
    Console.WriteLine($"{kv.Key} -> {kv.Value}");
```

- `List<T>`, `Dictionary<TKey, TValue>`, `HashSet<T>`.

---

## HttpClient i JSON
```csharp
using System.Net.Http.Json;

HttpClient client = new HttpClient();
var todo = await client.GetFromJsonAsync<Todo>("https://jsonplaceholder.typicode.com/todos/1");
```

- Serializacja JSON: `System.Text.Json.JsonSerializer`.
- `PostAsJsonAsync`, `ReadFromJsonAsync`.

---

## Dependency Injection w ASP.NET Core
```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IMyService, MyService>();

var app = builder.Build();
app.MapGet("/", (IMyService svc) => svc.DoWork());
app.Run();
```

- `AddScoped`, `AddSingleton`, `AddTransient`.

---

## Minimal API (ASP.NET Core)
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/hello", () => "Hello, world!");
app.MapPost("/echo", (Message msg) => $"You said: {msg.Text}");

app.Run();

record Message(string Text);
```

- Idealne do szybkiego tworzenia API pod Functions / App Service.

---

## Azure SDK – przykłady

### Blob Storage
```csharp
using Azure.Storage.Blobs;

var client = new BlobClient("<connstring>", "container", "file.txt");
await client.UploadAsync("local.txt", overwrite: true);
```

### Service Bus
```csharp
using Azure.Messaging.ServiceBus;

await using var client = new ServiceBusClient("<connection>");
ServiceBusSender sender = client.CreateSender("queue");
await sender.SendMessageAsync(new ServiceBusMessage("Hello"));
```

### Key Vault (secrets)
```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

var client = new SecretClient(new Uri("https://<vault-name>.vault.azure.net/"), new DefaultAzureCredential());
KeyVaultSecret secret = await client.GetSecretAsync("MySecret");
Console.WriteLine(secret.Value);
```

---

## Ważne wzorce dla AZ-204
- Obsługa błędów: `try/catch/finally`, `using` (dispose zasobów).  
- `CancellationToken` w async.  
- `ILogger` do logowania w aplikacjach chmurowych.  
- `Configuration` + `IOptions<T>` do ustawień (np. connection stringi).

---

💡 **Tipy**  
- Zawsze używaj `await using` dla obiektów połączeń (`SqlConnection`, `ServiceBusClient`).  
- W Azure Functions preferuj `DefaultAzureCredential` zamiast connection stringów.  
- Pamiętaj o `ConfigureAwait(false)` w bibliotekach, aby unikać deadlocków w środowiskach wielowątkowych.
