# Documentação Técnica da Fase 3

**FIAP Cloud Games** - Evolução para Arquitetura de Microserviços

---

## 📋 Visão Geral da Fase 3

A Fase 3 do projeto FIAP Cloud Games representa uma **evolução significativa da arquitetura**, migrando de um sistema monolítico para uma **arquitetura de microserviços distribuída** com foco em escalabilidade, resiliência e eficiência operacional.

### 🎯 Objetivos Alcançados

- ✅ **Migração para Microserviços**: Separação da API em 5 serviços especializados
- ✅ **Elasticsearch**: Implementação para busca e agregação de dados de jogos
- ✅ **Serverless**: Funções AWS Lambda para processamento assíncrono
- ✅ **API Gateway**: Implementação com YARP para roteamento e segurança
- ✅ **Event Sourcing**: Sistema completo de auditoria e rastreamento
- ✅ **Observabilidade**: Monitoramento distribuído com OpenTelemetry

---

## 🏗️ Arquitetura de Microserviços

A aplicação foi **decompostada em 5 componentes principais**, cada um com responsabilidades específicas e repositórios independentes:

### 1. 💳 Payment Service
**Repositório**: [Fiap-Payment](https://github.com/leandrokuranaga/Fiap-Payment)

**Responsabilidades**:
- Processamento de pagamentos via integração Stripe
- Webhooks para confirmação de transações
- Validação de usuários e produtos
- Histórico e status de pagamentos

**Tecnologias**:
- .NET 8 com Arquitetura Hexagonal
- Stripe SDK para processamento
- MySQL para persistência
- Domain-Driven Design (DDD)
- KurrentDB para Event Store
- Pattern Outbox para mensageria

### 2. 👥 CRM Service
**Repositório**: [Fiap-CRM](https://github.com/leandrokuranaga/Fiap-CRM)

**Responsabilidades**:
- Gerenciamento completo de usuários
- Sistema de autenticação JWT
- Biblioteca pessoal de jogos
- Integração com serviços externos

**Tecnologias**:
- .NET 8 com Clean Architecture
- MySQL para dados principais
- KurrentDB para Event Store
- Pattern Outbox para mensageria

### 3. 🎮 Games Service (FCG)
**Repositório**: [FCG](https://github.com/leandrokuranaga/FCG)

**Responsabilidades**:
- Catálogo completo de jogos digitais
- CRUD de games e categorias
- Sistema de recomendações
- Integração com Elasticsearch

**Tecnologias**:
- .NET 8 original (base do monolito)
- PostgreSQL para persistência
- Elasticsearch para busca avançada
- Redis para cache distribuído
- KurrentDB para Event Store
- Pattern Outbox para mensageria

### 4. 📧 Events Service (Serverless)
**Repositório**: [Fiap-Events](https://github.com/leandrokuranaga/Fiap-Events)

**Responsabilidades**:
- Processamento assíncrono de eventos
- Envio de emails de boas-vindas
- Integração com Brevo API
- Deserialização de múltiplos formatos

**Tecnologias**:
- AWS Lambda (.NET 8)
- Amazon SQS como trigger
- Brevo para envio de emails
- AWS Systems Manager para configurações

### 5. 🌐 API Gateway (Proxy)
**Repositório**: [Fiap-Proxy](https://github.com/leandrokuranaga/Fiap-Proxy)

**Responsabilidades**:
- Roteamento inteligente de requisições
- Rate limiting e throttling
- Load balancing entre serviços
- Autenticação e autorização centralizada

**Tecnologias**:
- .NET 8 com YARP (Yet Another Reverse Proxy)
- Configuração dinâmica de rotas
- Middleware customizado para segurança
- Health checks integrados

---

## 🔍 Implementação do Elasticsearch

O Elasticsearch foi implementado como fonte primária de leitura para o catálogo de jogos, priorizando performance nas consultas e permitindo recomendações personalizadas e métricas de popularidade.

🗂️ Estrutura do Índice

O índice é chamado "games" e é criado dinamicamente se não existir, com configuração otimizada para a arquitetura de microserviços, focando em baixa latência de indexação e recuperação:

Configuração do Índice (ElasticSearchService.cs):


**Configuração do Índice**:
```csharp
var createIndexResp = await client.Indices.CreateAsync(IndexName, c => c
    .Settings(s => s
        .NumberOfShards(1)
        .NumberOfReplicas(0)
        .RefreshInterval(TimeSpan.FromSeconds(1))
    )
);
```

### Consultas Avançadas Implementadas

**1. Indexação e Atualização**:
- Indexação Assíncrona: O método IndexGamesAsync é chamado após a criação de um novo jogo no GamesService para garantir que o catálogo do Elastic seja atualizado. Ele também verifica a existência do índice e o cria se necessário.
- Atualização de Popularidade: A função BulkUpdatePopularityAsync é utilizada para atualizar de forma eficiente o campo popularityScore dos jogos, com base na contagem de jogos que os usuários possuem (dados obtidos via CRM Service).

```csharp
var searchResponse = await client.SearchAsync<Game>(s => s
    .Index("games")
    .Query(q => q
        .Bool(b => b
            .Should(
                sh => sh.Match(m => m.Field(f => f.Title).Query(searchTerm).Boost(2)),
                sh => sh.Match(m => m.Field(f => f.Genre).Query(userGenre).Boost(1.5)),
                sh => sh.Terms(t => t.Field(f => f.Tags).Terms(userTags))
            )
        )
    )
);
```

**2. . Busca e Filtragem**:
O serviço expõe dois métodos de busca, priorizando a busca por termo/gênero (simples) e, como fallback, uma busca mais avançada baseada em DSL (Domain Specific Language), que atualmente utiliza filtros de LINQ sobre o resultado do GetAllGamesAsync:

- Busca Simples por Termo ou Gênero (ElasticSearchService.cs):
```csharp
public async Task<IReadOnlyList<GameDocument>> SearchGamesAsync(string? searchTerm = null, string? genre = null, int limit = 50)
{
    // ... Implementa a busca inicial com MatchAll e posterior filtragem em memória (LINQ) ...
    // ... Ordenação padrão: hasActivePromotion (Desc), popularityScore (Desc), price (Asc)
}
```
- Busca Avançada (Simulando DSL) (ElasticSearchService.cs):
```csharp
public async Task<IReadOnlyList<GameDocument>> SearchGamesAsync(string? searchTerm = null, string? genre = null, int limit = 50)
{
    // ... Implementa a busca inicial com MatchAll e posterior filtragem em memória (LINQ) ...
    // ... Ordenação padrão: hasActivePromotion (Desc), popularityScore (Desc), price (Asc)
}
```

**3. Agregações para Métricas de Popularidade
O método GetMostPopularGamesAsync executa uma query complexa de agregações para gerar um objeto de análise de dados, incluindo as métricas mais relevantes do catálogo:
```json
// Trecho do JSON de agregação na função GetMostPopularGamesAsync
{
    "size": 0,
    "aggs": {
        "popular_games": {
            "terms": { "field": "id", "size": 10, "order": { "avg_popularity": "desc" } },
            "aggs": {
                "avg_popularity": { "avg": { "field": "popularityScore" } }
            }
        },
        "genre_distribution": {
            "terms": { "field": "genre.keyword", "size": 10 },
            "aggs": {
                "avg_genre_popularity": { "avg": { "field": "popularityScore" } }
            }
        },
        "popularity_stats": { "stats": { "field": "popularityScore" } },
        "games_with_promotion": {
            "filter": { "term": { "hasActivePromotion": true } },
            // ... Mais agregações aninhadas para top promovidos
        }
    }
}
```

Agregações para Análise (ElasticSearchService.cs):

**4. O Games Service utiliza o Elasticsearch para recomendações segmentadas, aproveitando o campo genre para otimizar as sugestões:

Recomendações por Gênero (ElasticSearchService.cs):
```csharp
public async Task<IReadOnlyList<GameDocument>> GetRecommendationsByGenreAsync(string genre, int userId, int limit = 10)
{
    var resp = await client.SearchAsync<GameDocument>(s => s
        .Indices(IndexName)
        .Query(q => q
            .Bool(b => b
                .Must(m => m.Term(t => t.Field("genre").Value(genre)))
                .Should(sh => sh.Term(t => t.Field("hasActivePromotion").Value(true)))
            )
        )
        // ... Ordenado por: hasActivePromotion (Desc), popularityScore (Desc)
        .Size(limit)
    );
    // ...
}
```

**5. Recomendações Baseadas no Histórico**:
- Análise de jogos comprados pelo usuário
- Sugestões baseadas em gêneros preferidos
- Recomendações por tags similares
- Jogos populares na mesma categoria

---

## ⚡ Implementação Serverless

### AWS Lambda - Events Service

**Função Principal**: `FunctionHandler`

**Fluxo de Processamento**:
```mermaid
sequenceDiagram
    participant CRM as CRM Service
    participant SQS as Amazon SQS
    participant Lambda as Events Lambda
    participant Brevo as Brevo API
    
    CRM->>SQS: Envia UserCreated Event
    SQS->>Lambda: Trigger automático
    Lambda->>Lambda: Deserializa mensagem
    Lambda->>Lambda: Mapeia para CreateAccount
    Lambda->>Brevo: Envia email de boas-vindas
    Brevo-->>Lambda: Confirmação de envio
```

**Triggers Configurados**:
- **SQS Queue**: `lambda-queue` para eventos de usuários
- **Dead Letter Queue**: Para tratamento de falhas
- **Batch Size**: Processamento de até 10 mensagens por execução
- **Retry Policy**: 3 tentativas com backoff exponencial

**Configuração Lambda**:
```yaml
Runtime: .NET 8
Memory: 512 MB
Timeout: 60 segundos
Environment Variables:
  - BREVO_API_KEY (via Parameter Store)
  - FROM_EMAIL=noreply@fcg.com
  - LOG_LEVEL=Information
```

---

## 🛡️ API Gateway com YARP

### Configuração de Roteamento

**Arquivo de Configuração** (`appsettings.json`):
```json
{
  "ReverseProxy": {
    "Routes": {
      "games-route": {
        "ClusterId": "fcg-cluster",
        "Match": { "Path": "/api/v1/games/{**catch-all}" }
      },
      "users-route": {
        "ClusterId": "crm-cluster", 
        "Match": { "Path": "/api/v1/users/{**catch-all}" }
      },
      "payment-route": {
        "ClusterId": "payment-cluster",
        "Match": { "Path": "/api/v1/payment/{**catch-all}" }
      }
    },
    "Clusters": {
      "fcg-cluster": {
        "Destinations": {
          "fcg-destination": {
            "Address": "https://LB-FIAP-714840019.sa-east-1.elb.amazonaws.com/"
          }
        }
      }
    }
  }
}
```

### Funcionalidades Implementadas

**1. Rate Limiting**:
```csharp
services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("api", rateLimiterOptions =>
    {
        rateLimiterOptions.Window = TimeSpan.FromMinutes(1);
        rateLimiterOptions.PermitLimit = 100;
        rateLimiterOptions.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
    });
});
```

**2. Load Balancing**:
- **Round Robin**: Distribuição equitativa entre instâncias
- **Health Checks**: Verificação automática de saúde dos serviços
- **Circuit Breaker**: Proteção contra cascata de falhas

**3. Autenticação Centralizada**:
```csharp
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = configuration["JwtSettings:Issuer"],
            ValidAudience = configuration["JwtSettings:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(configuration["JwtSettings:SecretKey"])
            )
        };
    });
```

---

## 📊 Event Sourcing Implementation

### KurrentDB como Event Store

**Agregados Principais**:
- **PaymentAggregate**: Eventos de transações financeiras
- **UserAggregate**: Eventos do ciclo de vida do usuário
- **GameLibraryAggregate**: Eventos de adição/remoção de jogos

**Exemplo de Event**:
```csharp
public class UserCreatedEvent : IDomainEvent
{
    public Guid UserId { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public DateTime CreatedAt { get; set; }
    public int Version { get; set; }
}
```

**Padrão Outbox**:
```csharp
public class OutboxService : IOutboxService
{
    public async Task PublishAsync(IDomainEvent domainEvent)
    {
        // 1. Salva evento no EventStore
        await _eventStore.SaveAsync(domainEvent);
        
        // 2. Publica na fila SQS
        await _messageBus.PublishAsync(domainEvent);
        
        // 3. Marca como processado
        await _outboxRepository.MarkAsProcessedAsync(domainEvent.Id);
    }
}
```

### Benefícios Implementados

**1. Auditoria Completa**:
- Todos os eventos ficam registrados permanentemente
- Possibilidade de replay de eventos
- Rastreamento completo de mudanças de estado

**2. Eventual Consistency**:
- Garantia de entrega de eventos entre serviços
- Recuperação automática de falhas temporárias
- Sincronização eventual entre microserviços

---

## 📈 Observabilidade e Monitoramento

### Stack de Observabilidade

**OpenTelemetry Integration**:
```csharp
services.AddOpenTelemetry()
    .WithTracing(builder =>
    {
        builder
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddEntityFrameworkCoreInstrumentation()
            .AddJaegerExporter();
    })
    .WithMetrics(builder =>
    {
        builder
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddPrometheusExporter();
    });
```

**Componentes Monitorados**:

| Componente | Ferramenta | Métricas Coletadas |
|------------|------------|-------------------|
| **Distributed Tracing** | Jaeger | Request flow, latência entre serviços |
| **Métricas** | Prometheus + Grafana | CPU, memória, throughput, error rate |
| **Logs** | Grafana Loki | Logs estruturados com correlation ID |
| **Business Metrics** | Custom metrics | Conversão, receita, usuários ativos |

### Dashboards Implementados

**1. Infrastructure Overview**:
- CPU e memória por serviço
- Network I/O e disk usage
- Container health e restart count

**2. Business Metrics**:
- Taxa de conversão de pagamentos
- Jogos mais populares (via Elasticsearch)
- Crescimento de usuários registrados
- Revenue por período

**3. Performance Monitoring**:
- Latência P50, P90, P95, P99
- Error rate por endpoint
- Throughput por microsserviço
- Database connection pool usage

---

## 🔐 Segurança Implementada

### Autenticação e Autorização

**JWT Token Flow**:
1. **Login** → CRM Service gera JWT
2. **API Gateway** → Valida token em todas as requisições
3. **Microserviços** → Recebem contexto do usuário autenticado

**Role-Based Access Control**:
```csharp
[Authorize(Roles = "Admin")]
public class AdminController : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> CreateGame([FromBody] CreateGameRequest request)
    {
        // Apenas admins podem criar jogos
    }
}
```

### Network Security

**Security Groups Implementados**:
- **ALB Public**: Apenas HTTP/HTTPS público
- **ECS Private**: Acesso restrito entre serviços
- **Database Private**: Apenas serviços autorizados
- **Monitoring Private**: Acesso via VPN/Bastion

### Secrets Management

**AWS Systems Manager Parameter Store**:
- Todas as secrets criptografadas (SecureString)
- Acesso via IAM roles específicas
- Rotação automática de API keys
- Auditoria de acessos via CloudTrail

---

## 🚀 CI/CD Pipeline

### Build & Tests

**Pipeline Status**:

| CI | Status |
| --- | --- |
| FCG Service | [![Release](https://github.com/leandrokuranaga/FCG/actions/workflows/release.yml/badge.svg)](https://github.com/leandrokuranaga/FCG/actions/workflows/release.yml) |
| Payment Service | [![Release](https://github.com/leandrokuranaga/Fiap-Payment/actions/workflows/release.yml/badge.svg)](https://github.com/leandrokuranaga/Fiap-Payment/actions/workflows/release.yml) |
| CRM Service | [![Release](https://github.com/leandrokuranaga/Fiap-CRM/actions/workflows/release.yml/badge.svg)](https://github.com/leandrokuranaga/Fiap-CRM/actions/workflows/release.yml) |
| Proxy Gateway | [![Release](https://github.com/leandrokuranaga/Fiap-Proxy/actions/workflows/release.yml/badge.svg)](https://github.com/leandrokuranaga/Fiap-Proxy/actions/workflows/release.yml) |
| Events Service | [![Release](https://github.com/leandrokuranaga/Fiap-Events/actions/workflows/release.yml/badge.svg)](https://github.com/leandrokuranaga/Fiap-Events/actions/workflows/release.yml) |

### Deployment Status

| CD | Status |
| --- | --- |
| Docker Hub | [![Deploy Docker Hub](https://github.com/leandrokuranaga/FCG/actions/workflows/deploy-dockerhub.yml/badge.svg)](https://github.com/leandrokuranaga/FCG/actions/workflows/deploy-dockerhub.yml) |
| AWS ECS | [![Deploy AWS](https://github.com/leandrokuranaga/FCG/actions/workflows/deploy-aws.yml/badge.svg)](https://github.com/leandrokuranaga/FCG/actions/workflows/deploy-aws.yml) |

### Pipeline Features

**Cada Microserviço possui**:
- ✅ Testes unitários automatizados
- ✅ Testes de integração
- ✅ Build e push para Docker Hub
- ✅ Deploy automático no AWS ECS
- ✅ Health checks pós-deploy
- ✅ Rollback automático em falhas

---

## 📊 Comparação: Monolito vs Microserviços

### Antes (Fase 1 & 2) - Arquitetura Monolítica

| Aspecto | Configuração |
|---------|-------------|
| **Repositórios** | 1 repositório único |
| **Deploy** | Deploy único de toda aplicação |
| **Escalabilidade** | Escala toda a aplicação |
| **Tecnologia** | Stack única (.NET + PostgreSQL) |
| **Falhas** | Falha em um módulo afeta tudo |

### Agora (Fase 3) - Arquitetura de Microserviços

| Aspecto | Configuração |
|---------|-------------|
| **Repositórios** | 5 repositórios especializados |
| **Deploy** | Deploy independente por serviço |
| **Escalabilidade** | Escala conforme demanda específica |
| **Tecnologia** | Stack otimizada por serviço |
| **Falhas** | Isolamento de falhas por contexto |

### Benefícios Alcançados

**1. Escalabilidade**:
- Payment Service: Escala conforme volume transações
- Games Service: Escala conforme consultas de catálogo
- Events Service: Serverless com scaling automático

**2. Resiliência**:
- Circuit breakers entre serviços
- Retry policies com backoff
- Graceful degradation

**3. Desenvolvimento**:
- Teams independentes por serviço
- Deploy contínuo sem interdependência
- Tecnologias específicas por contexto

---

## 📚 Documentação e Links

### Repositórios da Fase 3

| Serviço | Repositório | Tecnologia Principal |
|---------|-------------|---------------------|
| **Games Service** | [FCG](https://github.com/leandrokuranaga/FCG) | .NET 8 + PostgreSQL + Elasticsearch |
| **Payment Service** | [Fiap-Payment](https://github.com/leandrokuranaga/Fiap-Payment) | .NET 8 + MySQL + Stripe |
| **CRM Service** | [Fiap-CRM](https://github.com/leandrokuranaga/Fiap-CRM) | .NET 8 + MySQL + KurrentDB |
| **Events Service** | [Fiap-Events](https://github.com/leandrokuranaga/Fiap-Events) | AWS Lambda + .NET 8 + Brevo |
| **API Gateway** | [Fiap-Proxy](https://github.com/leandrokuranaga/Fiap-Proxy) | .NET 8 + YARP |

### Documentação Técnica

- [📘 Wiki Principal](https://github.com/leandrokuranaga/FCG/wiki)
- [🏗️ Arquitetura](https://github.com/leandrokuranaga/FCG/wiki/Arquitetura)
- [☁️ Infraestrutura AWS](https://github.com/leandrokuranaga/FCG/wiki/Infraestrutura-AWS)
- [🔧 Guia de Contribuição](https://github.com/leandrokuranaga/FCG/wiki/Guia-de-Contribuição)

### Diagramas e Modelagem

- [🔗 Arquitetura AWS Completa](https://miro.com/app/board/uXjVIE-KxU8=/)
- [🔗 Event Storming Original](https://miro.com/app/board/uXjVIE-KxU8=/?share_link_id=93392242022)
- [📊 Fluxo de Comunicação](Fluxo-Comunicacao-Microservicos)

---

## 🎯 Requisitos da Fase 3 - Status

### ✅ Requisitos Obrigatórios Atendidos

- [x] **Migração para Microsserviços**: 5 serviços especializados criados
- [x] **Separação em Repositórios**: Cada serviço em repo independente  
- [x] **Elasticsearch**: Implementado para busca e agregação de jogos
- [x] **Serverless**: AWS Lambda para processamento de emails
- [x] **API Gateway**: YARP implementado com roteamento e segurança
- [x] **Event Sourcing**: KurrentDB para auditoria completa
- [x] **Observabilidade**: OpenTelemetry + Jaeger + Prometheus + Grafana
- [x] **CI/CD**: Pipelines independentes para cada serviço
- [x] **Deploy na Cloud**: AWS ECS com Load Balancers

### ⚡ Funcionalidades Opcionais Implementadas

- [x] **JWT Authentication**: Autenticação centralizada via API Gateway
- [x] **Rate Limiting**: Proteção contra sobrecarga nos serviços
- [x] **Distributed Tracing**: Rastreamento completo entre microserviços
- [x] **Health Checks**: Monitoramento de saúde automatizado
- [x] **Auto Scaling**: Escalabilidade automática baseada em métricas

---

## 🏆 Conclusão da Fase 3

A **Fase 3** do projeto FIAP Cloud Games representa uma **transformação completa da arquitetura**, migrando de um monolito para uma solução moderna de microserviços com:

- **5 serviços especializados** com responsabilidades bem definidas
- **Elasticsearch** para buscas avançadas e recomendações inteligentes  
- **AWS Lambda** para processamento serverless eficiente
- **YARP API Gateway** para roteamento e segurança centralizados
- **Event Sourcing** completo para auditoria e consistência
- **Observabilidade 360°** com traces, métricas e logs distribuídos
- **CI/CD robusto** com deploy independente por serviço
- **Infraestrutura AWS** escalável e resiliente

A solução final demonstra domínio completo dos conceitos de **arquitetura de software moderna**, **cloud-native development**, e **DevOps practices**, preparando a plataforma para crescimento e evolução contínua.

---

*Documentação criada para o Tech Challenge - Fase 3*  
*FIAP Cloud Games Team* 🎮