# Contexto

Utilizar a observabilidade criada na poc para poder atender o requisito do tech challenge

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=118605029&issue=leandrokuranaga%7Cfiap-back%7C191

# Repositório

https://github.com/leandrokuranaga/fiap-back

Utilizar repo poc para se guiar em como fazer: https://github.com/leandrokuranaga/Fiap-Poc

# Implementação

## Configurar o **AppSettings.Json** como está no repositório da poc

Ver a possibilidade de configurar no **NativeInjector.cs** com um método:

```csharp
public static void AddObservability(this IServiceCollection services, IConfiguration configuration) { }
```

Usar todos os serviços que foram configurados na poc e os que tiverem com valores setados na mão utilizar o **AppSettings** para esconder esse valor.

## Configuração AppSettings.json

```json
{
  "Observability": {
    "ServiceName": "fiap-back-api",
    "ServiceVersion": "1.0.0",
    "Jaeger": {
      "Endpoint": "http://localhost:14268/api/traces",
      "Enabled": true
    },
    "Prometheus": {
      "Endpoint": "/metrics",
      "Enabled": true
    },
    "Loki": {
      "Endpoint": "http://localhost:3100",
      "Enabled": true
    }
  }
}
```

## NativeInjector.cs - Método AddObservability

```csharp
public static void AddObservability(this IServiceCollection services, IConfiguration configuration)
{
    var observabilityConfig = configuration.GetSection("Observability");
    var serviceName = observabilityConfig["ServiceName"];
    var serviceVersion = observabilityConfig["ServiceVersion"];
    
    // OpenTelemetry Configuration
    services.AddOpenTelemetry()
        .WithTracing(builder =>
        {
            builder
                .SetSampler(new AlwaysOnSampler())
                .AddSource(serviceName)
                .AddAspNetCoreInstrumentation()
                .AddHttpClientInstrumentation()
                .AddEntityFrameworkCoreInstrumentation()
                .AddRedisInstrumentation();

            // Jaeger Exporter
            if (observabilityConfig.GetValue<bool>("Jaeger:Enabled"))
            {
                builder.AddJaegerExporter(options =>
                {
                    options.Endpoint = new Uri(observabilityConfig["Jaeger:Endpoint"]);
                });
            }
        })
        .WithMetrics(builder =>
        {
            builder
                .AddAspNetCoreInstrumentation()
                .AddHttpClientInstrumentation()
                .AddRuntimeInstrumentation();

            // Prometheus Exporter
            if (observabilityConfig.GetValue<bool>("Prometheus:Enabled"))
            {
                builder.AddPrometheusExporter();
            }
        });

    // Serilog with Loki
    if (observabilityConfig.GetValue<bool>("Loki:Enabled"))
    {
        services.AddSerilog((serviceProvider, configuration) =>
        {
            configuration
                .ReadFrom.Configuration(serviceProvider.GetRequiredService<IConfiguration>())
                .WriteTo.GrafanaLoki(observabilityConfig["Loki:Endpoint"])
                .Enrich.WithProperty("ServiceName", serviceName)
                .Enrich.WithProperty("ServiceVersion", serviceVersion);
        });
    }

    // Health Checks
    services.AddHealthChecks()
        .AddNpgSql(configuration.GetConnectionString("DefaultConnection"))
        .AddRedis(configuration.GetConnectionString("Redis"));
}
```

## Program.cs - Configuração

```csharp
// Program.cs
builder.Services.AddObservability(builder.Configuration);

var app = builder.Build();

// Middleware de observabilidade
if (builder.Configuration.GetValue<bool>("Observability:Prometheus:Enabled"))
{
    app.MapPrometheusScrapingEndpoint();
}

app.MapHealthChecks("/health");
```

## Criar os arquivos YAML e Docker Compose

### docker-compose.yml

```yaml
version: '3.8'

services:
  fiap-api:
    build: .
    ports:
      - "5000:5000"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
    depends_on:
      - postgres
      - redis
      - jaeger
      - loki
      - prometheus

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: fiapdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"
      - "14268:14268"
    environment:
      - COLLECTOR_OTLP_ENABLED=true

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml

  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml
    volumes:
      - ./monitoring/loki.yml:/etc/loki/local-config.yaml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - ./monitoring/grafana:/etc/grafana/provisioning
```

### monitoring/prometheus.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'fiap-api'
    static_configs:
      - targets: ['fiap-api:5000']
    metrics_path: '/metrics'
    scrape_interval: 5s

  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

### monitoring/loki.yml

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    instance_addr: 127.0.0.1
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

ruler:
  alertmanager_url: http://localhost:9093
```

### monitoring/grafana/datasources/datasources.yml

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100

  - name: Jaeger
    type: jaeger
    access: proxy
    url: http://jaeger:16686
```

## Pacotes NuGet necessários

```xml
<PackageReference Include="OpenTelemetry" Version="1.7.0" />
<PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.7.0" />
<PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.7.1" />
<PackageReference Include="OpenTelemetry.Instrumentation.Http" Version="1.7.1" />
<PackageReference Include="OpenTelemetry.Instrumentation.EntityFrameworkCore" Version="1.0.0-beta.8" />
<PackageReference Include="OpenTelemetry.Instrumentation.StackExchangeRedis" Version="1.0.0-rc9.14" />
<PackageReference Include="OpenTelemetry.Exporter.Jaeger" Version="1.5.1" />
<PackageReference Include="OpenTelemetry.Exporter.Prometheus.AspNetCore" Version="1.7.0-rc.1" />
<PackageReference Include="Serilog.Sinks.Grafana.Loki" Version="8.3.0" />
<PackageReference Include="AspNetCore.HealthChecks.NpgSql" Version="7.1.0" />
<PackageReference Include="AspNetCore.HealthChecks.Redis" Version="7.0.1" />
```

## Verificação dos Serviços

Os serviços ficam nas portas:

- **Loki**: 3100/ready
- **Prometheus**: 9090/targets?search= (Obs.: O serviço da instância deve estar como up)
- **Jaeger**: 16686
- **Grafana**: 3000

No Jaeger deve aparecer o tracing conforme mostrado na imagem.

Para mais dúvidas consultar [Observabilidade](Observabilidade)

# Sugestão de quebra

1. Configurar o AppSettings.json e development
2. Configurar o native injector com os serviços e adicionar na classe program.cs
3. Adicionar os serviços dentro do docker-compose e os arquivos yaml
4. Testar a funcionalidade