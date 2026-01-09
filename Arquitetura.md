# 🏗️ Arquitetura - FIAP Cloud Games

Esta página documenta a arquitetura completa do projeto FIAP Cloud Games, que evoluiu de um monolito para uma arquitetura de microserviços moderna na AWS.

<img alt="FCG- drawio" src="https://github.com/user-attachments/assets/f1137a19-b0d7-4db4-b7d3-f8f5216d6e34" />

---

## 📋 Visão Geral da Arquitetura

O FCG implementa uma **arquitetura de microserviços** com os seguintes princípios:

- **Separação de Responsabilidades**: Cada serviço tem um domínio bem definido
- **Comunicação Assíncrona**: Eventos via SQS para desacoplamento
- **Consistência Eventual**: Pattern Outbox para garantir integridade
- **API Gateway**: Ponto único de entrada com proxy reverso
- **Orquestração Kubernetes**: Gerenciamento automatizado de containers via Amazon EKS
- **Observabilidade Completa**: Logs, métricas e tracing distribuído

---

## 🧩 Microserviços do Ecossistema

### 1. 🎮 FCG Game API
**Repositório**: [FCG](https://github.com/leandrokuranaga/FCG)

**Responsabilidades**:
- Catálogo de jogos digitais
- CRUD de games (Create, Read, Update, Delete)
- Gerenciamento de categorias

**Tecnologias**:
- .NET 8 com ASP.NET Core
- PostgreSQL para persistência
- Redis para cache
- MongoDB para consultas rápidas
- SQS para mensageria
- Pattern Outbox para mensageria

### 2. 💳 Payment Service
**Repositório**: [Fiap-Payment](https://github.com/leandrokuranaga/Fiap-Payment)

**Responsabilidades**:
- Processamento de pagamentos via Stripe
- Validação de usuários e produtos
- Webhooks para eventos de pagamento
- Histórico de transações

**Tecnologias**:
- .NET 8 com Arquitetura Hexagonal
- MySQL para persistência
- Stripe SDK para pagamentos
- Domain-Driven Design (DDD)

### 3. 👥 CRM Service
**Repositório**: [Fiap-CRM](https://github.com/leandrokuranaga/Fiap-CRM)

**Responsabilidades**:
- Gerenciamento de usuários
- Biblioteca pessoal de jogos
- Integração com Payment Service
- Eventos de usuário (criação, atualização)

**Tecnologias**:
- .NET 8 com Clean Architecture
- MySQL para dados principais
- KurrentDB para Event Store
- Pattern Outbox para mensageria

### 4. 🌐 API Gateway (Proxy)
**Repositório**: [Fiap-Proxy](https://github.com/leandrokuranaga/Fiap-Proxy)

**Responsabilidades**:
- Proxy reverso com YARP
- Rate limiting e throttling
- Roteamento inteligente
- Load balancing entre instâncias

**Tecnologias**:
- .NET 8 com YARP
- Configuração dinâmica de rotas
- Middleware para autenticação
- Health checks

### 5. 📧 Events Service
**Repositório**: [leandrokuranaga/Fiap-Events](https://github.com/leandrokuranaga/Fiap-Events)

**Responsabilidades**:
- Processamento de eventos via SQS triggers
- Envio de emails de boas-vindas
- Deserialização de múltiplos formatos de mensagem
- Integração com Brevo para emails transacionais

**Tecnologias**:
- .NET 8 com AWS Lambda
- Amazon SQS como trigger
- AWS Systems Manager para configurações
- Brevo API para envio de emails

---

## ☁️ Infraestrutura AWS

### 🌐 Componentes de Rede

#### VPC (Virtual Private Cloud)
- **Região**: `sa-east-1` (São Paulo)
- **Sub-redes Públicas**: Para Load Balancer e NAT Gateway
- **Sub-redes Privadas**: Para containers EKS e databases
- **Security Groups**: Firewall por camadas

#### Application Load Balancer (ALB)
- Distribuição de tráfego HTTPS
- Health checks automáticos
- Target Groups para ECS e EC2 Services
- Certificados SSL/TLS

## 🐳 Orquestração de Containers com Kubernetes

### Amazon EKS (Elastic Kubernetes Service)

#### Cluster Configuration
- **Cluster Name**: `FIAP-AWS-EKS`
- **Kubernetes Version**: Latest stable
- **Região**: `sa-east-1` (São Paulo)
- **Node Groups**: Auto-scaling baseado em demanda
- **Managed Node Groups**: Gerenciamento automático de patches e atualizações

<img width="3210" height="2226" alt="FCG-K8S drawio" src="https://github.com/user-attachments/assets/c800b34b-df51-417a-8eee-13801b45127c" />

#### Recursos Kubernetes Implementados

##### Deployments
- **Rolling Updates**: Atualizações graduais sem downtime
- **Replica Sets**: Garantia de disponibilidade com múltiplas réplicas
- **Auto-scaling**: HPA (Horizontal Pod Autoscaler) baseado em CPU/memória
- **Resource Limits**: Quotas definidas por deployment

##### Services
- **ClusterIP**: Comunicação interna entre microserviços
- **LoadBalancer**: Exposição de serviços via ALB
- **Service Discovery**: DNS interno do Kubernetes para resolução de nomes

##### Ingress Controller
- **AWS Load Balancer Controller**: Roteamento externo via ALB
- **Path-based routing**: Distribuição de tráfego por rotas
- **SSL/TLS Termination**: Certificados gerenciados no ALB
- **Annotations**: Configurações avançadas de balanceamento

##### ConfigMaps e Secrets
- **ConfigMaps**: Configurações não-sensíveis (URLs, features flags)
- **Secrets**: Credenciais sensíveis (database passwords, API keys)
- **AWS Secrets Manager Integration**: Sincronização automática de secrets
- **External Secrets Operator**: Gerenciamento centralizado

##### Health Probes
- **Liveness Probe**: Reinicia pod com falha (endpoint `/health`)
- **Readiness Probe**: Remove pod do balanceamento quando não está pronto
- **Startup Probe**: Aguarda inicialização de aplicações lentas
- **Configuração**: Intervalo de 30s, 3 tentativas de retry
### 🗄️ Camada de Dados

#### Instâncias EC2 Privadas
| Serviço | Finalidade | Porta |
|---------|------------|-------|
| **PostgreSQL** | Banco principal (FCG) | 5432 |
| **MySQL** | Bancos CRM/Payment | 3306 |
| **Redis** | Cache distribuído | 6379 |
| **KurrentDB** | Event Store | 2113 |
| **ElasticSearch** | Elasticsearch| 6379|

---

## 🐋 Docker - Imagens Otimizadas

### Multi-Stage Build

Implementação de builds otimizados para reduzir tamanho e melhorar segurança:

**Build Stage**:
- Base image: `mcr.microsoft.com/dotnet/sdk:8.0-alpine`
- Compilação do código-fonte
- Restauração de dependências

**Runtime Stage**:
- Base image: `mcr.microsoft.com/dotnet/aspnet:8.0-alpine`
- Apenas binários necessários para execução
- Menor superfície de ataque


### Otimizações Implementadas

- **Imagem Alpine**: ~100MB (50% menor que Debian)
- **Layer Caching**: `.csproj` copiado primeiro para cache de dependências
- **Usuário non-root**: Execução com appuser (UID 1000)
- **Health checks integrados**: Endpoint `/health` configurado no container
- **Labels com metadados**: Versionamento e rastreabilidade da build

### Segurança

- **Superfície de ataque reduzida**: Alpine contém apenas pacotes essenciais
- **Sem pacotes desnecessários**: Apenas runtime necessário
- **Imagens assinadas**: Verificação de integridade
- **Scan de vulnerabilidades**: Integrado no CI/CD pipeline
- **Labels com metadados da build**: Rastreabilidade completa

---

#### Armazenamento e Cache
- **EBS Volumes**: Storage persistente
- **Redis Cluster**: Cache de sessões e dados frequentes
- **Backup automático**: Snapshots diários

### 📨 Sistema de Mensageria

#### Amazon SQS
| Fila | Origem | Destino | Propósito |
|------|--------|---------|-----------|
| **fcg-queue** | FCG Service | FCG Service | Sincronização de dados |
| **fcg-queue** | CRM Service | FCG Service | Sincronização de dados |
| **crm-queue** | Payment Service | CRM Service | Compras bem-sucedidas |
| **payment-queue** | FCG Service | Payment Service | Validações de compra |
| **lambda-queue** | CRM Service | Events Service | Eventos de criação de usuários  |
| **lambda-queue** | CRM Service | Lambda Function | Emails de boas-vindas |
| **error-queue** | Todos | Monitoramento | Dead letter messages para falhas |

---

## 📊 Stack de Observabilidade

### 🔍 Monitoramento e Métricas Fase 3

#### Amazon CloudWatch
- **Coleta de Métricas**: Métricas nativas do EKS (CPU, memória, rede)
- **Container Insights**: Métricas detalhadas de pods e nodes
- **Logs Centralizados**: Agregação de logs de todos os microserviços
- **Dashboards Customizados**: Visualizações de negócio e infraestrutura
- **Alertas Inteligentes**: Notificações via SNS/Slack para anomalias
- **Log Insights**: Queries SQL-like para análise de logs

#### Distributed Tracing
- **Jaeger**: Visualização de traces entre serviços
- **X-Ray Integration**: Traces distribuídos nativos da AWS
- **OpenTelemetry**: Instrumentação automática de aplicações
- **Custom Spans**: Operações críticas de negócio rastreadas

### 🔍 Monitoramento Fase 2 (Legado - FCG)

#### Prometheus + Grafana
- **Coleta de Métricas**: OpenTelemetry Collector
- **Dashboards**: Performance, saúde dos serviços, negócio
- **Alertas**: Slack/Email para anomalias

#### Logs Centralizados
- **Grafana Loki**: Armazenamento de logs (descontinuado na fase 3)
- **Serilog**: Logging estruturado em JSON
- **Correlation ID**: Rastreamento entre requests

### 🚨 Health Checks e Probes

#### Kubernetes Probes Configuration

**Liveness Probe**:
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 30
  failureThreshold: 3
```

**Readiness Probe**:
```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
  failureThreshold: 3
```

#### Verificações de Saúde
- `/health`: Status geral da aplicação (liveness)
- `/health/ready`: Readiness probe para Kubernetes
- **Dependencies Check**: MySQL, Redis, APIs externas
- **Custom Checks**: Regras de negócio específicas
- **Startup Probe**: Para serviços com inicialização lenta

---

## 🔄 Padrões e Práticas

### Arquiteturais
- **Clean Architecture**: Separação de responsabilidades
- **Domain-Driven Design**: Modelagem rica de domínio
- **CQRS**: Separação de comandos e consultas
- **Event Sourcing**: Auditoria completa via eventos
- **Outbox Pattern**: Consistência eventual garantida

### Comunicação
- **API-First**: Contratos bem definidos
- **Async Messaging**: Desacoplamento via eventos

### Segurança
- **Zero Trust**: Verificação em todas as camadas
- **JWT Tokens**: Autenticação stateless
- **RBAC Kubernetes**: Controle de acesso a recursos do cluster
- **Pod Security Policies**: Restrições de segurança em pods
- **Secrets Management**: Variáveis sensíveis protegidas
- **Image Scanning**: Verificação de vulnerabilidades em containers

### DevOps e GitOps
- **Infrastructure as Code**: Terraform para provisionamento
- **GitOps**: Flux ou ArgoCD para deploy declarativo
- **Immutable Infrastructure**: Containers imutáveis
- **Feature Flags**: Controle de features em runtime
---

## 🚀 CI/CD e Deploy

### Pipeline de Deploy
```mermaid
graph LR
    A[Source Code] --> B[GitHub Actions]
    B --> C[Build & Test]
    C --> D[Docker Build]
    D --> E[Docker Hub]
    E --> F[ECS Deploy]
    F --> G[Health Check]
    G --> H[Production]
```

### Estratégias de Deploy
- **Blue-Green**: Zero downtime deployments
- **Rolling Updates**: Atualizações graduais
- **Rollback**: Reversão automática em falhas

### Versionamento
- **Semantic Versioning**: Major.Minor.Patch
- **Conventional Commits**: Geração automática de changelog

---

## 🔗 Integrações Externas

### Stripe (Pagamentos)
- **Checkout Sessions**: URLs de pagamento seguras
- **Webhooks**: Eventos de confirmação
- **Idempotência**: Prevenção de cobranças duplicadas

### Brevo (E-mail Marketing)
- **Transactional Emails**: Boas-vindas, confirmações
- **Templates**: Design responsivo
- **Analytics**: Métricas de engajamento

### Serviços Internos
- **FCG ↔ CRM**: Validação de usuários
- **Payment ↔ FCG**: Validação de jogos
- **CRM ↔ Lambda**: Envio de emails
- **All Services ↔ Proxy**: Roteamento unificado

---

## 📈 Métricas de Negócio

### KPIs Monitorados
- **Conversão de Pagamentos**: Taxa de sucesso
- **Tempo de Resposta**: APIs < 500ms
- **Disponibilidade**: SLA de 99.9%
- **Usuários Ativos**: DAU/MAU
- **Revenue**: Vendas por período

## 🔗 Referências

- [Documentação do ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)  
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)  
- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)  
- [Grafana Loki](https://grafana.com/oss/loki/)  
- [AWS Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Grafana ](https://grafana.com/docs/grafana/latest/developers/)
- [Prometheus](https://prometheus.io/docs/introduction/overview/)
- [Jaeger](https://jaeger-docs.readthedocs.io/en/latest/)

### External Integrations Status
- [Stripe Dashboard](https://dashboard.stripe.com) - Payment processing
- [Brevo Console](https://app.brevo.com) - Email service  
- [Docker Hub - kuranaga](https://hub.docker.com/u/kuranaga) - Container registry

---