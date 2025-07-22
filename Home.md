# 🕹️ FIAP Cloud Games – Wiki Home

Bem-vindo à wiki oficial do projeto **FIAP Cloud Games (FCG)**, desenvolvido como parte do **Tech Challenge da FIAP – Fase 1 e 2**. Aqui você encontrará todas as informações essenciais sobre o escopo, integrantes, tecnologias utilizadas, visão do sistema e o andamento do projeto.

[Veja a documentação dos endpoints](https://bump.sh/fiap-fcg/doc/fiap-cloud-games/)

---

## 📘 Sobre o Projeto

O FCG é uma plataforma fictícia que simula uma **loja de jogos digitais integrada com serviços multiplayer em nuvem**. O objetivo desta fase é o desenvolvimento de uma **API RESTful em .NET 8**, com foco nos seguintes requisitos:

- Cadastro e autenticação de usuários
- Diferenciação entre usuários comuns e administradores
- Cadastro e listagem de jogos
- Criação e manutenção da biblioteca de jogos de cada usuário

Este projeto é a base para as próximas fases, que incluirão matchmaking e gerenciamento de servidores de jogo.

---

## 👥 Integrantes do Grupo

| Nome                     | E-mail                                |
|--------------------------|----------------------------------------|
| Vinicius Brito Chantres  | [viniciuschantres@gmail.com](mailto:viniciuschantres@gmail.com)            |
| Leandro da Silva Kuranaga | [le.s.kuranaga@hotmail.com](mailto:le.s.kuranaga@hotmail.com)           |
| Bruno dos Santos Moura   | [brunobsm88@gmail.com](mailto:brunobsm88@gmail.com)                 |
| Brayan Fernandes Julio   | [brayan.fernandesjulio@gmail.com](mailto:brayan.fernandesjulio@gmail.com)      |
| Rafael Nunes dos Santos  | [devrafaelnunes@gmail.com](mailto:devrafaelnunes@gmail.com)             |

---

## 🧠 Visão Técnica

- Linguagem principal: **C# (.NET 8)**
- Banco de dados: **PostgreSQL e Redis (Hybrid cache)**
- Autenticação: **JWT (Token-Based)**
- Padrões adotados:
  - **Clean Architecture**
  - **GitFlow com PRs**
  - **Conventional Commits**
- Deploy na AWS (ECS, Load Balancer, EC2)
- Observabilidade (Open telemetry, Jaeger, Loki, Prometheus, Grafana)
- Imagem no Dockerhub
- CI/CD Github Actions

---

## 🗂️ Documentação Visual

A modelagem e o fluxo do sistema foram desenhados de forma colaborativa usando o Excalidraw:

[🔗 Acessar diagrama no Excalidraw](https://excalidraw.com/#json=Qb-yGHTcWUloHxXqqvqQ-,mmN81zZimq-2rYZnMx-4wg)  
[💻 Acessar a arquitetura desenhada no miro](https://miro.com/app/board/uXjVIE-KxU8=/)

---

> Para detalhes sobre o processo de contribuição e Pull Requests, acesse o documento 📄 [Guia de Contribuição](Guia-de-Contribuição).

---

Caso tenha dúvidas, entre em contato com algum dos membros do grupo ou utilize nosso canal no Discord/WhatsApp para alinhamentos rápidos.