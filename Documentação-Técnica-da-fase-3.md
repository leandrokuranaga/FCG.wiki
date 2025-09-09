Microsserviços

A api foi dividida em 3 microsserviços principais, 1 function e 1 gateway

https://github.com/leandrokuranaga/Fiap-Payment - Lida com pagamentos, webhook, tem integração com stripe

https://github.com/leandrokuranaga/Fiap-CRM - Lida com usuários, autenticação e tem integração com o Keycloak

https://github.com/leandrokuranaga/Fiap-Events - Função lambda para envio de email de boas vindas

https://github.com/leandrokuranaga/Fiap-Proxy - Gateway que redireciona as rotas, aplica rate limit e fará o load balancer.

https://github.com/leandrokuranaga/FCG - Lida com jogos

Elasticsearch






Função Lambda 

A lambda foi criada com o intuito de reduzir a carga da api CRM (usuários), quando registrado na plataforma, criamos um evento de integração e processamos a mensagem via outbox jogando na fila lambda-queue, a lambda tem um trigger via SQS que toda vez que tem algo nessa fila é ativada, a mensagem é processada e um email de boas vindas é enviado.





API Gateway

Para o api gateway utilizamos o yarp, ele é o responsável por lidar com autenticação, autorização, roteamento, rate limit e load balancing das aplicações, além de tudo utilizamos o yarp para fazer a comunicação entre microsserviços via rest.


Event sourcing

Para cada evento emitido na aplicação utilizamos o banco kurrentdb para armazenar todo o estado da aplicação e mantermos uma auditabilidade do que foi feito.





Arquitetura




