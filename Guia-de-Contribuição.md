# 📘 Guia de Contribuição – Processo de Pull Requests e Commits

Este documento descreve como funciona o processo de **Pull Requests**, **branches**, **commits** e **padrões de contribuição** no projeto da **FIAP**. É essencial seguir essas orientações para manter a organização e qualidade do código.

---

## Índice

> ⚠️ **Importante:** os links abaixo funcionam corretamente em arquivos `.md` renderizados no GitHub. Se você estiver visualizando isso fora do GitHub (como neste editor ou no ChatGPT), os links podem não funcionar como esperado.

1. [[Visão geral](#visão-geral)
2. [[Branches principais](#branches-principais)
3. [[Fluxo de trabalho com branches](#fluxo-de-trabalho-com-branches)
4. [[Padrão de commits](#padrão-de-commits)
5. [[Como abrir um Pull Request (PR)]](#como-abrir-um-pull-request-pr)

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

### `dev`
- Branch usada para **testes e releases**.
- Exemplo: ao finalizar uma fase (ex: Fase 1), cria-se uma **tag de release**.
- Também **não recebe commits diretos**, apenas via PR.

---

## Fluxo de trabalho com branches

### `feature/fase-X`
- Representa a **fase atual de desenvolvimento** do projeto.
- Toda a fase é desenvolvida aqui.
- ❌ Não comitar direto (exceto casos autorizados).
- ✅ Todo trabalho deve vir via **Pull Request**.

### `feature/XXXX`
- Branches criadas **a partir da `feature/fase-X`**, baseadas em Issues.
- Exemplo:
  - Issue: "Criar endpoint POST na controller USERS"
  - Branch: `feature/add-users`
- Ao finalizar, abrir PR para `feature/fase-X`.

#### 🖼️ Visual do Gitflow:
![Imagem do WhatsApp de 2025-03-31 à(s) 19 37 38_89190228](https://github.com/user-attachments/assets/4d0b5522-9879-424c-8eb4-0ae6689d7b84)

---

## Padrão de commits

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

3. Crie uma branch a partir de `feature/fase-X`:
```bash
git checkout -b feature/add-user-controller feature/fase-X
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
   - Faça **Squash and Merge** na branch `feature/fase-X`

---

> Qualquer dúvida, fale com o time ou consulte este guia. ✉️