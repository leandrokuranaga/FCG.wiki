Essa página mostra o processo de pull requests dentro do que foi criado em .github/PULL_REQUESTS_TEMPLATE.md


Main

Branch mais estável e não será feito commits dentro dela, essa branch será para futuros deploys em produção, é uma branch que será trabalhada somente com PR's

Dev

Branch dev será usada para testes ela servirá para fazer o controle de release durante as fases do projeto da fiap ex: terminamos a fase 1 será criado uma tag release com o código fonte nela, é uma branch que será trabalhada somente com PR's

Feature/fase-X

Essa branch é a que será trabalhada durante as fases, é nela que focaremos todo nosso desenvolvimento é uma branch que não podemos commitar direto (salve exceções) será tudo feito via PR.

Feature/XXXX

Essa branch não é fixa, será criada conforme issues, exemplo se eu trabalhar na Issue de criar endpoint POST na controller USERS criarei uma branch feature/add-users a partir da branch Feature/fase-X e então quando finalizar abrir um PR para branch Feature/fase-X.

Na imagem abaixo vemos o processo de como é organizado o gitflow conforme o que foi explicado acima

![Imagem do WhatsApp de 2025-03-31 à(s) 19 37 38_89190228](https://github.com/user-attachments/assets/4d0b5522-9879-424c-8eb4-0ae6689d7b84)

Além disso temos os padrões de commit, geralmente organizaremos da seguinte forma:

tipo(escopo): mensagem curta

Significados 

tipo: o que está sendo feito (ex: nova feature, correção, refatoração...)

escopo (opcional): onde está sendo feita a mudança (ex: user, api, login...)

mensagem: o resumo da alteração

Para os tipos de commit temos todos os abaixo listados

![image](https://github.com/user-attachments/assets/aeeb6b7a-1b05-4a9e-85b1-734d8da884e8)

temos exemplos reais também de cada um dos tipos

feat(login): adicionar autenticação via Google
fix(api): corrigir null reference em cadastro
docs: atualizar documentação do README
style(user): remover espaços desnecessários
refactor(order): separar lógica de pagamento
test(auth): criar teste para token JWT
chore: atualizar .gitignore
build: atualizar versão do SDK .NET
ci: adicionar pipeline de testes no GitHub Actions

Para abertura de PR's fazemos da seguinte forma

1 - Pegue uma Issue aberta e dê assign em seu nome, se não tiver label coloque a label correspondente da atividade

![image](https://github.com/user-attachments/assets/fb7f0841-0044-4e24-8eaa-6406e1e43e96)

2 - Crie uma branch a partir da Feature/X-fase ex: feature/add-user-controller

3 - Faça a implementação e utilize o padrão de commit citado acima ex: feat(user): add user controller

4 - Abra o PR conforme imagem abaixo:

![image](https://github.com/user-attachments/assets/de9bbf9a-5439-4270-ba54-b592ad6e1320)

obs: Siga o template para que possamos nos organizar e avaliar melhor o pull request, e adicione o copilot como review para melhores práticas.

![image](https://github.com/user-attachments/assets/532cc6a1-c636-4d7e-9ae8-3d1e30f6fcd4)

Se houver algum comentário solicitando alterações faça, teste e suba a implementação e peça para a pessoa reavaliar seu PR.

Temos um canal no discord para PR's mas podem usar o whatsapp tambem 
![image](https://github.com/user-attachments/assets/7bb60796-ec83-476f-8809-7028bba3a6aa)


Assim que tiver 2 aprovadores e todas pendências forem resolvidas, dê squash e merge na branch Feature/X-Fase
