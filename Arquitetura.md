# ☁️ Infraestrutura na AWS – FIAP Cloud Games

O projeto **FIAP Cloud Games** está hospedado na **Amazon Web Services (AWS)** com uma arquitetura moderna, automatizada e altamente escalável. Esta estrutura foi pensada para garantir **alta disponibilidade, resiliência, segurança e facilidade de manutenção**.

<img alt="image" src="https://github.com/user-attachments/assets/20fdca8f-3936-4570-a39e-4cfbe5c4b51c" />
---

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





