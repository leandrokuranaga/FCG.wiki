# Contexto

Utilizar a observabilidade criada na poc para poder atender o requisito do tech challenge  

Link da estória: https://github.com/users/leandrokuranaga/projects/5/views/1?pane=issue&itemId=118605029&issue=leandrokuranaga%7Cfiap-back%7C191

# Repositório

https://github.com/leandrokuranaga/fiap-back
Utilizar repo poc para se guiar em como fazer: https://github.com/leandrokuranaga/Fiap-Poc  

# Implementação

Configurar o **AppSettings.Json** como está no repositório da poc

Ver a possibilidade de configurar no **NativeInjector.cs** com um método  

`public static void AddObservability(this IServiceCollection services, IConfiguration configuration) { }`

Usar todos os serviços que foram configurados na poc e os que tiverem com valores setados na mão utilizar o **AppSettings **para esconder esse valor

Criar os arquivos yaml do prometheus, do loki e a pasta grafana com a mesma configuração

Editar docker-compose para testar localmente

Os serviços ficam nas portas 

Loki: 3100/ready
Prometheus: 9090/targets?search= (Obs.: O serviço da instância deve estar como up)
Jaeger: 16686
Grafana: 3000

No jaeger deve aparecer o tracing como abaixo:

![image](https://github.com/user-attachments/assets/f3e1c488-ab58-4006-9597-07f8191c8a5f)

Para mais dúvidas consultar [Observabilidade](Observabilidade)  

# Sugestão de quebra

Configurar o AppSettings.json e development  
Configurar o native injector com os serviços e adicionar na classe program.cs  
Adicionar os serviços dentro do docker-compose e os arquivos yaml  
Testar a funcionalidade

