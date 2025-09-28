# ☁️ Infraestrutura AWS - FIAP Cloud Games

Documentação completa da infraestrutura na Amazon Web Services que hospeda o ecossistema de microserviços do FIAP Cloud Games.

---

## 🌎 Visão Geral

### Região e Disponibilidade
- **Região Principal**: `sa-east-1` (América do Sul – São Paulo)
- **Zonas de Disponibilidade**: 3 AZs para alta disponibilidade
- **Justificativa**: Menor latência para usuários brasileiros e conformidade com LGPD
- **Account ID**: `433980487130`

### Arquitetura de Referência
<img alt="FCG-AWS" src="https://github.com/user-attachments/assets/54e4fa27-9ff4-4b28-961d-a9e9a689481d" />

---

## 🏗️ Componentes da Infraestrutura

### 🌐 Rede e Conectividade

#### VPC (Virtual Private Cloud)
- **VPC ID**: `vpc-00e1a95f5e48ccd93`
- **CIDR Block**: Configuração padrão com sub-redes públicas e privadas
- **Internet Gateway**: Conectividade para Load Balancers
- **NAT Gateway**: Acesso controlado à internet para recursos privados

#### Security Groups

**SG-FIAP-AWS** (`sg-092bebaf11107e86a`)
- **Regras de Entrada** (18 regras configuradas):

| Serviço | Porta | Protocolo | Origem | Descrição |
|---------|-------|-----------|---------|-----------|
| **Load Balancers** | 80 | HTTP | 0.0.0.0/0 | Tráfego HTTP público |
| **Load Balancers** | 443 | HTTPS | 0.0.0.0/0 | Tráfego HTTPS público |
| **Aplicações** | 8080 | TCP | sg-ecs-private | ECS Services |
| **Aplicações** | 8081 | TCP | sg-ecs-private | Serviços auxiliares |
| **MySQL** | 3306 | TCP | sg-database-private | Banco de dados CRM/Payment |
| **PostgreSQL** | 5432 | TCP | sg-database-private | Banco de dados FCG |
| **Redis** | 6379 | TCP | sg-database-private | Cache distribuído |
| **MongoDB** | 27017 | TCP | sg-database-private | Banco NoSQL |
| **Elasticsearch** | 9200 | TCP | sg-database-private | Search engine |
| **KurrentDB** | 2113 | TCP | sg-database-private | Event Store |
| **Grafana** | 3000 | TCP | sg-bastion | Dashboards |
| **Prometheus** | 9090 | TCP | sg-bastion | Métricas |
| **Loki** | 3100 | TCP | sg-bastion | Logs centralizados |
| **Kibana** | 5601 | TCP | sg-bastion | Interface Elasticsearch |
| **Jaeger** | 14268, 16686 | TCP | sg-bastion | Distributed tracing |
| **SSH** | 22 | TCP | 0.0.0.0/0 | Acesso administrativo |

---

### ⚖️ Load Balancing

#### Application Load Balancers (4 instâncias)

| Load Balancer | DNS Name | Serviço Associado | Estado |
|---------------|----------|-------------------|---------|
| **LB-FIAP (FCG)** | `LB-FIAP-714840019.sa-east-1.elb.amazonaws.com` | FCG Game API | Ativo |
| **LB-PAYMENT** | `LB-PAYMENT-1287870423.sa-east-1.elb.amazonaws.com` | Payment Service | Ativo |
| **LB-CRM** | `LB-CRM-2133589855.sa-east-1.elb.amazonaws.com` | CRM Service | Ativo |
| **LB-PROXY** | `LB-PROXY-396479759.sa-east-1.elb.amazonaws.com` | API Gateway | Ativo |

**Configurações Comuns:**
- **Tipo**: Application Load Balancer (Layer 7)
- **Esquema**: Internet-facing
- **IP Type**: IPv4
- **Security Group**: `sg-092bebaf11107e86a`
- **Zonas**: 2 AZs para alta disponibilidade


#### Target Groups

| Target Group | Porta | Protocolo | Load Balancer | Health Check |
|-------------|-------|-----------|---------------|--------------|
| **TG-FIAP-POC8080** | 8080 | HTTP | LB-FIAP | `/health` |
| **TG-FIAP-PAYMENT** | 8080 | HTTP | LB-PAYMENT | `/health` |
| **TG-FIAP-CRM** | 8080 | HTTP | LB-CRM | `/health` |
| **TG-FIAP-PROXY** | 80 | HTTP | LB-PROXY | `/health` |

---

### 🐳 Orquestração de Containers

#### ECS Cluster: `FIAP-AWS-ECS-30`
- **Tipo**: Fargate
- **Serviços Ativos**: 4
- **Tarefas em Execução**: 4
- **Status**: Ativo
- **Capacidade**: Auto Scaling configurado

#### Services e Task Definitions

##### 1. FCG Game API Service
**Service**: `SVC-FIAP-AWS-ESC-FCG`
**Task Definition**: `TKS-FIAP-FCG-AWS-ESC:4`
```yaml
Family: TKS-FIAP-FCG-AWS-ESC
Image: vinichantres/fiap:latest
CPU: 256 (0.25 vCPU)
Memory: 512 MB
Port: 8080
Status: 1/1 tarefas em execução
Network Mode: awsvpc
Task Role: MyAppParameterStoreAccess
Execution Role: ecsTaskExecutionRole
```

##### 2. Payment Service
**Service**: `SVC-FIAP-PAYMENT-AWS-ESC`
**Task Definition**: `TKS-FIAP-PAYMENT-AWS-ESC:30`
```yaml
Family: TKS-FIAP-PAYMENT-AWS-ESC
Image: kuranaga/fiap-payment:latest
CPU: 256 (0.25 vCPU)
Memory: 512 MB
Port: 8080
Status: 1/1 tarefas em execução
Network Mode: awsvpc
Task Role: MyAppParameterStoreAccess
Execution Role: ecsTaskExecutionRole
```

##### 3. CRM Service
**Service**: `SVC-FIAP-CRM-AWS-ESC`
**Task Definition**: `TKS-FIAP-CRM-AWS-ESC:21`
```yaml
Family: TKS-FIAP-CRM-AWS-ESC
Image: kuranaga/fiap-crm:latest
CPU: 256 (0.25 vCPU)
Memory: 512 MB
Port: 8080
Status: 1/1 tarefas em execução
Network Mode: awsvpc
Task Role: MyAppParameterStoreAccess
Execution Role: ecsTaskExecutionRole
```

##### 4. API Gateway (Proxy)
**Service**: `SVC-FIAP-PROXY-AWS-ESC`
**Task Definition**: `TKS-FIAP-PROXY-AWS-ESC`
```yaml
Family: TKS-FIAP-PROXY-AWS-ESC
Image: kuranaga/fiap-proxy:latest
CPU: 256 (0.25 vCPU)
Memory: 512 MB
Port: 8080
Status: 1/1 tarefas em execução
Network Mode: awsvpc
Task Role: MyAppParameterStoreAccess
Execution Role: ecsTaskExecutionRole
```

#### Logging Configuration
Todos os serviços utilizam AWS CloudWatch Logs:
```yaml
Log Driver: awslogs
Log Group: /ecs/[TASK_DEFINITION_NAME]
Region: sa-east-1
Stream Prefix: ecs
Auto Create Group: true
```

---

### 🔐 AWS Systems Manager - Parameter Store

#### Estrutura de Parâmetros

O Parameter Store centraliza todas as configurações sensíveis e não-sensíveis do projeto usando a estrutura hierárquica `/myapp/prod/`:

##### **Conexões de Banco de Dados**
```
/myapp/prod/ConnectionString/CRMConnection          (SecureString)
/myapp/prod/ConnectionStrings/CRMConnection         (SecureString)
/myapp/prod/ConnectionStrings/FCGConnection         (SecureString)
/myapp/prod/ConnectionStrings/PaymentConnection     (SecureString)
/myapp/prod/ConnectionStrings/Redis                 (SecureString)
/myapp/prod/ConnectionStrings/Elasticsearch         (SecureString)
/myapp/prod/ConnectionStrings/Mongo                 (SecureString)
```

##### **Event Store e Mensageria**
```
/myapp/prod/ConnectionStrings/EventStore            (SecureString)
/myapp/prod/ConnectionStrings/EventStoreConnection  (String)
/myapp/prod/ServiceBus/AccessKey                    (SecureString)
/myapp/prod/ServiceBus/SecretKey                    (SecureString)
/myapp/prod/ServiceBus/CRMQueueName                 (SecureString)
/myapp/prod/ServiceBus/LambdaQueueName             (SecureString)
```

##### **Segurança e Autenticação**
```
/myapp/prod/JwtSettings                             (SecureString)
/myapp/prod/JwtSettings/SecretKey                   (SecureString)
```

##### **Integrações Externas**
```
/myapp/prod/Stripe/ApiKey                          (SecureString)
/myapp/prod/Stripe/WebhookSecret                   (SecureString)
/myapp/prod/BrevoAPIKey                            (SecureString)
/myapp/prod/ExternalServices/CRMUrl                (SecureString)
/myapp/prod/ExternalServices/FCGUrl                (SecureString)
```

#### Configuração de Acesso

**Task Role**: `MyAppParameterStoreAccess`
- **ARN**: `arn:aws:iam::433980487130:role/MyAppParameterStoreAccess`
- **Permissões**: 
  - `ssm:GetParameter`
  - `ssm:GetParameters`
  - `ssm:GetParametersByPath`
  - `kms:Decrypt` (para SecureString)

**Execution Role**: `ecsTaskExecutionRole`
- **ARN**: `arn:aws:iam::433980487130:role/ecsTaskExecutionRole`
- **Permissões**:
  - CloudWatch Logs
  - ECR (Docker images)
  - ECS Task management

#### Uso nos Serviços .NET

```csharp
// Configuração no Program.cs/.NET 8
builder.Configuration.AddSystemsManager("/myapp/prod", 
    reloadAfter: TimeSpan.FromMinutes(5));

// Exemplo de uso
var connectionString = builder.Configuration["ConnectionStrings:CRMConnection"];
var stripeKey = builder.Configuration["Stripe:ApiKey"];
```

---

### 📨 Sistema de Mensageria

#### Amazon SQS Queues

Com base na configuração do Parameter Store, o sistema utiliza as seguintes filas:

| Queue Name | Origem | Destino | Finalidade |
|------------|--------|---------|------------|
| **crm-queue** | Payment Service | CRM Service | Eventos de compra bem-sucedida |
| **lambda-queue** | CRM Service | Events Service | Criação de usuários para email |
| **payment-queue** | CRM/FCG | Payment Service | Validações de pagamento |
| **error-queue** | Todos | Monitoramento | Dead letter messages |

#### Message Flow Patterns

##### Purchase Completion Flow
```mermaid
sequenceDiagram
    participant U as User
    participant P as Payment Service  
    participant SQS as SQS (crm-queue)
    participant C as CRM Service
    
    U->>P: Complete Purchase
    P->>SQS: Send PurchaseCompleted Event
    SQS->>C: Process Event
    C->>C: Add Game to User Library
```

##### User Registration Flow
```mermaid
sequenceDiagram
    participant A as API
    participant C as CRM Service
    participant SQS1 as SQS (crm-queue)
    participant SQS2 as SQS (lambda-queue)
    participant E as Events Service
    
    A->>C: Create User
    C->>SQS1: Send UserCreated (persistence)
    C->>SQS2: Send UserCreated (email)
    SQS2->>E: Trigger Welcome Email
```

---

### 📊 Observabilidade Stack

#### Componentes de Monitoramento (EC2)

Baseado nas regras do Security Group, a stack de observabilidade inclui:

| Serviço | Porta | Finalidade |
|---------|-------|------------|
| **Grafana** | 3000 | Dashboards e visualizações |
| **Prometheus** | 9090 | Coleta de métricas |
| **Grafana Loki** | 3100 | Agregação de logs |
| **Jaeger** | 16686, 14268 | Distributed tracing |
| **Elasticsearch** | 9200 | Search e analytics |
| **Kibana** | 5601 | Interface para Elasticsearch |

#### CloudWatch Integration

**Log Groups Configurados:**
```
/ecs/TKS-FIAP-FCG-AWS-ESC        (FCG Service)
/ecs/TKS-FIAP-CRM-AWS-ESC        (CRM Service)  
/ecs/TKS-FIAP-PAYMENT-AWS-ESC    (Payment Service)
/ecs/TKS-FIAP-PROXY-AWS-ESC      (Proxy Service)
```

**Métricas Coletadas:**
- CPU e Memory utilization por service
- Request count e latency
- Error rates (4xx/5xx)
- Target Group health checks
- Load balancer metrics

---

### 🗄️ Camada de Dados

#### Bancos de Dados (EC2 Self-managed)

Com base na configuração do Parameter Store:

##### PostgreSQL (FCG Service)
- **Porta**: 5432
- **Database**: `fcg_games`
- **Conexão**: `/myapp/prod/ConnectionStrings/FCGConnection`
- **Finalidade**: Catálogo de jogos

##### MySQL (CRM & Payment Services)
- **Porta**: 3306
- **Databases**: 
  - `fiap_crm` (usuários e biblioteca)
  - `fiap_payment` (transações)
- **Conexões**:
  - `/myapp/prod/ConnectionStrings/CRMConnection`
  - `/myapp/prod/ConnectionStrings/PaymentConnection`

##### Redis Cache
- **Porta**: 6379
- **Conexão**: `/myapp/prod/ConnectionStrings/Redis`
- **Finalidade**: Cache distribuído e sessões

##### MongoDB
- **Porta**: 27017
- **Conexão**: `/myapp/prod/ConnectionStrings/Mongo`
- **Finalidade**: Dados não-relacionais

##### Event Store (KurrentDB)
- **Porta**: 2113
- **Conexão**: `/myapp/prod/ConnectionStrings/EventStore`
- **Finalidade**: Event sourcing e pattern outbox

---

### 🚀 CI/CD Pipeline

#### GitHub Actions Integration

Cada microserviço possui pipeline automatizado que:

1. **Build & Test**: Valida código e executa testes
2. **Docker Build**: Cria imagem com tag semântico
3. **Docker Push**: Publica no Docker Hub
4. **ECS Deploy**: Atualiza Task Definition e força new deployment
5. **Health Check**: Valida deploy através dos Target Groups

#### Container Registry

**Docker Hub Repositories:**
- `vinichantres/fiap:latest` (FCG Service)
- `kuranaga/fiap-crm:latest` (CRM Service)
- `kuranaga/fiap-payment:latest` (Payment Service)
- `kuranaga/fiap-proxy:latest` (Proxy Service)

---

### 🛡️ Segurança

#### IAM Roles e Policies

**MyAppParameterStoreAccess Role:**
- Acesso completo ao Parameter Store (`/myapp/prod/*`)
- Permissões KMS para decriptação
- Utilizado por todas as Task Definitions

**ecsTaskExecutionRole:**
- Padrão AWS para execução de tasks ECS
- CloudWatch Logs, ECR, ECS permissions

#### Network Security

- **Security Group único**: Centraliza regras de firewall
- **VPC Isolation**: Recursos em rede privada
- **Load Balancer Protection**: Único ponto de entrada público
- **Parameter Store Encryption**: SecureString com KMS

---

### 💰 Estimativa de Custos

#### Recursos AWS Utilizados

| Recurso | Quantidade | Custo Estimado Mensal |
|---------|------------|----------------------|
| **ECS Fargate** | 4 services × 0.25 vCPU | $30.00 |
| **Application Load Balancers** | 4 instâncias | $72.00 |
| **EC2 Instances** | Databases & monitoring | $60.00 |
| **CloudWatch Logs** | Log retention e queries | $15.00 |
| **Parameter Store** | Calls e storage | $2.00 |
| **Data Transfer** | Internet e inter-AZ | $20.00 |
| **Total Estimado** | | **~$199.00/mês** |

---

### 🚨 High Availability & Disaster Recovery

#### Configuração Atual
- **Multi-AZ**: Load Balancers distribuídos em 2 AZs
- **Auto Scaling**: ECS services com scaling automático
- **Health Checks**: Target Groups monitoram saúde das tasks
- **Configuration Backup**: Parameter Store com versioning

#### Recovery Procedures
- **RTO**: 15 minutos (restart automático)
- **RPO**: 5 minutos (logs e parameter store)
- **Monitoring**: CloudWatch Alarms para falhas
- **Notification**: SNS topics para alertas

---

### 🔗 Endpoints Públicos

#### Load Balancer DNS Names
```bash
# FCG Game API
https://LB-FIAP-714840019.sa-east-1.elb.amazonaws.com

# Payment Service  
https://LB-PAYMENT-1287870423.sa-east-1.elb.amazonaws.com

# CRM Service
https://LB-CRM-2133589855.sa-east-1.elb.amazonaws.com

# API Gateway (Proxy)
https://LB-PROXY-396479759.sa-east-1.elb.amazonaws.com
```

#### Health Check Endpoints
```bash
# Verificação de saúde de todos os serviços
curl https://[LOAD_BALANCER_DNS]/health
```

---

### 📚 Links de Acesso

#### AWS Console Quick Links
- [ECS Cluster](https://console.aws.amazon.com/ecs/v2/clusters/FIAP-AWS-ECS-30)
- [Load Balancers](https://console.aws.amazon.com/ec2/v2/home?region=sa-east-1#LoadBalancers)
- [Parameter Store](https://console.aws.amazon.com/systems-manager/parameters?region=sa-east-1)
- [CloudWatch Logs](https://console.aws.amazon.com/cloudwatch/home?region=sa-east-1#logsV2:log-groups)

#### Monitoring Dashboards  
- Grafana: `http://[EC2_IP]:3000`
- Prometheus: `http://[EC2_IP]:9090`
- Jaeger: `http://[EC2_IP]:16686`
- Kibana: `http://[EC2_IP]:5601`