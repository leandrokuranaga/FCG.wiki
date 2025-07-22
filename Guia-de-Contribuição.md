# 📘 Guia de Contribuição – Processo de Pull Requests e Commits

Este documento descreve como funciona o processo de **Pull Requests**, **branches**, **commits** e **padrões de contribuição** no projeto da **FIAP**. É essencial seguir essas orientações para manter a organização e qualidade do código.

---

## Índice


1. [Visão geral](#visão-geral)
2. [Branches principais](#branches-principais)
3. [Fluxo de trabalho com branches](#fluxo-de-trabalho-com-branches)
4. [Padrão de commits](#padrão-de-commits)
5. [Como abrir um Pull Request (PR)](#como-abrir-um-pull-request-pr)

---

## Visão geral

Essa página mostra o processo de Pull Requests dentro do que foi criado em `.github/PULL_REQUESTS_TEMPLATE.md`, além de explicar como funciona o GitFlow e os padrões de commits adotados.

---

## Branches principais

### `main`
- Branch **mais estável** do projeto.
- **Sem commits diretos**.
- Usada apenas para **deploys em produção**.
- Toda alteração nela deve vir de um **Pull Request**.

### `develop`
- Branch usada para **desenvolvimento contínuo** e integração de features.
- Recebe PRs de branches `feature/*`, `hotfix/*` e `release/*`.

---

## Fluxo de trabalho com branches

### 🔧 `feature/*`
- Criadas a partir de `develop`.
- Representam **funcionalidades específicas**.
- Exemplo:
  - Issue: "Criar endpoint POST na controller USERS"
  - Branch: `feature/add-users`
- Finalizou? Abra um PR para `develop`.

### 🚀 `release/*`
- Criadas a partir da `develop` quando o projeto está pronto para uma nova versão.
- Usadas para **testes finais**, ajustes de versão, revisão de documentação e changelog.
- Após revisão, deve ser feito:
  - PR para `main` (release oficial com tag)
  - PR para `develop` (para sincronizar alterações feitas na release)

### 🔥 `hotfix/*`
- Criadas a partir da `main` quando é necessário corrigir algo urgente em produção.
- Após correção, deve ser feito:
  - PR para `main` (para corrigir produção)
  - PR para `develop` (para manter tudo sincronizado)

---

### 🖼️ Visual do Git Flow Simplificado:

```plaintext
feature/login
        |
        v
     develop
        |
        v
  release/1.0.0 ----> main  (merge + tag v1.0.0)
        |
        v
     develop  (merge de volta pra manter histórico)

hotfix/1.0.1 ----> main (tag v1.0.1)
        |
        v
     develop

```

# Gitflow

## 🔧 Feature

- Criamos uma branch a partir da `develop`.
- Fazemos as alterações necessárias.
- Abrimos um Pull Request (PR) para a `develop`.

![Gitflow Feature](https://github.com/user-attachments/assets/85e58751-db02-4935-99a2-81defc57570d)

---

## 🚀 Release

- Criamos uma branch `release/x.y.z` a partir da `develop`.
- Testamos e estabilizamos as alterações.
- Abrimos dois PRs:
  - Um para a `main`
  - Outro para a `develop` (para manter as branches sincronizadas)

📌 Exemplo: `release/1.0.0`

![Gitflow Release](https://github.com/user-attachments/assets/e44cf226-252e-4ec2-a207-1b9ad82fd563)

---

## 🛠️ Hotfix

- Criamos uma branch `hotfix/x.y.z` a partir da `main`.
- Corrigimos o problema identificado.
- Abrimos dois PRs:
  - Um para a `main`
  - Outro para a `develop` (para refletir a correção no fluxo de desenvolvimento)

📌 Exemplo: `hotfix/1.0.1`

![Gitflow Hotfix](https://github.com/user-attachments/assets/f36c4423-51a5-4d25-b2cc-8660b1cd71b3)



---

## Padrão de commits

Obs.: Necessário setar a chave GPG para fazer commits [GPG](Criar-chave-GPG-e-assinar-commits-digitalmente)

### Estrutura:
```
tipo(escopo): mensagem curta
```

### Significados:
- `tipo`: o que está sendo feito (ex: nova feature, correção, refatoração...)
- `escopo` (opcional): onde está sendo feita a mudança (ex: user, api, login...)
- `mensagem`: o resumo da alteração

### Tipos de commit:

| Tipo     | Descrição                            |
|----------|-----------------------------------------|
| `feat`   | Nova funcionalidade                     |
| `fix`    | Correção de bug                       |
| `docs`   | Mudanças na documentação              |
| `style`  | Formatação, espaços, ponto e vírgula   |
| `refactor` | Refatoração sem mudar comportamento |
| `test`   | Adição/edição de testes                |
| `chore`  | Tarefa auxiliar, como .gitignore        |
| `build`  | Mudanças de dependências ou build        |
| `ci`     | Mudanças em pipelines/CI                |
| `revert` | Reversão de commit                     |

![image](https://github.com/user-attachments/assets/aeeb6b7a-1b05-4a9e-85b1-734d8da884e8)

### Exemplos reais:
```bash
feat(login): adicionar autenticação via Google
fix(api): corrigir null reference em cadastro
docs: atualizar documentação do README
style(user): remover espaços desnecessários
refactor(order): separar lógica de pagamento
test(auth): criar teste para token JWT
chore: atualizar .gitignore
build: atualizar versão do SDK .NET
ci: adicionar pipeline de testes no GitHub Actions
```

---

## Como abrir um Pull Request (PR)

1. Pegue uma Issue aberta e dê assign para você.
2. Se a Issue não tiver label, adicione uma correspondente à atividade.

![image](https://github.com/user-attachments/assets/fb7f0841-0044-4e24-8eaa-6406e1e43e96)

3. Crie uma branch a partir de `dev`:
```bash
git checkout -b feature/add-user-controller dev
```

4. Faça a implementação e utilize o padrão de commit:
```bash
feat(user): add user controller
```

5. Abra o Pull Request:

![image](https://github.com/user-attachments/assets/de9bbf9a-5439-4270-ba54-b592ad6e1320)

📝 **Obs:**
- Siga o template para facilitar a avaliação do PR.
- Adicione o **Copilot como reviewer** para feedbacks de boas práticas.

![image](https://github.com/user-attachments/assets/532cc6a1-c636-4d7e-9ae8-3d1e30f6fcd4)

6. Se houver comentários solicitando alterações:
   - Faça os ajustes
   - Teste e suba novamente
   - Peça reavaliação

7. Temos um canal no Discord para falar sobre PRs, mas o WhatsApp também pode ser usado:

![image](https://github.com/user-attachments/assets/7bb60796-ec83-476f-8809-7028bba3a6aa)

8. Após 2 aprovadores e todas as pendências resolvidas:
   - Faça **Squash and Merge** na branch `dev`

---

> Qualquer dúvida, fale com o time ou consulte este guia. ✉️