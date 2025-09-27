# 🏗️ Arquitetura - FIAP Cloud Games

Esta página documenta a arquitetura completa do projeto FIAP Cloud Games, que evoluiu de um monolito para uma arquitetura de microserviços moderna na AWS.

<img alt="image" src="https://github.com/user-attachments/assets/20fdca8f-3936-4570-a39e-4cfbe5c4b51c" />

---

## 📋 Visão Geral da Arquitetura

O FCG implementa uma **arquitetura de microserviços** com os seguintes princípios:

- **Separação de Responsabilidades**: Cada serviço tem um domínio bem definido
- **Comunicação Assíncrona**: Eventos via SQS para desacoplamento
- **Consistência Eventual**: Pattern Outbox para garantir integridade
- **API Gateway**: Ponto único de entrada com proxy reverso
- **Observabilidade Completa**: Logs, métricas e tracing distribuído

---

## 🧩 Microserviços do Ecossistema

### 1. 🎮 FCG Game API
**Repositório**: [FCG](https://github.com/leandrokuranaga/FCG)

**Responsabilidades**:
- Catálogo de jogos digitais
- CRUD de games (Create, Read, Update, Delete)
- Autenticação e autorização
- Gerenciamento de categorias

**Tecnologias**:
- .NET 8 com ASP.NET Core
- PostgreSQL para persistência
- Redis para cache
- JWT para autenticação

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
- **Sub-redes Privadas**: Para containers ECS e databases
- **Security Groups**: Firewall por camadas

#### Application Load Balancer (ALB)
- Distribuição de tráfego HTTPS
- Health checks automáticos
- Target Groups para ECS Services
- Certificados SSL/TLS

### 🐳 Orquestração de Containers

#### ECS com Fargate
- **Cluster**: `FIAP-AWS-ECS`
- **Execução Serverless**: Sem gerenciamento de EC2
- **Task Definitions**: Versionadas via CI/CD
- **Auto Scaling**: Baseado em CPU/memória/Request TODO**
- **Service Discovery**: Registro automático de serviços

### 🗄️ Camada de Dados

#### Instâncias EC2 Privadas
| Serviço | Finalidade | Porta |
|---------|------------|-------|
| **PostgreSQL** | Banco principal (FCG) | 5432 |
| **MySQL** | Bancos CRM/Payment | 3306 |
| **Redis** | Cache distribuído | 6379 |
| **KurrentDB** | Event Store | 2113 |
| **ElastcSearch** | Elastcsearch| 2113 |

#### Armazenamento e Cache
- **EBS Volumes**: Storage persistente
- **Redis Cluster**: Cache de sessões e dados frequentes
- **Backup automático**: Snapshots diários

### 📨 Sistema de Mensageria

#### Amazon SQS
| Fila | Origem | Destino | Propósito |
|------|--------|---------|-----------|
| **crm-queue** | Payment Service | CRM Service | Compras bem-sucedidas |
| **lambda-queue** | CRM Service | Lambda Function | Emails de boas-vindas |
| **fcg-queue** | CRM Service | FCG Service | Sincronização de dados |
| **payment-queue** | FCG Service | Payment Service | Validações de compra |
| **error-queue** | Todos | Monitoramento | Dead letter messages |

---

## 📊 Stack de Observabilidade

### 🔍 Monitoramento e Métricas

#### Prometheus + Grafana
- **Coleta de Métricas**: OpenTelemetry Collector
- **Dashboards**: Performance, saúde dos serviços, negócio
- **Alertas**: Slack/Email para anomalias

#### Distributed Tracing
- **Jaeger**: Visualização de traces entre serviços
- **OpenTelemetry**: Instrumentação automática
- **Custom Spans**: Operações críticas de negócio

#### Logs Centralizados
- **Grafana Loki**: Armazenamento de logs
- **Serilog**: Logging estruturado em JSON
- **Correlation ID**: Rastreamento entre requests

### 🚨 Health Checks e Monitoramento

#### Verificações de Saúde
- `/health`: Status geral da aplicação
- `/health/ready`: Readiness probe para Kubernetes
- **Dependencies**: MySQL, Redis, APIs externas
- **Custom Checks**: Regras de negócio específicas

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
- **Circuit Breaker**: Resiliência a falhas
- **Retry Policies**: Estratégias de recuperação

### Segurança
- **Zero Trust**: Verificação em todas as camadas
- **JWT Tokens**: Autenticação stateless
- **RBAC**: Controle de acesso baseado em roles
- **Secrets Management**: Variáveis sensíveis protegidas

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
- **Canary Releases**: Deploy progressivo
- **Rollback**: Reversão automática em falhas

### Versionamento
- **Semantic Versioning**: Major.Minor.Patch
- **Conventional Commits**: Geração automática de changelog
- **Feature Flags**: Controle de funcionalidades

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

### Alertas Configurados
- **High Latency**: > 1s de resposta
- **Error Rate**: > 1% de erros 4xx/5xx
- **Resource Usage**: CPU > 80%, Memory > 85%
- **Failed Payments**: > 5% de falhas

---

## 🛡️ Disaster Recovery

### Backup e Recuperação
- **RDS Backups**: Snapshots automáticos
- **Cross-AZ**: Replicação entre zonas
- **Point-in-Time**: Recuperação granular
- **Data Retention**: 30 dias de histórico

### Planos de Contingência
- **Failover**: Switching automático
- **Service Degradation**: Modo limitado
- **Communication**: Canais de emergência
- **Recovery Time**: RTO < 4h, RPO < 1h

---

## 📚 Documentação Adicional

- [📊 Dashboards Grafana](Dashboards-Grafana)
- [🔒 Guia de Segurança](Seguranca)
- [📈 Métricas e SLIs](Metricas-SLIs)
- [🚨 Runbook de Incidentes](Runbook-Incidentes)
- [🔄 Fluxos de Deploy](Fluxos-Deploy)


/////////
## 🌎 Região de Implantação

- **Região:** `sa-east-1` (América do Sul – São Paulo)
- **Motivo da escolha:** menor latência para usuários brasileiros e suporte aos principais serviços utilizados no projeto.

---

## 🧱 Componentes da Arquitetura

### 🕸️ VPC (Virtual Private Cloud)

- Sub-redes **públicas** e **privadas** separadas.
- Isolamento de rede entre os serviços internos e externos.
- Tabelas de roteamento configuradas para controle do tráfego.

---

### 🔐 Security Groups (Grupos de Segurança)

- Conjunto de regras de firewall que controlam o tráfego de entrada e saída.
- **Exemplos de uso:**
  - Acesso HTTPS permitido apenas ao Load Balancer.
  - Comunicação restrita entre ECS → EC2/Redis/PostgreSQL.
  - Acesso SSH apenas via IPs autorizados.

---

### ⚖️ Load Balancer (ALB)

- **Tipo:** Application Load Balancer (Camada 7)
- Distribui o tráfego HTTP/HTTPS entre as tarefas do ECS.
- Health checks configurados para manter alta disponibilidade.

---

### 🎯 Target Group

- Conjunto de containers registrados no ECS que recebem tráfego do Load Balancer.
- Associado ao serviço ECS.
- Monitora saúde das tarefas (via ALB).

---

### 🐳 ECS com Fargate

- **Cluster:** `FIAP-AWS-ECS`
- **Execução:** Fargate (sem necessidade de gerenciar servidores)
- **Task Definitions:** Versionadas e atualizadas via GitHub Actions
- **Auto Scaling:** baseado em uso de CPU/memória
- **Deploy automático:** via GitHub Actions

---

### 🔄 CI/CD com GitHub Actions

- Pipelines configurados em `.github/workflows/`
- Automatiza:
  - Build e testes
  - Publicação da imagem Docker no Docker Hub
  - Deploy contínuo no ECS
- Utiliza versionamento semântico com **Conventional Commits**

---

### 🐙 Docker Hub

- Armazenamento das imagens da API:
  - `vinichantres/fiap:<tag>`
- Base utilizada nas definições de tarefa (TaskDefinition)

---

## 🗃️ Instâncias EC2 (Serviços de Apoio)

Instâncias EC2 privadas utilizadas para serviços internos:

| Serviço           | Finalidade                                    |
|-------------------|-----------------------------------------------|
| PostgreSQL        | Banco de dados relacional principal           |
| Redis             | Armazenamento em cache                        |
| Grafana           | Dashboards e visualização de métricas         |
| Prometheus        | Coleta de métricas                            |
| Jaeger            | Rastreamento distribuído                      |
| OpenTelemetry     | Agente de coleta de métricas e logs           |
| Grafana Loki      | Armazenamento e busca de logs                 |

---

## 📊 Observabilidade

| Ferramenta        | Função                                           |
|-------------------|--------------------------------------------------|
| **Prometheus**    | Coleta de métricas de containers e EC2           |
| **Grafana**       | Dashboards de CPU, memória, rede e tracing       |
| **Grafana Loki**  | Logs centralizados e estruturados                |
| **Jaeger**        | Tracing distribuído da API                       |
| **OpenTelemetry** | Coleta de métricas e envio centralizado          |

---

## ✅ Segurança

- Segurança em camadas (VPC + Application Level)
- **Security Groups** isolam o tráfego por função
- **HTTP via ALB**
- Acesso a banco e cache restrito à VPC privada
- Secrets protegidos em ambientes GitHub Actions

---

## 🧭 Benefícios

- ✅ **Alta disponibilidade** com Load Balancer + Auto Scaling
- 🚀 **Deploy contínuo** e versionado via GitHub Actions
- 🔐 **Segurança** com rede privada e controle de acesso
- 🔍 **Observabilidade completa** com logs, métricas e tracing
- 📦 **Arquitetura desacoplada** e escalável horizontalmente

---

## 🔗 Referências

- [Documentação do ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)  
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)  
- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)  
- [Grafana Loki](https://grafana.com/oss/loki/)  
- [AWS Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Grafana ](https://grafana.com/docs/grafana/latest/developers/)
- [Prometheus](https://prometheus.io/docs/introduction/overview/)
- [Jaeger](https://jaeger-docs.readthedocs.io/en/latest/)

---





