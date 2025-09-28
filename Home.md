# 🕹️ FIAP Cloud Games – Wiki Home

Bem-vindo à wiki oficial do projeto **FIAP Cloud Games (FCG)**, desenvolvido como parte do **Tech Challenge da FIAP**. Esta plataforma evoluiu de um monolito para uma arquitetura de microserviços completa, demonstrando práticas modernas de desenvolvimento de software e infraestrutura em nuvem.

---

## 📘 Sobre o Projeto

O FCG é uma plataforma fictícia que simula uma **loja de jogos digitais integrada com serviços multiplayer em nuvem**. O objetivo desta fase é o desenvolvimento de uma **API RESTful em .NET 8**, com foco nos seguintes requisitos:

### 🎯 Funcionalidades Principais
- **Catálogo de Jogos**: Sistema completo de gestão de jogos digitais
- **Gerenciamento de Usuários**: Cadastro, autenticação e perfis diferenciados
- **Sistema de Pagamentos**: Integração com Stripe para processamento seguro
- **Biblioteca Pessoal**: Gestão da coleção de jogos de cada usuário
- **Gateway Unificado**: Roteamento inteligente e controle de acesso

### 📈 Evolução do Projeto
- **Fase 1**: Monolito em .NET 8 com PostgreSQL
- **Fase 2**: Migração para microserviços
- **Fase 3**: Implementação de pagamentos e mensageria
- **Atual**: Arquitetura distribuída com observabilidade completa

---

## 🏗️ Arquitetura de Microserviços

### 🔧 Serviços Principais

| Serviço | Repositório | Responsabilidade |
|---------|-------------|------------------|
| **FCG Game API** | [FCG](https://github.com/leandrokuranaga/FCG) | Catálogo de jogos e gerenciamento principal |
| **Payment Service** | [Fiap-Payment](https://github.com/leandrokuranaga/Fiap-Payment) | Processamento de pagamentos via Stripe |
| **CRM Service** | [Fiap-CRM](https://github.com/leandrokuranaga/Fiap-CRM) | Gestão de usuários e biblioteca pessoal |
| **API Gateway** | [Fiap-Proxy](https://github.com/leandrokuranaga/Fiap-Proxy) | Roteamento, autenticação e rate limiting |
| **Events Service** | [Fiap-Events](https://github.com/leandrokuranaga/Fiap-Events) | Processamento de eventos e notificações por email |

### 🌐 Comunicação entre Serviços
- **Mensageria Assíncrona**: Amazon SQS para eventos de domínio
- **Integração HTTP**: Comunicação síncrona via API Gateway
- **Pattern Outbox**: Garantia de consistência eventual
- **Event Sourcing**: KurrentDB para auditoria de eventos

---

## 👥 Integrantes do Grupo

| Nome | E-mail | GitHub |
|------|--------|--------|
| Leandro da Silva Kuranaga | [le.s.kuranaga@hotmail.com](mailto:le.s.kuranaga@hotmail.com) | [@leandrokuranaga](https://github.com/leandrokuranaga) |
| Bruno dos Santos Moura | [brunobsm88@gmail.com](mailto:brunobsm88@gmail.com) | [@brunobsm88](https://github.com/brunobsm88) |

---
---

## 🛠️ Stack Tecnológica

### Backend
- **.NET 8**: Framework principal para todos os microserviços
- **ASP.NET Core**: Web APIs RESTful
- **Entity Framework Core**: ORM para persistência
- **FluentValidation**: Validação de dados

### Banco de Dados
- **MySQL**: Banco principal (CRM e Payment)
- **PostgreSQL**: Banco de jogos (FCG)
- **Redis**: Cache distribuído
- **KurrentDB**: Event Store para padrão Outbox
- **Elasticsearch**: Pesquisa e analise distribuido

### Infraestrutura AWS
- **ECS Fargate**: Orquestração de containers
- **Application Load Balancer**: Distribuição de carga
- **EC2**: Instâncias para bancos e ferramentas
- **VPC**: Rede privada com security groups
- **SQS**: Filas de mensagens

### Pagamentos e Integrações
- **Stripe**: Processamento de pagamentos
- **Amazon SQS**: Mensageria assíncrona
- **Webhooks**: Eventos em tempo real
- **Brevo**: Envio de email

### Serverless
- **AWS Lambda**: Events Service para processamento de notificações
- **Amazon SQS**: Triggers automáticos para Lambda functions

### DevOps e CI/CD
- **Docker**: Containerização
- **GitHub Actions**: Pipelines CI/CD
- **Docker Hub**: Registry de imagens
- **Github**: Versionamento de código

---

## 📊 Observabilidade e Monitoramento

### Stack de Observabilidade
- **OpenTelemetry**: Coleta de métricas e traces
- **Jaeger**: Distributed tracing
- **Prometheus**: Métricas e alertas
- **Grafana**: Dashboards e visualizações
- **Grafana Loki**: Logs centralizados
- **Serilog**: Logging estruturado

### Métricas Monitoradas
- Performance de APIs (latência, throughput)
- Saúde dos containers ECS
- Utilização de recursos (CPU, memória)
- Transações de pagamento
- Eventos de mensageria

---

## 🔐 Segurança e Conformidade

### Práticas Implementadas
- **JWT Authentication**: Autenticação stateless
- **Role-based Authorization**: Controle de acesso granular
- **HTTPS/TLS**: Comunicação criptografada
- **Security Groups**: Firewall de rede na AWS
- **Secrets Management**: Variáveis sensíveis protegidas
- **Rate Limiting**: Proteção contra abuso de APIs

---

## 🚀 Status de Deploy

### Ambientes
| Ambiente | Status | URL |
|----------|--------|-----|
| Produção AWS | ✅ Ativo | [FCG Cloud Games](https://fcg.aws-url.com) |
| Docker Hub | ✅ Ativo | [Images Registry](https://hub.docker.com/u/kuranaga) |

### Pipelines CI/CD
Todos os microserviços possuem pipelines automatizados:
- ✅ Testes automatizados
- ✅ Build e push para Docker Hub
- ✅ Deploy automático no ECS
- ✅ Health checks pós-deploy

---

## 📚 Documentação Técnica

### APIs
- [📖 FCG Games API](https://github.com/leandrokuranaga/FCG/wiki/API-Documentation) TODO ***
- [💳 Payment Service API](https://github.com/leandrokuranaga/Fiap-Payment)
- [👥 CRM Service API](https://github.com/leandrokuranaga/Fiap-CRM)
- [🌐 API Gateway](https://github.com/leandrokuranaga/Fiap-Proxy)

### Arquitetura
- [🏗️ Visão Arquitetural](Arquitetura)
- [🔄 Fluxo de Pagamentos](Fluxo-Pagamentos)
- [📨 Sistema de Mensageria](Sistema-Mensageria)  TODO ***
- [☁️ Infraestrutura AWS](Infraestrutura-AWS)   TODO ***

### Desenvolvimento
- [🛠️ Guia de Contribuição](Guia-de-Contribuição)
- [🧪 Estratégia de Testes](Estratégia-Testes)
- [🚀 Deploy e CI/CD](Deploy-CICD)

---

## 🗂️ Diagramas e Modelagem

### Diagramas Arquiteturais
- [🔗 Arquitetura AWS Completa](https://miro.com/app/board/uXjVIE-KxU8=/)
- [🔗 Fluxo de Dados - Excalidraw](https://excalidraw.com/#json=Qb-yGHTcWUloHxXqqvqQ-,mmN81zZimq-2rYZnMx-4wg)
- [🔗 Diagrama de Comunicação](https://app.diagrams.net/fcg-communication)

### Modelagem de Domínio
- Domain-Driven Design (DDD)
- Event Sourcing patterns
- Aggregate boundaries
- Integration patterns

---

## 🎯 Próximos Passos

### Roadmap Técnico
- [ ] Implementação de Cache distribuído Redis
- [ ] Melhorias no sistema de notificações
- [ ] Expansão do sistema de métricas
- [ ] Implementação de Circuit Breaker
- [ ] Service Mesh com Istio

### Funcionalidades
- [ ] Sistema de reviews de jogos
- [ ] Wishlist personalizada
- [ ] Sistema de recomendações
- [ ] Marketplace para desenvolvedores

---

## 📞 Suporte e Contato

Para dúvidas técnicas ou contribuições:
- **Issues**: Utilize os repositórios específicos
- **Discussões**: GitHub Discussions nos repos principais
- **Contato direto**: E-mails dos integrantes listados acima, Discord e WhatsApp.

---

> 💡 **Dica**: Esta wiki é atualizada constantemente. Para informações mais recentes sobre cada microserviço, consulte os READMEs específicos nos repositórios listados.