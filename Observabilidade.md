### 📊 Observabilidade - Monitoramento Completo
Configure um stack completo de observabilidade:
- **Tracing** distribuído com Jaeger
- **Integração** com aplicações .NET
- **Métricas** com Prometheus
- **Logs** centralizados com Loki
- **Visualização** com Grafana

---
# 📊 Guias de Observabilidade para .NET

## 🔍 Stack de Monitoramento Completa

Esta documentação cobre a configuração completa de observabilidade para aplicações .NET usando Docker.

### 📚 Guias Disponíveis

#### 🔍 Jaeger - Distributed Tracing
Rastreamento distribuído de requisições com OpenTelemetry e visualização de traces.

[Endereço prod](http://15.228.242.24:16686)

# 🔍 Configuração do Jaeger para Distributed Tracing

## 📦 1. Pacotes NuGet Necessários

Adicione os seguintes pacotes ao seu projeto .NET:

```xml
<PackageReference Include="OpenTelemetry" Version="1.6.0" />
<PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.6.0" />
<PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.5.1-beta.1" />
<PackageReference Include="OpenTelemetry.Instrumentation.EntityFrameworkCore" Version="1.0.0-beta.11" />
<PackageReference Include="OpenTelemetry.Exporter.Jaeger" Version="1.5.1" />
```

**Via Package Manager Console:**
```powershell
Install-Package OpenTelemetry
Install-Package OpenTelemetry.Extensions.Hosting
Install-Package OpenTelemetry.Instrumentation.AspNetCore
Install-Package OpenTelemetry.Instrumentation.EntityFrameworkCore
Install-Package OpenTelemetry.Exporter.Jaeger
```

**Via .NET CLI:**
```bash
dotnet add package OpenTelemetry
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.EntityFrameworkCore
dotnet add package OpenTelemetry.Exporter.Jaeger
```

## ⚙️ 2. Configuração no Program.cs

Adicione o seguinte código no seu arquivo `Program.cs`:

```csharp
// Configuração do Distributed Tracing com Jaeger
var serviceConfig = builder.Configuration.GetSection("DistributedTracing");
var jaegerConfig = serviceConfig.GetSection("Jaeger");
var serviceName = jaegerConfig.GetValue<string>("ServiceName") ?? "Fiap-Docker-Test";

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .SetResourceBuilder(ResourceBuilder.CreateDefault()
            .AddService(serviceName: serviceName, serviceVersion: "1.0.0"))
        .AddAspNetCoreInstrumentation()
        .AddEntityFrameworkCoreInstrumentation(options =>
        {
            options.SetDbStatementForText = true;  // 📋 Captura queries SQL
            options.SetDbStatementForStoredProcedure = true;  // 📋 Captura stored procedures
        })
        .AddJaegerExporter(options =>
        {
            var endpoint = jaegerConfig.GetValue<string>("Endpoint");
            if (!string.IsNullOrEmpty(endpoint))
            {
                options.Endpoint = new Uri(endpoint);
                options.Protocol = JaegerExportProtocol.HttpBinaryThrift;
            }
            else
            {
                options.AgentHost = jaegerConfig.GetValue<string>("Host") ?? "localhost";
                options.AgentPort = jaegerConfig.GetValue<int>("Port");
            }
        }));
```

## 📝 3. Configuração no appsettings.json

Adicione a configuração do Jaeger no seu `appsettings.json`:

```json
{
  "DistributedTracing": {
    "Jaeger": {
      "ServiceName": "Fiap-Docker-Test",
      "Host": "localhost",
      "Port": 6831,
      "Endpoint": "http://localhost:14268/api/traces"
    }
  }
}
```

## 🐳 4. Executando com Docker

Execute a aplicação com Docker Compose:

```bash
docker-compose up -d
```

## 🌐 5. Acessando o Jaeger

Acesse a interface do Jaeger em:
```
http://localhost:16686
```

## 🧪 6. Testando o Tracing

1. **Execute sua aplicação**
2. **Faça uma requisição qualquer** (GET, POST, etc.)
3. **Acesse o Jaeger UI**
4. **Selecione o serviço** `Fiap-Docker-Test`
5. **Clique em "Find Traces"**

## 📊 7. Verificando os Traces

No Jaeger, você verá:

### 🔍 **Visão Geral dos Traces**
- Lista de requisições capturadas
- Duração total de cada requisição
- Status (sucesso/erro)
- Número de spans por trace

### 📈 **Detalhes do Trace**
- **Spans de HTTP:** Requisições ASP.NET Core
- **Spans de Database:** Queries SQL do Entity Framework
- **Timeline:** Visualização temporal das operações
- **Tags e Logs:** Metadados adicionais

### 🎯 **Informações Capturadas**
- ✅ Tempo de resposta das requisições HTTP
- ✅ Queries SQL executadas pelo EF Core
- ✅ Parâmetros das queries (se habilitado)
- ✅ Stack trace de erros (se houver)
- ✅ Correlação entre chamadas de serviços

#### 📈 Prometheus - Métricas
Coleta e armazenamento de métricas da aplicação com consultas e alertas.
[Prod](http://15.228.242.24:9090/targets?search=)

# 📊 Configuração do Prometheus para Aplicações .NET

## 🚀 Passos para Configuração

### 1️⃣ Configurar o Program.cs

Adicione as seguintes linhas no `Program.cs` para habilitar as métricas:

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.UseHttpMetrics(); 
app.MapMetrics();

app.Run();
```

### 2️⃣ Criar arquivo prometheus.yml

Crie um arquivo `prometheus.yml` na **raiz do projeto** com a seguinte configuração:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'dotnet-app'
    static_configs:
      - targets: ['host.docker.internal:8080']
    metrics_path: '/metrics'
    scrape_interval: 10s
```

### 3️⃣ Verificar o Monitoramento

1. Acesse o Prometheus em: **http://localhost:9090**
2. Navegue até **Status → Targets**
3. Verifique se o serviço aparece com status **UP** ✅

![Status do Target](https://img.shields.io/badge/Status-UP-brightgreen)

### 4️⃣ Queries Básicas no Prometheus

Na página inicial do Prometheus, teste estas queries:

#### 📈 Total de Requisições HTTP
```promql
http_requests_received_total
```

#### 📊 Requisições por Endpoint
```promql
http_requests_received_total{path="/api/endpoint"}
```

#### ⚡ Taxa de Requisições (por segundo)
```promql
rate(http_requests_received_total[1m])
```

#### 🎯 Requisições por Status Code
```promql
http_requests_received_total{code="200"}
```

## 🐳 Configuração com Docker Compose

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "5000:8080"
      - "9464:9464"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
```

## 📦 Pacotes NuGet Necessários

```xml
<PackageReference Include="prometheus-net" Version="8.2.1" />
<PackageReference Include="prometheus-net.AspNetCore" Version="8.2.1" />
```

## ✅ Checklist de Verificação

- [ ] `app.UseHttpMetrics()` adicionado no Program.cs
- [ ] `app.MapMetrics()` adicionado no Program.cs  
- [ ] Arquivo `prometheus.yml` criado na raiz
- [ ] Endpoint `/metrics` acessível
- [ ] Target aparece como UP no Prometheus
- [ ] Métricas visíveis nas queries

## 🔍 Troubleshooting

### ❌ Target aparece como DOWN
- Verifique se a aplicação está rodando
- Confirme a porta correta no `prometheus.yml`
- Use `docker logs prometheus` para ver erros

### ❌ Sem métricas disponíveis
- Faça requisições para a API gerar dados
- Aguarde 1-2 minutos para coleta
- Verifique se `/metrics` retorna dados


💡 **Dica:** Para testar rapidamente, use:
```bash
curl http://localhost:5000/metrics
```

#### 📊 Grafana - Dashboards
Visualização unificada de métricas, logs e traces em dashboards interativos.

#### 📝 Loki - Logs
Agregação e consulta de logs centralizados com integração ao Serilog.
[Prod](http://15.228.242.24:3100/ready)

# 📝 Configuração do Loki para Aplicações .NET com Serilog

## 🚀 Passos para Configuração

### 1️⃣ Instalar Pacotes NuGet

```xml
<PackageReference Include="Serilog" Version="3.1.1" />
<PackageReference Include="Serilog.AspNetCore" Version="8.0.1" />
<PackageReference Include="Serilog.Sinks.Console" Version="5.0.1" />
<PackageReference Include="Serilog.Sinks.Grafana.Loki" Version="8.3.0" />
<PackageReference Include="Serilog.Enrichers.Environment" Version="2.3.0" />
```

### 2️⃣ Configurar appsettings.json

Adicione a configuração do Serilog no `appsettings.json`:

```json
{
  "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.Grafana.Loki" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.Hosting.Lifetime": "Information",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz}] [{Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}"
        }
      },
      {
        "Name": "GrafanaLoki",
        "Args": {
          "uri": "http://loki:3100",
          "labels": [
            {
              "key": "app",
              "value": "dotnet-api"
            },
            {
              "key": "env",
              "value": "docker"
            }
          ],
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName", "WithEnvironmentName" ]
  }
}
```

### 3️⃣ Configurar Program.cs

```csharp
using Serilog;
using Serilog.Sinks.Grafana.Loki;

var builder = WebApplication.CreateBuilder(args);

// Configurar Loki URI
var lokiConfig = builder.Configuration.GetSection("Serilog:WriteTo").GetChildren()
    .FirstOrDefault(x => x["Name"] == "GrafanaLoki");
var lokiUri = lokiConfig?["Args:uri"] ?? "http://loki:3100";

// Configurar Serilog
Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(builder.Configuration)
    .Enrich.FromLogContext()
    .Enrich.WithEnvironmentName()
    .Enrich.WithMachineName()
    .Enrich.WithProcessId()
    .Enrich.WithProperty("Application", "Fiap-Docker-Test")
    .WriteTo.Console()
    .WriteTo.GrafanaLoki(
        uri: lokiUri,
        labels:
        [
            new() { Key = "app", Value = "dotnet-api" },
            new() { Key = "env", Value = builder.Environment.EnvironmentName }
        ])
    .CreateLogger();

builder.Host.UseSerilog();

// ... outras configurações ...

var app = builder.Build();

// Configurar logging de requisições HTTP
app.UseSerilogRequestLogging(options =>
{
    options.MessageTemplate = "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";
    options.GetLevel = (httpContext, elapsed, ex) => ex != null
        ? Serilog.Events.LogEventLevel.Error
        : Serilog.Events.LogEventLevel.Information;
    options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
    {
        diagnosticContext.Set("RequestHost", httpContext.Request.Host.Value);
        diagnosticContext.Set("RequestScheme", httpContext.Request.Scheme);
        diagnosticContext.Set("UserAgent", httpContext.Request.Headers["User-Agent"].FirstOrDefault());
    };
});

app.Run();
```

### 4️⃣ Criar arquivo loki.yml

Crie um arquivo `loki.yml` (ou `loki-light.yml`) na **raiz do projeto**:

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /tmp/loki
  storage:
    filesystem:
      chunks_directory: /tmp/loki/chunks
      rules_directory: /tmp/loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

limits_config:
  retention_period: 24h
  allow_structured_metadata: false
```

### 5️⃣ Configurar Docker Compose

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "5000:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
    depends_on:
      - loki
    networks:
      - monitoring

  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki-light.yml:/etc/loki/local-config.yaml
    command: -config.file=/etc/loki/local-config.yaml
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    depends_on:
      - loki
    networks:
      - monitoring

networks:
  monitoring:
    driver: bridge
```

## ✅ Verificação da Configuração

### 🔍 1. Verificar Saúde do Loki
Acesse: **http://localhost:3100/ready**
- Deve retornar: `ready`

### 🔍 2. Verificar Métricas do Loki
Acesse: **http://localhost:3100/metrics**
- Mostra métricas internas do Loki

### 🔍 3. Verificar API do Loki
Acesse: **http://localhost:3100/loki/api/v1/labels**
- Lista labels disponíveis

## 📊 Configurar Loki no Grafana

1. Acesse Grafana: **http://localhost:3000** (admin/admin)
2. Vá em **Configuration → Data Sources**
3. Clique em **Add data source**
4. Escolha **Loki**
5. Configure:
   - URL: `http://loki:3100`
   - Clique em **Save & Test**

## 🔎 Queries no Grafana

### Logs por Aplicação
```logql
{app="dotnet-api"}
```

### Logs de Erro
```logql
{app="dotnet-api"} |= "Error"
```

### Logs de Requisições HTTP
```logql
{app="dotnet-api"} |~ "HTTP.*responded"
```

### Filtrar por Status Code
```logql
{app="dotnet-api"} |~ "responded 5.."
```

## 📈 Dashboard de Logs

No Grafana, crie um novo dashboard:
1. Add Panel → Logs
2. Data source: Loki
3. Query: `{app="dotnet-api"}`
4. Visualização em tempo real

## 🧪 Testar Logs

```csharp
// Controller de teste
[ApiController]
[Route("api/[controller]")]
public class TestController : ControllerBase
{
    private readonly ILogger<TestController> _logger;
    
    public TestController(ILogger<TestController> logger)
    {
        _logger = logger;
    }
    
    [HttpGet("log-test")]
    public IActionResult TestLogs()
    {
        _logger.LogInformation("Teste de log INFO");
        _logger.LogWarning("Teste de log WARNING");
        _logger.LogError("Teste de log ERROR");
        
        return Ok(new { message = "Logs enviados!" });
    }
}
```

## 🚨 Troubleshooting

### ❌ Logs não aparecem no Loki
- Verifique conectividade: `docker exec app ping loki`
- Verifique logs do Loki: `docker logs loki`
- Teste manual: `curl http://localhost:3100/ready`

### ❌ Erro de conexão
- Para desenvolvimento local, use: `"uri": "http://localhost:3100"`
- Para Docker, use: `"uri": "http://loki:3100"`

## 📝 Boas Práticas

1. **Use logs estruturados:**
```csharp
_logger.LogInformation("Pedido criado {OrderId} para cliente {CustomerId}", 
    orderId, customerId);
```

2. **Configure retention adequada** para não encher o disco

3. **Use labels consistentes** para facilitar queries

4. **Monitore o próprio Loki** via Prometheus:
```yaml
# prometheus.yml
- job_name: 'loki'
  static_configs:
    - targets: ['loki:3100']
```

---

### 🚀 Quick Start

1. **Configure cada ferramenta** seguindo os guias individuais
2. **Suba os containers** com `docker-compose up -d`
3. **Acesse as interfaces:**
   - Prometheus: http://localhost:9090
   - Grafana: http://localhost:3000 (admin/admin123)
   - Jaeger: http://localhost:16686
   - Loki: http://localhost:3100

### 🎯 Fluxo de Dados

```
Aplicação .NET → Prometheus (Métricas)
              → Loki (Logs)  
              → Jaeger (Traces)
                      ↓
                   Grafana (Visualização)
```

# 📊 Configuração do Grafana para Observabilidade do projeto
Essa seção do documento detalha o processo de configuração do Grafana para a monitorização completa da nossa aplicação, cobrindo desde a configuração inicial até a criação de dashboards e alertas.

## ⚙️ Criação dos Dashboards Customizados
Foram criados cinco rows principais, cada um contendo dashboards com objetivos distintos:

## 🔍 Dashboards de Análise Detalhada
Esses são nossos dashboards "caixa de ferramentas", usado para investigações profundas quando um problema é detectado. Eles são divididos nas seguintes seções:

### 🖥️ Seção de Infraestrutura:

##### - Uso de CPU (%):
Monitora o coração da aplicação. Picos inesperados aqui podem indicar loops infinitos ou operações ineficientes.

##### - Uso de Memória (Heap): 
Acompanha o "sopro de vida" da aplicação .NET. O padrão de "dente de serra" é saudável; um aumento contínuo do "piso" do gráfico é o sinal clássico de um vazamento de memória.

##### - Picos Instantâneos de CPU (Núcleos): 
Monitora picos inesperados, ideal para diagnosticar "engasgos" ou lentidões súbitas na aplicação, mostrando o consumo máximo de núcleos que a aplicação atinge.

### 🌐 Seção de Aplicação (HTTP):

##### - Total de Requisições por Método:
Contagem total de requisições nos últimos 30 minutos, separadas por método HTTP. Ideal para comparar o volume de cada tipo de operação.

##### - Latência p95 por Endpoint: 
A métrica mais importante para a experiência do usuário. Ela responde: "Como os 5% dos meus usuários mais azarados estão sentindo a performance de cada rota?".

##### - Requisições Ativas (Total):
Mostra o número total de requisições sendo processadas simultaneamente. Um valor alto e sustentado pode indicar um gargalo ou lentidão na aplicação.

##### - Taxa de Requisições (req/s): 
Mostra a média de requisições por segundo (req/s) que a aplicação está recebendo. É o principal indicador do volume de tráfego.

##### - Requests por método: 
Visualiza a proporção de cada tipo de método HTTP usado.

##### - Tempo Médio de Resposta por Endpoint: 
Exibe o tempo médio de resposta de todas as requisições HTTP da API.

## 📋 Dashboards de Visão Geral da Aplicação

Esses dashboards mostram o estado geral da Aplicação, onde podemos acompanhar logs e ver os traces.

### 📜 Seção de Logs e erros

##### - Logs da Aplicação:
Exibe os logs contendo informações sobre as requisições, filtrados e formatados para clareza.

##### - Logs de Erros: 
Um painel dedicado que mostra apenas logs de Error, Critical ou Fatal.

##### - Taxa de Erro do Servidor (%):
Mostra a porcentagem de falhas internas (erros 5xx). É um indicador direto da estabilidade do nosso código.

### 🔍 Seção de Traces:

##### - Busca de Traces: 
Permite visualizar a jornada completa de cada tipo de requisição, desde o momento em que ela chega até a resposta, incluindo chamadas a bancos de dados e outros serviços.

## 🩺 Dashboards de Visão Geral da Saúde da aplicação
Inspirado em Health Maps, esses dashboards mostram o estado geral do sistema.

### 🟢 Saúde da Aplicação

Um painel "Stat" que consolida métricas críticas (erros, latência, CPU) em um único status: HEALTHY, WARNING ou CRITICAL.

### 🟡 Saúde da Instância
Um painel dinâmico que se repete para cada instância da aplicação, mostrando seu status de disponibilidade (ONLINE/OFFLINE).

## 🚨 Configuração de Alertas

Para garantir que sejamos notificados de problemas antes que eles impactem um grande número de usuários, foi configurado um sistema de alertas completo e inteligente.

### ⚠️ Regras de Alerta Criadas
Foram criadas regras específicas para os alertas mais críticos:

🚨 Uso de CPU Elevado

🚨 Possível Vazamento de Memória

🚨 Latência p95 Alta

🚨 Taxa de Erros 5xx Elevada


### 🔔 Canal de Notificação
Um Contact Point foi configurado para enviar todas as notificações para um canal dedicado no Discord, centralizando a comunicação de incidentes.

### 📋 Modelo de Mensagem Padrão
Usamos um modelo para os alertas ficarem mais legíveis e consistentes, abaixo um exemplo:
```bash
### 🔴 ALERTA DISPARADO:   Latência p95 por Endpoint (ms)    > Resumo: Latência elevada na aplicação [no value] > Descrição: A latência p95 na instância [no value] está acima do limiar. Valor atual: 84.00ms.  ---  Detalhes do Alerta:  • alertname: Latência p95 por Endpoint (ms)  • grafana_folder: System_alerts   Links Rápidos: • Ver Painel do Grafana • Silenciar este Alerta,
```
````bash
### ✅ ALERTA RESOLVIDO: Latência p95 por Endpoint (ms)    > Resumo: Latência elevada na aplicação [no value] > Descrição: A latência p95 na instância [no value] está acima do limiar. Valor atual: 16.83ms.  ---  Detalhes do Alerta:  • alertname: Latência p95 por Endpoint (ms)  • grafana_folder: System_alerts   Links Rápidos: • Ver Painel do Grafana • Silenciar este Alerta
````

## ✅ Conclusão
Com estes passos, a configuração do Grafana deixa de ser apenas um conjunto de gráficos para se tornar uma verdadeira plataforma de observabilidade.

Agora, a equipe tem a capacidade não só de ver o que está acontecendo em tempo real, mas também de investigar profundamente as causas dos problemas, tomar decisões baseadas em dados e, o mais importante, garantir uma aplicação mais estável e confiável para os usuários.
