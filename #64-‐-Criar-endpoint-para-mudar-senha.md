# Contexto

Todos os usuários precisam mudar de senha

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=113518936&issue=leandrokuranaga%7Cfiap-back%7C64

# Repositório

https://github.com/leandrokuranaga/fiap-back

Implementação

Criar controller na camada de API na UsersController.cs para mudar senha

Obs.: Não esquecer da autenticação documentação no swagger e os atributos principais

`[HttpPatch("change-password")]`  
`[Authorize]`

Na camada de application fazer a validação do corpo da requisição, 
Fazer o usuário utilizar a senha antiga e a senha nova que ele irá querer

`{  `
   `"email":"fulano@hotmail.com",  `
   `"oldPassword": "xyz",  `
   `"newPassword": "yxz",  `
   `"PasswordConfirmation": "yxz"  `
`}`

Conferir se a senha nova e a confirmação batem,

Verificar se a senha antiga é a mesma usando password salt + hash

alterar a senha com repository

e adicionar os notification corretos.

Validar os testes unitários

# Sugestão de quebra de atividades

1. Criar controller com corpo da requisição annotations e documentar o swagger
2. Criar a camada de application validando o corpo, validar a senha e adicionar as notificações corretas.
3. Validar os testes unitários e corrigir