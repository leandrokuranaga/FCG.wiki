Necessário para poder subir os commits ao repositório para saber a integridade de quem está subindo os commits

[Criar Chave GPG](https://docs.github.com/pt/authentication/managing-commit-signature-verification/generating-a-new-gpg-key)

[Adicionar ao Github](https://docs.github.com/pt/authentication/managing-commit-signature-verification/adding-a-gpg-key-to-your-github-account)

Para assinar automaticamente é necessário copiar a key id e utilizar os comandos

`git config --global user.signingkey {Key ID}`

`git config --global commit.gpgsign true`

`git config --global tag.gpgsign true`