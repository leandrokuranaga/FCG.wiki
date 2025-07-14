## Arquitetura

Acesse abaixo para saber mais sobre a Arquitetura

[Arquitetura](Arquitetura)

## Performance e Resiliência

Acesse abaixo para saber mais sobre performance e resiliência da aplicação

[Performance e Resiliência](🚀-Performance-e-Resiliência)

## 🔄 CI/CD - Integração e Entrega Contínua

Aprimoramos e expandimos nossa pipeline de CI/CD para automatizar e otimizar os processos de build, teste e deploy.

### Build & Tests

Mantivemos e expandimos os três pipelines de CI existentes da fase anterior, que são responsáveis por construir o projeto, executar testes e gerar os artefatos de release.

## Build & Tests
| CI | Status |
| --- | --- | 
| Validação PR| [![Pré-validação de Release/Hotfix](https://github.com/leandrokuranaga/fiap-back/actions/workflows/validate-release-pr.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-back/actions/workflows/validate-release-pr.yml)
| Validação PR Main e Dev | [![Validate PRs for Main and Dev](https://github.com/leandrokuranaga/fiap-back/actions/workflows/validate-pr.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-back/actions/workflows/validate-pr.yml)
| Release | [![Release on Main (.NET 8)](https://github.com/leandrokuranaga/fiap-back/actions/workflows/release.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-back/actions/workflows/release.yml)


## Deployment
| CD | Status |
| --- | --- | 
| Dockerhub | [![Publicar Imagem Docker no Docker Hub](https://github.com/leandrokuranaga/fiap-back/actions/workflows/deploy-dockerhub.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-back/actions/workflows/deploy-dockerhub.yml) | 
| AWS | [![Deploy to AWS ECS](https://github.com/leandrokuranaga/fiap-back/actions/workflows/deploy-aws.yml/badge.svg)](https://github.com/leandrokuranaga/fiap-back/actions/workflows/deploy-aws.yml) | 

## 🐳 Dockerização

O aplicativo foi completamente **conteinerizado utilizando Docker**, garantindo portabilidade e padronização do ambiente.

  * **Dockerfile**: O arquivo para a construção da imagem Docker está disponível no [Repositório Fiap.Api - Dockerfile](https://github.com/leandrokuranaga/fiap-back/blob/main/src/Fiap.Api/Dockerfile).
  * **Repositório de Imagens**: As imagens Docker são publicadas e gerenciadas em um repositório centralizado no [Docker Hub](https://hub.docker.com/r/vinichantres/fiap).

## ☁️ Deploy e Orquestração na Nuvem

A implantação e o gerenciamento dos contêineres na nuvem são realizados de forma eficiente através do **Amazon ECS (Elastic Container Service)**.

  * **Orquestração em Nuvem**: Utilizamos o **AWS ECS** para orquestrar e escalar nossos serviços conteinerizados.
  * **Configuração do Cluster**: A configuração do cluster ECS e dos serviços é definida através de um arquivo `docker-compose.yml`, que pode ser encontrado no [Repositório Fiap.Api - docker-compose.yml](https://github.com/leandrokuranaga/fiap-back/blob/main/docker-compose.yml).
  * **Serviços Implantados**: Os seguintes serviços estão hospedados em uma instância EC2 dentro do nosso cluster ECS:
      * **Grafana**
      * **Loki**
      * **Prometheus**
      * **Jaeger**
      * **Redis**
      * **PostgreSQL**

## Observabilidade

Acesse abaixo para saber mais sobre a observabilidade da aplicação  


[Observabilidade](Observabilidade)