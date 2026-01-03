# Tech Challenge Fase 4 - Arquitetura de Microsservicos FIAP Cloud Games

## Sumario

- [Visao Geral](#visao-geral)
- [Arquitetura do Sistema](#arquitetura-do-sistema)
- [Microsservicos](#microsservicos)
- [1. Comunicacao Assincrona entre Microsservicos](#1-comunicacao-assincrona-entre-microsservicos)
- [2. Otimizacao de Imagens Docker](#2-otimizacao-de-imagens-docker)
- [3. Orquestracao com Kubernetes](#3-orquestracao-com-kubernetes)
- [4. Monitoramento](#4-monitoramento)
- [Requisitos Tecnicos Implementados](#requisitos-tecnicos-implementados)
- [Como Executar](#como-executar)
- [Referencias](#referencias)

---

## Visao Geral

Este documento descreve a arquitetura e os requisitos tecnicos para a plataforma **FIAP Cloud Games (FCG)**, um ecossistema de microsservicos para gerenciamento de jogos digitais, usuarios e pagamentos.

O projeto foi desenvolvido para atender aos requisitos do **Tech Challenge Fase 4** da FIAP, implementando:

- **Comunicacao assincrona** entre microsservicos com AWS SQS
- **Imagens Docker otimizadas** com Alpine Linux
- **Orquestracao Kubernetes** com HPA para auto-scaling
- **Monitoramento completo** com Prometheus, Grafana, Jaeger e Loki

---

## Arquitetura do Sistema

```
                                    +---------------------+
                                    |      Clientes       |
                                    |  (Web/Mobile/API)   |
                                    +---------+-----------+
                                              |
                                    +---------v-----------+
                                    |    Fiap-Proxy       |
                                    |   (API Gateway)     |
                                    |  - YARP Reverse     |
                                    |  - Rate Limiting    |
                                    |  - Load Balancing   |
                                    |  - JWT Auth         |
                                    +---------+-----------+
                                              |
              +-------------------------------+-------------------------------+
              |                               |                               |
    +---------v---------+          +----------v----------+          +---------v---------+
    |      FCG API      |          |     Fiap-CRM        |          |   Fiap-Payment    |
    |   (Games/Catalog) |<-------->|  (Users/Auth)       |<-------->|   (Payments)      |
    |                   |          |                     |          |                   |
    |  - PostgreSQL     |          |  - MySQL            |          |  - MySQL          |
    |  - MongoDB        |          |  - Redis            |          |  - Stripe         |
    |  - Elasticsearch  |          |  - KurrentDB        |          |  - Redis          |
    |  - Redis          |          |                     |          |                   |
    +---------+---------+          +----------+----------+          +---------+---------+
              |                               |                               |
              |                               |          +--------------------+
              |                               |          |
              |                    +----------v----------v----------+
              |                    |         AWS SQS                |
              |                    |                                |
              |                    |  - crm-queue                   |
              |                    |  - lambda-queue                |
              +------------------>|  - payment-queue               |
                                   +--------------+-----------------+
                                                  |
                                        +---------v---------+
                                        |   Fiap-Events     |
                                        |  (AWS Lambda)     |
                                        |                   |
                                        |  - Email Service  |
                                        |  - Notifications  |
                                        +-------------------+
```

---

## Microsservicos

| Servico | Descricao | Tecnologias | Porta | Imagem Docker |
|---------|-----------|-------------|-------|---------------|
| **FCG (Games API)** | API principal de jogos, catalogo e biblioteca | .NET 8, PostgreSQL, MongoDB, Elasticsearch, Redis | 8080 | `kuranaga/fcg:latest` |
| **Fiap-CRM** | Gerenciamento de usuarios e autenticacao | .NET 8, MySQL, Redis, KurrentDB | 8080 | `kuranaga/fiap-crm:latest` |
| **Fiap-Payment** | Processamento de pagamentos com Stripe | .NET 8, MySQL, Stripe, AWS SQS | 8080 | `kuranaga/fiap-payment:latest` |
| **Fiap-Events** | Sistema de notificacoes por email | .NET 8, AWS Lambda, AWS SQS | - | AWS Lambda |
| **Fiap-Proxy** | API Gateway com YARP | .NET 8, YARP | 8080 | `kuranaga/fiap-proxy:latest` |

### Detalhes de Cada Microsservico

#### FCG (Games API)
- **Arquitetura**: Clean Architecture com DDD
- **Persistencia**: PostgreSQL (transacional), MongoDB (leitura otimizada), Elasticsearch (busca)
- **Cache**: Redis com invalidacao por tags
- **Event Sourcing**: Outbox Pattern com KurrentDB
- **Endpoints principais**:
  - `GET /api/v1/games` - Listar jogos
  - `GET /api/v1/games/{id}` - Buscar jogo por ID
  - `GET /api/v1/games/popular` - Jogos populares
  - `POST /api/v1/games` - Criar novo jogo

#### Fiap-CRM (Users API)
- **Arquitetura**: Clean Architecture com DDD
- **Persistencia**: MySQL com Entity Framework Core
- **Cache**: Redis para sessoes
- **Integracao**: FCG API para biblioteca de jogos
- **Endpoints principais**:
  - `POST /api/v1/auth/login` - Autenticacao JWT
  - `POST /api/v1/users/create` - Criar usuario
  - `GET /api/v1/users` - Listar usuarios (admin)
  - `GET /api/v1/users/users-games` - Biblioteca do usuario

#### Fiap-Payment (Payments API)
- **Arquitetura**: Hexagonal Architecture
- **Persistencia**: MySQL
- **Integracao**: Stripe para pagamentos
- **Mensageria**: AWS SQS para eventos de compra
- **Endpoints principais**:
  - `POST /api/v1/payment` - Criar pagamento
  - `POST /api/v1/webhook/stripe` - Webhook Stripe

#### Fiap-Events (Lambda)
- **Plataforma**: AWS Lambda
- **Trigger**: AWS SQS (lambda-queue)
- **Funcao**: Envio de emails de boas-vindas

#### Fiap-Proxy (API Gateway)
- **Tecnologia**: YARP (Yet Another Reverse Proxy)
- **Funcionalidades**: Rate limiting, load balancing, JWT auth
- **Roteamento**: `/api/*` para microsservicos

---

## 1. Comunicacao Assincrona entre Microsservicos

### Tecnologia Utilizada: AWS SQS

O projeto utiliza **Amazon Simple Queue Service (SQS)** para comunicacao assincrona, garantindo desacoplamento e resiliencia entre os servicos.

### Fluxos de Eventos Implementados

#### 1.1 Fluxo de Criacao de Usuario

```
+-------------+     +-------------+     +-------------+     +-------------+
|  Fiap-CRM   |---->|  crm-queue  |---->|  KurrentDB  |     |             |
|  (Create    |     |             |     |  (Outbox)   |     |             |
|   User)     |     +-------------+     +-------------+     |             |
|             |                                             |             |
|             |---->|lambda-queue |------------------------>| Fiap-Events |
|             |     |             |                         |  (Lambda)   |
+-------------+     +-------------+                         +-------------+
                                                                  |
                                                                  v
                                                           Email de Boas-vindas
```

#### 1.2 Fluxo de Pagamento

```
+-------------+     +-------------+     +-------------+     +-------------+
|   Cliente   |---->|Fiap-Payment |---->|   Stripe    |---->|  Webhook    |
+-------------+     +-------------+     +-------------+     +------+------+
                                                                   |
                                                                   v
                                                            +-------------+
                                                            |  crm-queue  |
                                                            +------+------+
                                                                   |
                                                                   v
                                                            +-------------+
                                                            |  Fiap-CRM   |
                                                            | (Add Game   |
                                                            |  to Library)|
                                                            +-------------+
```

### Eventos Implementados

| Evento | Producer | Consumer | Fila | Descricao |
|--------|----------|----------|------|-----------|
| `CreateUserIntegrationEvent` | Fiap-CRM | Fiap-Events | lambda-queue | Email de boas-vindas |
| `PaymentCompletedEvent` | Fiap-Payment | Fiap-CRM | crm-queue | Adiciona jogo a biblioteca |
| `UserCreatedEvent` | Fiap-CRM | KurrentDB | crm-queue | Outbox pattern |
| `UserUpdatedEvent` | Fiap-CRM | KurrentDB | crm-queue | Atualizacao de usuario |
| `UserDeletedEvent` | Fiap-CRM | KurrentDB | crm-queue | Exclusao de usuario |

### Handlers de Eventos (Fiap-CRM)

```csharp
// Implementados em Fiap.CRM.Infra.HandleBus
- AddGameToUserLibraryHandler  // Processa compras do fiap-payment
- CreatedUserHandler           // Eventos de criacao de usuarios
- UpdatedUserHandler           // Eventos de atualizacao
- DeletedUserHandler           // Eventos de exclusao
```

### Configuracao AWS SQS

```json
{
  "ServiceBus": {
    "AccessKey": "AWS_ACCESS_KEY",
    "SecretKey": "AWS_SECRET_KEY",
    "Region": "sa-east-1",
    "FCGQueueName": "payment-queue"
  }
}
```

---

## 2. Otimizacao de Imagens Docker

### Objetivo

Criar imagens Docker **otimizadas e seguras**, utilizando imagens base Alpine (~100MB vs ~200MB Debian) e eliminando configuracoes desnecessarias.

### Dockerfile Padrao (Exemplo: FCG API)

```dockerfile
# =============================================================================
# DOCKERFILE OTIMIZADO - FCG API
# Imagem base: Alpine (~100MB vs ~200MB debian)
# =============================================================================

# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

# Copiar apenas os .csproj primeiro (melhor cache de layers)
COPY ["src/Fiap.Api/Fiap.Api.csproj", "src/Fiap.Api/"]
COPY ["src/Fiap.Application/Fiap.Application.csproj", "src/Fiap.Application/"]
COPY ["src/Fiap.Domain/Fiap.Domain.csproj", "src/Fiap.Domain/"]
# ... demais projetos

# Restore com cache
RUN dotnet restore "src/Fiap.Api/Fiap.Api.csproj"

# Copiar codigo fonte
COPY . .

# Build e publish
WORKDIR "/src/src/Fiap.Api"
RUN dotnet publish "Fiap.Api.csproj" \
    -c $BUILD_CONFIGURATION \
    -o /app/publish \
    --no-restore \
    /p:UseAppHost=false

# =============================================================================
# Runtime stage - Imagem final otimizada
# =============================================================================
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final

# Labels para metadata
LABEL maintainer="FIAP Team" \
      app="fcg-api" \
      version="1.0"

# Instalar dependencias e criar usuario nao-root
RUN apk add --no-cache \
        icu-libs \
        tzdata \
    && addgroup -g 1000 appgroup \
    && adduser -u 1000 -G appgroup -s /bin/sh -D appuser

# Configurar timezone
ENV TZ=America/Sao_Paulo \
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false \
    ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_ENVIRONMENT=Production

WORKDIR /app

# Copiar artefatos do build
COPY --from=build --chown=appuser:appgroup /app/publish .

# Usar usuario nao-root
USER appuser

EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1

ENTRYPOINT ["dotnet", "Fiap.Api.dll"]
```

### Boas Praticas Implementadas

| Pratica | Implementacao | Beneficio |
|---------|---------------|-----------|
| **Multi-stage build** | SDK para build, ASP.NET para runtime | Imagem final menor |
| **Imagem Alpine** | `mcr.microsoft.com/dotnet/aspnet:8.0-alpine` | ~100MB vs ~200MB |
| **Usuario nao-root** | `USER appuser` | Seguranca |
| **Cache de layers** | COPY .csproj primeiro, depois codigo | Build mais rapido |
| **Health check** | HEALTHCHECK com wget | Monitoramento |
| **Labels** | Metadata da imagem | Rastreabilidade |

### .dockerignore

```
**/bin
**/obj
**/out
**/.git
**/.vs
**/.idea
**/node_modules
**/*.md
**/test
**/*.Tests
.env*
docker-compose*
```

---

## 3. Orquestracao com Kubernetes

### Objetivo

Implementar **orquestracao de containers** com Kubernetes para garantir alta escalabilidade com HPA (Horizontal Pod Autoscaler).

### Estrutura dos Manifests (Cada Microsservico)

```
k8s/
├── configmap.yaml      # Configuracoes nao-sensiveis
├── secret.yaml         # Credenciais e dados sensiveis
├── deployment.yaml     # Definicao dos pods
├── service.yaml        # Exposicao dos servicos
├── hpa.yaml            # Auto-scaling horizontal
├── ingress.yaml        # Roteamento externo (apenas Proxy)
└── kustomization.yaml  # Agregador de recursos
```

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fcg-api
  labels:
    app: fcg-api
    tier: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fcg-api
  template:
    metadata:
      labels:
        app: fcg-api
        tier: backend
    spec:
      containers:
        - name: fcg-api
          image: kuranaga/fcg:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
              protocol: TCP
          envFrom:
            - configMapRef:
                name: fcg-config
            - secretRef:
                name: fcg-secrets
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20
            timeoutSeconds: 5
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
      restartPolicy: Always
```

### Horizontal Pod Autoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fcg-api-hpa
  labels:
    app: fcg-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fcg-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
        - type: Pods
          value: 4
          periodSeconds: 15
      selectPolicy: Max
```

### Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fcg-api
spec:
  selector:
    app: fcg-api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

### Ingress (Fiap-Proxy)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fiap-ingress
  labels:
    app: proxy-gateway
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "30"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/limit-rps: "100"
    nginx.ingress.kubernetes.io/limit-connections: "50"
spec:
  ingressClassName: nginx
  rules:
    - host: api.fiap.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: proxy-service
                port:
                  number: 80
```

### ConfigMap e Secret

```yaml
# ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: fcg-config
data:
  ASPNETCORE_ENVIRONMENT: "Production"
  Elasticsearch__Uri: "http://elasticsearch:9200"
  MongoDb__Database: "FCG"

# Secret
apiVersion: v1
kind: Secret
metadata:
  name: fcg-secrets
type: Opaque
data:
  ConnectionStrings__FCGConnection: <base64-encoded>
  ConnectionStrings__Redis: <base64-encoded>
  ServiceBus__AccessKey: <base64-encoded>
  ServiceBus__SecretKey: <base64-encoded>
```

### Recursos por Microsservico

| Servico | CPU Request | CPU Limit | Memory Request | Memory Limit | Min Replicas | Max Replicas |
|---------|-------------|-----------|----------------|--------------|--------------|--------------|
| FCG API | 250m | 500m | 256Mi | 512Mi | 2 | 10 |
| CRM API | 250m | 500m | 256Mi | 512Mi | 2 | 10 |
| Payment API | 250m | 500m | 256Mi | 512Mi | 2 | 10 |
| Proxy Gateway | 100m | 250m | 128Mi | 256Mi | 2 | 10 |

### Comandos de Deploy

```bash
# Aplicar todos os recursos com kustomize
kubectl apply -k k8s/

# Ou aplicar individualmente
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml

# Verificar status
kubectl get pods -l app=fcg-api
kubectl get hpa
kubectl top pods
```

---

## 4. Monitoramento

### Stack de Observabilidade

```
+-----------------------------------------------------------------------------+
|                         OBSERVABILIDADE - FCG                                |
|                                                                              |
|  +---------------+  +---------------+  +---------------+                    |
|  |    METRICAS   |  |      LOGS     |  |     TRACES    |                    |
|  |   Prometheus  |  |   Loki + ELK  |  |     Jaeger    |                    |
|  |   (port 9090) |  | (port 3100)   |  |  (port 16686) |                    |
|  +-------+-------+  +-------+-------+  +-------+-------+                    |
|          |                  |                  |                             |
|          +------------------+------------------+                             |
|                             |                                                |
|                  +----------v----------+                                    |
|                  |      Grafana        |                                    |
|                  |    (port 3000)      |                                    |
|                  |   admin:admin123    |                                    |
|                  +---------------------+                                    |
|                                                                              |
|  +---------------+  +---------------+  +---------------+                    |
|  |   Elasticsearch|  |     Kibana    |  |    Filebeat   |                    |
|  |   (port 9201) |  |  (port 5601)  |  |   (log ship)  |                    |
|  +---------------+  +---------------+  +---------------+                    |
+-----------------------------------------------------------------------------+
```

### Componentes de Monitoramento

| Componente | Porta | Funcao |
|------------|-------|--------|
| **Prometheus** | 9090 | Coleta de metricas |
| **Grafana** | 3000 | Dashboards e visualizacao |
| **Jaeger** | 16686 | Distributed tracing |
| **Loki** | 3100 | Agregacao de logs |
| **Elasticsearch** | 9201 | Busca e indexacao de logs |
| **Kibana** | 5601 | Visualizacao de logs |
| **Filebeat** | - | Shipping de logs para Elasticsearch |

### APM - Application Performance Monitoring

#### OpenTelemetry (Distributed Tracing)

```csharp
// Configuracao nos microsservicos
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddJaegerExporter());
```

#### Health Checks

| Servico | Endpoint | Verificacoes |
|---------|----------|--------------|
| FCG API | `/health` | PostgreSQL, MongoDB, Redis, Elasticsearch |
| Fiap-CRM | `/health` | MySQL, Redis |
| Fiap-Payment | `/health`, `/health/ready` | MySQL, Stripe |
| Fiap-Proxy | `/health` | Upstream services |

#### Logging Estruturado (Serilog)

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.GrafanaLoki("http://loki:3100")
    .Enrich.FromLogContext()
    .Enrich.WithCorrelationId()
    .CreateLogger();
```

### Metricas para Autoscaling

| Metrica | Descricao | Threshold HPA |
|---------|-----------|---------------|
| CPU Utilization | Uso de CPU do pod | 70% |
| Memory Utilization | Uso de memoria do pod | 80% |

### Docker Compose (Desenvolvimento)

```yaml
services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:9.5.2
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin123

  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"
      - "14268:14268"

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.1.3
    ports:
      - "9201:9200"

  kibana:
    image: docker.elastic.co/kibana/kibana:9.1.3
    ports:
      - "5601:5601"
```

---

## Requisitos Tecnicos Implementados

### Comunicacao entre Microsservicos

- [x] Implementar AWS SQS para comunicacao entre os microsservicos
- [x] Criar eventos assincronos para pagamentos (`PaymentCompletedEvent`)
- [x] Criar eventos assincronos para notificacoes (`CreateUserIntegrationEvent`)
- [x] Implementar Outbox Pattern com KurrentDB
- [ ] (Opcional) Configurar retry policy
- [ ] (Opcional) Implementar dead-letter queues

### Containerizacao com Docker

- [x] Criar Dockerfiles para todos os microsservicos
- [x] Utilizar imagens base otimizadas (Alpine)
- [x] Implementar multi-stage builds
- [x] Configurar usuario nao-root
- [x] Adicionar health checks nos Dockerfiles

### Orquestracao com Kubernetes

- [x] Criar manifests Kubernetes para cada microsservico
- [x] Definir Deployments com probes (liveness/readiness)
- [x] Configurar Services (ClusterIP)
- [x] Implementar HPA (Horizontal Pod Autoscaler)
- [x] Criar ConfigMaps para configuracoes
- [x] Criar Secrets para dados sensiveis
- [x] Utilizar Kustomize para agregacao
- [x] Configurar Ingress para roteamento externo

### Monitoramento

- [x] Implementar APM com OpenTelemetry/Jaeger
- [x] Expor metricas para Prometheus (`/metrics`)
- [x] Configurar Health Checks em todos os servicos
- [x] Implementar logging estruturado com Serilog
- [x] Configurar Grafana para dashboards
- [x] Configurar Elasticsearch + Kibana para logs
- [ ] (Opcional) Implementar Zabbix para alertas

---

## Como Executar

### Pre-requisitos

- Docker e Docker Compose
- Kubernetes cluster (Minikube, EKS, AKS, GKE)
- kubectl configurado
- AWS CLI (para SQS)

### Desenvolvimento Local (Docker Compose)

```bash
# Clonar os repositorios
git clone https://github.com/leandrokuranaga/FCG
git clone https://github.com/leandrokuranaga/fiap-crm
git clone https://github.com/leandrokuranaga/fiap-payment
git clone https://github.com/leandrokuranaga/fiap-proxy
git clone https://github.com/leandrokuranaga/Fiap-Events

# Subir infraestrutura (FCG)
cd FCG
docker-compose up -d

# Build das imagens
docker build -t kuranaga/fcg:latest -f src/Fiap.Api/Dockerfile .
```

### Deploy Kubernetes

```bash
# Criar namespace
kubectl create namespace fiap-games

# Aplicar manifests de cada microsservico
kubectl apply -k FCG/k8s/
kubectl apply -k Fiap-CRM/k8s/
kubectl apply -k Fiap-Payment/k8s/
kubectl apply -k Fiap-Proxy/k8s/

# Verificar deployments
kubectl get deployments -n fiap-games
kubectl get pods -n fiap-games
kubectl get hpa -n fiap-games
```

---

## Referencias

### Repositorios do Projeto

| Servico | Repositorio | Docker Hub |
|---------|-------------|------------|
| FCG (Games API) | [github.com/leandrokuranaga/FCG](https://github.com/leandrokuranaga/FCG) | `kuranaga/fcg` |
| Fiap-CRM | [github.com/leandrokuranaga/fiap-crm](https://github.com/leandrokuranaga/fiap-crm) | `kuranaga/fiap-crm` |
| Fiap-Payment | [github.com/leandrokuranaga/fiap-payment](https://github.com/leandrokuranaga/fiap-payment) | `kuranaga/fiap-payment` |
| Fiap-Events | [github.com/leandrokuranaga/Fiap-Events](https://github.com/leandrokuranaga/Fiap-Events) | AWS Lambda |
| Fiap-Proxy | [github.com/leandrokuranaga/fiap-proxy](https://github.com/leandrokuranaga/fiap-proxy) | `kuranaga/fiap-proxy` |

### Documentacao Externa

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [AWS SQS Developer Guide](https://docs.aws.amazon.com/sqs/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [OpenTelemetry .NET](https://opentelemetry.io/docs/instrumentation/net/)
- [YARP Documentation](https://microsoft.github.io/reverse-proxy/)

### CI/CD Status

| Servico | Build | Docker Hub | AWS Deploy |
|---------|-------|------------|------------|
| FCG | [![Build](https://github.com/leandrokuranaga/FCG/actions/workflows/validate-pr.yml/badge.svg)](https://github.com/leandrokuranaga/FCG/actions) | [![Docker](https://github.com/leandrokuranaga/FCG/actions/workflows/deploy-dockerhub.yml/badge.svg)](https://github.com/leandrokuranaga/FCG/actions) | [![AWS](https://github.com/leandrokuranaga/FCG/actions/workflows/deploy-aws.yml/badge.svg)](https://github.com/leandrokuranaga/FCG/actions) |
| Fiap-CRM | [![Build](https://github.com/leandrokuranaga/fiap-crm/actions/workflows/validate-pr.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-crm/actions) | [![Docker](https://github.com/leandrokuranaga/fiap-crm/actions/workflows/deploy-dockerhub.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-crm/actions) | [![AWS](https://github.com/leandrokuranaga/fiap-crm/actions/workflows/deploy-aws.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-crm/actions) |
| Fiap-Payment | [![Build](https://github.com/leandrokuranaga/fiap-payment/actions/workflows/validate-pr.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-payment/actions) | [![Docker](https://github.com/leandrokuranaga/fiap-payment/actions/workflows/deploy-dockerhub.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-payment/actions) | [![AWS](https://github.com/leandrokuranaga/fiap-payment/actions/workflows/deploy-aws.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-payment/actions) |
| Fiap-Proxy | [![Build](https://github.com/leandrokuranaga/fiap-proxy/actions/workflows/validate-pr.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-proxy/actions) | [![Docker](https://github.com/leandrokuranaga/fiap-proxy/actions/workflows/deploy-dockerhub.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-proxy/actions) | [![AWS](https://github.com/leandrokuranaga/fiap-proxy/actions/workflows/deploy-aws.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-proxy/actions) |
| Fiap-Events | [![Build](https://github.com/leandrokuranaga/Fiap-Events/actions/workflows/validate-pr.yml/badge.svg)](https://github.com/leandrokuranaga/Fiap-Events/actions) | - | [![AWS](https://github.com/leandrokuranaga/Fiap-Events/actions/workflows/deploy-aws.yml/badge.svg)](https://github.com/leandrokuranaga/Fiap-Events/actions) |
