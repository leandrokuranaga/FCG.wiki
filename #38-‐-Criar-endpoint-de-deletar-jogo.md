# Contexto

Usuário admin precisa excluir jogos quando quiser

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=113519027&issue=leandrokuranaga%7Cfiap-back%7C38

# Repositório

https://github.com/leandrokuranaga/fiap-back

# Implementação

Criar controller na camada de API na **GamesController.cs** para deletar jogo 

Obs.: Não esquecer da autenticação documentação no swagger e os atributos principais

`[HttpDelete("{id:int:min(1)}")]`   
`[Authorize(Roles = "Admin")]`

Na camada de application fazer a validação do corpo da requisição, invalidar o cache como na [história](https://github.com/leandrokuranaga/fiap-back/wiki/%23189-%E2%80%90-%5BFeature%5D-%E2%80%90-Implementar-hybrid-cache-no-projeto) e adicionar os notification corretos.

Validar os testes unitários

# Sugestão de quebra de atividades

1. Criar controller com corpo da requisição annotations e documentar o swagger
2. Criar a camada de application validando o corpo, invalidar o cache e adicionar as notificações corretas.
3. Validar os testes unitários e corrigir

