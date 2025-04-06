<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Guia de Contribuição – Processo de Pull Requests e Commits</h1>
<p>Este documento descreve como funciona o processo de <strong>Pull Requests</strong>, <strong>branches</strong>, <strong>commits</strong> e <strong>padrões de contribuição</strong> no projeto da <strong>FIAP</strong>. É essencial seguir essas orientações para manter a organização e qualidade do código.</p>
<hr>
<h2>Índice</h2>
<blockquote>
<p>⚠️ <strong>Importante:</strong> os links abaixo funcionam corretamente em arquivos <code inline="">.md</code> renderizados no GitHub. Se você estiver visualizando isso fora do GitHub (como neste editor ou no ChatGPT), os links podem não funcionar como esperado.</p>
</blockquote>
<ol>
<li>
<p><a href="https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#vis%C3%A3o-geral">Visão geral</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#branches-principais">Branches principais</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#fluxo-de-trabalho-com-branches">Fluxo de trabalho com branches</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#padr%C3%A3o-de-commits">Padrão de commits</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#como-abrir-um-pull-request-pr">Como abrir um Pull Request (PR)</a></p>
</li>
</ol>
<hr>
<h2>Visão geral</h2>
<p>Essa página mostra o processo de Pull Requests dentro do que foi criado em <code inline="">.github/PULL_REQUESTS_TEMPLATE.md</code>, além de explicar como funciona o GitFlow e os padrões de commits adotados.</p>
<hr>
<h2>Branches principais</h2>
<h3><code inline="">main</code></h3>
<ul>
<li>
<p>Branch <strong>mais estável</strong> do projeto.</p>
</li>
<li>
<p><strong>Sem commits diretos</strong>.</p>
</li>
<li>
<p>Usada apenas para <strong>deploys em produção</strong>.</p>
</li>
<li>
<p>Toda alteração nela deve vir de um <strong>Pull Request</strong>.</p>
</li>
</ul>
<h3><code inline="">dev</code></h3>
<ul>
<li>
<p>Branch usada para <strong>testes e releases</strong>.</p>
</li>
<li>
<p>Exemplo: ao finalizar uma fase (ex: Fase 1), cria-se uma <strong>tag de release</strong>.</p>
</li>
<li>
<p>Também <strong>não recebe commits diretos</strong>, apenas via PR.</p>
</li>
</ul>
<hr>
<h2>Fluxo de trabalho com branches</h2>
<h3><code inline="">feature/fase-X</code></h3>
<ul>
<li>
<p>Representa a <strong>fase atual de desenvolvimento</strong> do projeto.</p>
</li>
<li>
<p>Toda a fase é desenvolvida aqui.</p>
</li>
<li>
<p>❌ Não comitar direto (exceto casos autorizados).</p>
</li>
<li>
<p>✅ Todo trabalho deve vir via <strong>Pull Request</strong>.</p>
</li>
</ul>
<h3><code inline="">feature/XXXX</code></h3>
<ul>
<li>
<p>Branches criadas <strong>a partir da <code inline="">feature/fase-X</code></strong>, baseadas em Issues.</p>
</li>
<li>
<p>Exemplo:</p>
<ul>
<li>
<p>Issue: "Criar endpoint POST na controller USERS"</p>
</li>
<li>
<p>Branch: <code inline="">feature/add-users</code></p>
</li>
</ul>
</li>
<li>
<p>Ao finalizar, abrir PR para <code inline="">feature/fase-X</code>.</p>
</li>
</ul>
<h4>🖼️ Visual do Gitflow:</h4>
<p><img src="https://github.com/user-attachments/assets/4d0b5522-9879-424c-8eb4-0ae6689d7b84" alt="Imagem do WhatsApp de 2025-03-31 à(s) 19 37 38_89190228"></p>
<hr>
<h2>Padrão de commits</h2>
<h3>Estrutura:</h3>
<pre><code>tipo(escopo): mensagem curta
</code></pre>
<h3>Significados:</h3>
<ul>
<li>
<p><code inline="">tipo</code>: o que está sendo feito (ex: nova feature, correção, refatoração...)</p>
</li>
<li>
<p><code inline="">escopo</code> (opcional): onde está sendo feita a mudança (ex: user, api, login...)</p>
</li>
<li>
<p><code inline="">mensagem</code>: o resumo da alteração</p>
</li>
</ul>
<h3>Tipos de commit:</h3>

Tipo | Descrição
-- | --
feat | Nova funcionalidade
fix | Correção de bug
docs | Mudanças na documentação
style | Formatação, espaços, ponto e vírgula
refactor | Refatoração sem mudar comportamento
test | Adição/edição de testes
chore | Tarefa auxiliar, como .gitignore
build | Mudanças de dependências ou build
ci | Mudanças em pipelines/CI
revert | Reversão de commit


<p><img src="https://github.com/user-attachments/assets/aeeb6b7a-1b05-4a9e-85b1-734d8da884e8" alt="image"></p>
<h3>Exemplos reais:</h3>
<pre><code class="language-bash">feat(login): adicionar autenticação via Google
fix(api): corrigir null reference em cadastro
docs: atualizar documentação do README
style(user): remover espaços desnecessários
refactor(order): separar lógica de pagamento
test(auth): criar teste para token JWT
chore: atualizar .gitignore
build: atualizar versão do SDK .NET
ci: adicionar pipeline de testes no GitHub Actions
</code></pre>
<hr>
<h2>Como abrir um Pull Request (PR)</h2>
<ol>
<li>
<p>Pegue uma Issue aberta e dê assign para você.</p>
</li>
<li>
<p>Se a Issue não tiver label, adicione uma correspondente à atividade.</p>
</li>
</ol>
<p><img src="https://github.com/user-attachments/assets/fb7f0841-0044-4e24-8eaa-6406e1e43e96" alt="image"></p>
<ol start="3">
<li>
<p>Crie uma branch a partir de <code inline="">feature/fase-X</code>:</p>
</li>
</ol>
<pre><code class="language-bash">git checkout -b feature/add-user-controller feature/fase-X
</code></pre>
<ol start="4">
<li>
<p>Faça a implementação e utilize o padrão de commit:</p>
</li>
</ol>
<pre><code class="language-bash">feat(user): add user controller
</code></pre>
<ol start="5">
<li>
<p>Abra o Pull Request:</p>
</li>
</ol>
<p><img src="https://github.com/user-attachments/assets/de9bbf9a-5439-4270-ba54-b592ad6e1320" alt="image"></p>
<p>📝 <strong>Obs:</strong></p>
<ul>
<li>
<p>Siga o template para facilitar a avaliação do PR.</p>
</li>
<li>
<p>Adicione o <strong>Copilot como reviewer</strong> para feedbacks de boas práticas.</p>
</li>
</ul>
<p><img src="https://github.com/user-attachments/assets/532cc6a1-c636-4d7e-9ae8-3d1e30f6fcd4" alt="image"></p>
<ol start="6">
<li>
<p>Se houver comentários solicitando alterações:</p>
<ul>
<li>
<p>Faça os ajustes</p>
</li>
<li>
<p>Teste e suba novamente</p>
</li>
<li>
<p>Peça reavaliação</p>
</li>
</ul>
</li>
<li>
<p>Temos um canal no Discord para falar sobre PRs, mas o WhatsApp também pode ser usado:</p>
</li>
</ol>
<p><img src="https://github.com/user-attachments/assets/7bb60796-ec83-476f-8809-7028bba3a6aa" alt="image"></p>
<ol start="8">
<li>
<p>Após 2 aprovadores e todas as pendências resolvidas:</p>
<ul>
<li>
<p>Faça <strong>Squash and Merge</strong> na branch <code inline="">feature/fase-X</code></p>
</li>
</ul>
</li>
</ol>
<hr>
<blockquote>
<p>Qualquer dúvida, fale com o time ou consulte este guia. ✉️</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 📘 Guia de Contribuição – Processo de Pull Requests e Commits

Este documento descreve como funciona o processo de **Pull Requests**, **branches**, **commits** e **padrões de contribuição** no projeto da **FIAP**. É essencial seguir essas orientações para manter a organização e qualidade do código.

---

## Índice

> ⚠️ **Importante:** os links abaixo funcionam corretamente em arquivos `.md` renderizados no GitHub. Se você estiver visualizando isso fora do GitHub (como neste editor ou no ChatGPT), os links podem não funcionar como esperado.

1. [[Visão geral](https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#vis%C3%A3o-geral)](#visão-geral)
2. [[Branches principais](https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#branches-principais)](#branches-principais)
3. [[Fluxo de trabalho com branches](https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#fluxo-de-trabalho-com-branches)](#fluxo-de-trabalho-com-branches)
4. [[Padrão de commits](https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#padr%C3%A3o-de-commits)](#padrão-de-commits)
5. [[Como abrir um Pull Request (PR)](https://chatgpt.com/c/67f2bec7-274c-800e-9a93-35d54ca56ee9#como-abrir-um-pull-request-pr)](#como-abrir-um-pull-request-pr)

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