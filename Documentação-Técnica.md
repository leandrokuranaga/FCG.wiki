# 🕹️ FIAP Cloud Games – Projeto .NET 8

Repositório do projeto **FIAP Cloud Games (FCG)** desenvolvido para o **Tech Challenge da FIAP - Fase 1**.

---

## 📦 Sobre o Projeto

O **FCG** é uma aplicação backend em **.NET 8**, com o objetivo de simular uma plataforma de venda e gerenciamento de jogos digitais. Esta é a **primeira entrega**, focada em:

- Autenticação de usuários  
- Registro de jogos  
- Promoções  
- Controle da biblioteca pessoal

---

## 📈 Status do Projeto

- 🚧 Em desenvolvimento

---

## 📚 Repositórios e Links
- Repositório: https://github.com/leandrokuranaga/fiap-back
- Acesse a Wiki: https://github.com/leandrokuranaga/fiap-back/wiki
- Board: https://github.com/users/leandrokuranaga/projects/3
- Event Storming: https://miro.com/app/board/uXjVIE-KxU8=/?share_link_id=93392242022

---

## 🔧 Tecnologias Utilizadas
Para o desenvolvimento do projeto, foram adotadas tecnologias modernas e boas práticas de arquitetura, incluindo:
- **.NET 8 / C#**
- **PostgreSQL**
- **Entity Framework Core + Migrations**
- **Swagger para documentação de API**
- **Domain-Driven Design (DDD)**
- **Test-Driven Development (TDD)** com camadas de teste separadas
  - XUnit
  - Moq
- **Testes Behavior Driven Development (BDD)**
- **Repository Pattern + Unit of Work**
- **Repository Pattern combinado com Unit of Work**
- **Versionamento de API**
- **FluentValidation**
- **Middlewares Customizadas**
- **Autenticação e Autorização (JWT - JSON Web Tokens)**
  - Autenticação	
  - Autorização

### 🧱 Camadas da Arquitetura

```plaintext
─ API Layer
  ─ Fiap.Api - Exposição da API (Controllers, Swagger)
─ Application Layer
  ─ Fiap.Application - Casos de uso, DTOs, validadores
─ Domain Layer
  ─ Fiap.Domain - Entidades, agregados, interfaces de repositório
─ Infra Layer
  ─ Fiap.Infra.Data - EF Core (DbContext, Seeds, Migrations)
  ─ Fiap.Infra.CrossCutting.IoC - Injeção de dependência
  ─ Fiap.Infra.CrossCutting.Http - Integrações externas (HttpClient)
─ Tests Layer
  ─ Fiap.BDD.Tests- Testes Behavior Driven Development (BDD)
  ─ Fiap.Unit.Tests- Testes unitários organizados por camada
```

---
## :key: Autenticação

A aplicação FCG utiliza um sistema de autenticação baseado em **JSON Web Token (JWT)**. Usuários precisam estar autenticados para acessar os recursos protegidos da API.
A API emite um token JWT que contém informações sobre a identidade do usuário e suas permissões. Para acessar os recursos protegidos, o token JWT deve ser incluído no cabeçalho das requisições. A API então valida a assinatura e o conteúdo do token para garantir a autenticidade da requisição e autorizar o acesso.

---

## 🛠️ Pré-requisitos

- Docker 
- Docker Compose  
- .NET SDK 8.0  
- PostgreSQL (caso não use o Docker)

---

## 📚 Links Úteis

- [📘 .NET 8](https://learn.microsoft.com/en-us/dotnet/)
- [📘 EF Core](https://learn.microsoft.com/en-us/ef/core/)
- [📘 Docker](https://docs.docker.com/)

---

## 🗃️ Estrutura de Pastas

```plaintext
.
└── Fiap/
    ├── src/
    │   ├── Fiap.Api    
    │   ├── Fiap.Application
    │   ├── Fiap.Domain
    │   ├── Fiap.Infra.Data 
    │   ├── Fiap.Infra.CrossCutting.IoC
    │   └── Fiap.Infra.CrossCutting.Http
    └── tests/
        ├── Fiap.BDD.Tests
        └── Fiap.Unit.Tests
```

---

## 🧠 Mapeamento de Domínio (Event Storming)

Utilizamos a técnica de **Event Storming** para modelar os fluxos e entidades principais do sistema de forma colaborativa e visual.

> 🔗 Acesse o board do Miro: [	Acesse o board do Miro: https://miro.com/app/board/uXjVIE-KxU8=/?share_link_id=93392242022](	Acesse o board do Miro: https://miro.com/app/board/uXjVIE-KxU8=/?share_link_id=93392242022)

Esse modelo foi essencial para definir:
- A separação de responsabilidades entre os contextos
- As principais entidades e agregados
- A ordem e reação a eventos do sistema (ex: criação de jogo, compra, promoção ativa)

---

## 🧠 Banco de Dados

### Tabelas principais

- `Users`
- `Games`
- `Promotions`
- `LibraryGames`
- `__EFMigrationsHistory`

### 🔗 Relacionamentos

- `Users` → `LibraryGames`: 1:N (um usuário tem uma biblioteca) 
- `LibraryGames` → `Games`: N:1 (uma biblioteca contém vários jogos, com informações como data e preço de compra) 
- `Games` → `Promotions`: N:1 (um jogo pode estar em uma promoção) - (opcional)

## 🧠 Relacionamento das Tabelas

Além das tabelas principais utilizadas na lógica de negócio, o sistema também possui a tabela `__EFMigrationsHistory`, gerenciada automaticamente pelo Entity Framework Core.

### 📄 Tabela de Migrations

| Tabela                 | Descrição                                               |
|------------------------|-----------------------------------------------------------|
| `__EFMigrationsHistory` | Controla o histórico de migrations aplicadas no banco de dados |

#### Exemplo:
| MigrationId              | ProductVersion |
|--------------------------|----------------|
| 20250406185714_initial   | 9.0.3          |

### 📌 Seed Inicial (EF Core `HasData()`)

O projeto FCG já conta com dados iniciais inseridos automaticamente ao subir a aplicação. Você encontrará usuários, jogos, promoções e bibliotecas de jogos previamente cadastrados, facilitando a exploração dos recursos disponíveis e a compreensão dos fluxos do sistema.

Você tem total liberdade para interagir com esses registros, seja criando, atualizando ou removendo conforme desejar. Todas as operações demonstradas na seção “Exemplos de Requisições” podem ser realizadas via Swagger ou Postman, conforme sua preferência.

Para consultar diretamente os dados persistidos no banco de dados, utilize a ferramenta de administração de sua escolha, como DBeaver, pgAdmin ou similar.

Inclui:

- Usuários padrão (Admin, User)
- Jogos (8 títulos)
- Promoções (3)
- Bibliotecas de jogos por usuário

#### Dados incluídos:
- **Usuários:**
  - `Admin` (admin@gmail.com)
  - `User` (user@gmail.com)
- **Bibliotecas:**
  - Uma biblioteca associada a cada usuário
- **Jogos:**
  - 8 títulos inseridos com nome, gênero e preço
- **Promoções:**
  - 3 promoções com datas de início e fim
- **LibraryGames:**
  - Jogos comprados por usuários com preço pago e data de compra

---

### 📌 Fluxo da Aplicação

* Usuário:
  * Criação de um usuário
  * Autenticação de usuário
  * Visualização de promoções ativas
  * Compra de jogo
  * Visualização da biblioteca de jogos

* Usuário Admin:
  * Autenticação de usuário administrador
  * Criação e edição de jogos
  * Criação e edição de promoções
  * Criação e edição usuários

---

## 🗺️ Diagrama Relacional

![Diagrama Relacional](https://github.com/leandrokuranaga/fiap-back/blob/3e65794e05bfc659739fcb9538e0f1f90ed79517/Diagrama%20Relacional%20FCG.png)

---

## 🗺️ Diagrama Arquitetural

![FCG](https://github.com/user-attachments/assets/3ad60e6e-3d55-4444-a9aa-05e6199f7314)

---

## 🚀 Deploy Final

A entrega será feita via **GitHub Releases**, publicada a partir da **branch `main`**, utilizando uma tag de release..

---

## 🛠️ Guia de Contribuição

- Para mais detalhes sobre PRs e contribuições, acesse [📄 Guia de Contribuição](../../wiki/Guia-de-Contribuição)

---

# 🧪 Guia para rodar o projeto com Docker e SonarQube

Este projeto depende de **Docker** para executar seus serviços (API, banco de dados e SonarQube).

---

## 🐳 Subindo os serviços com Docker

```bash
docker compose up -d --build
```

Acesse a API: [http://localhost:8080/swagger/index.html](http://localhost:8080/swagger/index.html)

## 🎯 Subir serviços específicos:

```bash
docker compose up -d db sonarqube
docker compose up -d app
```

Você também pode iniciar um serviço por vez:

```bash
docker compose up -d db          # Banco de dados
docker compose up -d app         # API
docker compose up -d sonarqube   # SonarQube
```

---

## 🔐 Configuração do SonarQube

1. Acesse: [http://localhost:9000](http://localhost:9000)  
2. Login:  
  - **Usuário:** `admin`
   - **Senha:** `admin`
3. Altere a senha, gere um token em **My Account > Security**
4. No arquivo `.env-dev`, adicione:

```env
SONAR_TOKEN=seu_token_gerado
```

5. Renomeie o arquivo:

```bash
mv .env-dev .env
```

## ▶️ Análise com SonarQube

1. Execute `sonar-analyze.bat`
2. Veja os resultados em [http://localhost:9000](http://localhost:9000)
3. Vá até a seção "Projetos" para visualizar os resultados da análise


---

## 🛢️ Configuração do banco de dados

No arquivo `.env` (anteriormente `.env-dev`), configure as variáveis:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=sua_senha
POSTGRES_DB=FIAP
```

Essas variáveis são usadas pelo Docker para inicializar o banco e pela aplicação para se conectar a ele.

---

# 🖥️ Execução Manual (sem Docker)

### 1. Clonar o projeto

```bash
git clone https://github.com/leandrokuranaga/fiap-back.git
cd fiap-back
```

### 2. Restaurar pacotes

```bash
dotnet restore
```

### 3. Configurar o banco (`appsettings.json` e `appsetting.develop.json`)

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=Meu_Banco_;User Id=seu_banco;Password=sua_senha;"
}
```

### 4. Aplicar migrations

```bash
dotnet ef database update
```

### 5. Rodar a aplicação

```bash
dotnet run --project ./src/Fiap.Api
```

---

## 📡 Exemplos de Requisições

### 🔐 Login

**POST** `/api/v1/auth/login`

```json
{
  "username": "john.doe@hotmail.com",
  "password": "Password123!"
}
```

---

### 🎮 Criar Jogo

**POST** `/api/v1/games`

```json
{
  "name": "Elden Ring",
  "genre": "Adventure",
  "price": 299.90,
  "promotionId": null
}
```

### 🎮 Listar Jogos

**GET** `/api/v1/games`

---

### 🎮 Obter Jogo por ID

**GET** `/api/v1/games/{id}`

---

### 🏷️ Criar Promoção

**POST** `/api/v1/promotions`

```json
{
  "discount": 25,
  "expirationDate": "2025-05-22T03:47:12.1123632Z",
  "gameId": [1, 2, 3]
}
```

### 🏷️ Atualizar Promoção

**PATCH** `/api/v1/promotions/{id}`

```json
{
  "discount": 10,
  "expirationDate": "2025-05-22T03:47:12.1213794Z",
  "gameId": [1, 2, 3]
}
```

### 🏷️ Obter Promoção por ID

**GET** `/api/v1/promotions/{id}`

---

### 👤 Criar Usuário

**POST** `/api/v1/users/create`

```json
{
  "name": "John Doe",
  "email": "john.doe@hotmail.com",
  "password": "Password123!"
}
```

### 👤 Criar Admin

**POST** `/api/v1/users/create-admin`

```json
{
  "name": "John Doe",
  "email": "john.doe@hotmail.com",
  "password": "Password123!",
  "typeUser": 1,
  "active": true
}
```

### 👤 Atualizar Usuário

**PATCH** `/api/v1/users/{id}`

```json
{
  "name": "Maria Carie",
  "email": "maria.carie@hotmail.com",
  "password": "Password456!",
  "type": 1,
  "active": false
}
```

### 👤 Deletar Usuário

**DELETE** `/api/v1/users/{id}`

---

### 👤 Obter Usuário por ID

**GET** `/api/v1/users/{id}`

---

### 👥 Listar Todos Usuários

**GET** `/api/v1/users`

---

### 🎮📚 Biblioteca de Jogos do Usuário Logado

**GET** `/api/v1/users/users-games`

## 📚Testes e Documentação

### Postman

#### 1. Autenticação

![image](https://github.com/user-attachments/assets/fe9b8aa8-08f8-42ed-808a-20a4a8b0e188)

---

#### 2. Games

- `GET /api/v1/games`: Retorna a lista de todos os jogos cadastrados.
![image](https://github.com/user-attachments/assets/f8c20416-109a-4b1c-8d10-f5b07720c6e6)

- `POST /api/v1/games`: Cria um novo jogo.
![image](https://github.com/user-attachments/assets/1f6aaee7-3bc7-4c36-97ee-7d1e82769344)

---

#### 3. Promoções

- `POST /api/v1/promotions`: Cadastra uma nova promoção.
![image](https://github.com/user-attachments/assets/3a925e35-a57b-4ab3-a6f4-9cf88901f844)

- `PATCH /api/v1/promotions/{id}`: Atualiza um valor para uma promoção para N ou 0 jogos.
![image](https://github.com/user-attachments/assets/2b93fb19-6b2d-4e0b-b0f5-7540ee60b26c)

---

#### 4. 👤 Usuários

- `GET /api/v1/usuarios`: Retorna a lista de todos os usuários.
![image](https://github.com/user-attachments/assets/919e7926-fa30-4f78-b87d-749533105656)

- `GET /api/v1/usuarios/{id}`: Retorna os dados de um usuário específico.
![image](https://github.com/user-attachments/assets/8a362aaa-cb64-402a-b83a-721e8e02838d)

- `POST /api/v1/usuarios`: Cria um usuário.
![image](https://github.com/user-attachments/assets/5e1d7d32-8212-4eff-8bac-6438aac1d9f1)

- `POST /api/v1/create-admin`: Cria um usuário administrador.
![image](https://github.com/user-attachments/assets/dcf7bf8b-cdf2-4d8d-8596-63bc6031e02f)

- `PATCH /api/v1/usuarios/{id}`: Atualiza os dados de um usuário existente.
![image](https://github.com/user-attachments/assets/4e07363b-a8e3-47fe-b4ed-381e31d1845d)

- `DELETE /api/v1/usuarios/{id}`: Remove um usuário.
![image](https://github.com/user-attachments/assets/29bd67d3-a3d6-4856-89e5-93d9ea713950)

---

### Swagger
![image](https://github.com/user-attachments/assets/bd7327b6-8bb4-438c-9838-5154802db3a1)


 
