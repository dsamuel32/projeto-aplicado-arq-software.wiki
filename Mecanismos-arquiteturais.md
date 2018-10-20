### 4 - Mecanismos arquiteturais

MECANISMO DE ANÁLISE | MECANISMO DE DESIGN                                                                          | MECANISMO DE IMPLEMENTAÇÃO
:-------------------:|:--------------------------------------------------------------------------------------------:|:--------------------------:
Persistência         |Banco de dados NOSQL                                                                          | MongoDB
Segurança            |Camada responsável por controlar o acesso as funcinalidades da aplicação                      | Spring Security/Kotlin
Service Discovery    |Serviço responsável por conhecer a localização de todos os serviços                           | Eureka/Spring Cloud/Kotlin
Api Gateway          |Serviço responsável por ser a o ponto de entrada no sistema                                   | Zull/Spring Cloud/Kotlin
Pagamento            |Api da Braspag reponsável por receper os dados do usuário e efetuar o pagamento               | Rest
Zoom                 |Api de video responsável por gerar uma sala de aula e conectar o aluno e professor            | Rest
Back-end             |Camada responsável por implementar as regras de negócio do sistema                            | Spring Boot/Kotlin/Spring Cloud/Rest
Front-end            |Camada resposável em disponibilizar meio do usuário interagir com o sistema                   | ReactJS
Swagger              |Framework responsável por criar a documentação referente aos endpoints das APIs Rest          | -  
Integração continua  |Verificação para garantir que o sistema esteja sempre com o build em perfeitas condições      | Travis
Deploy               |Configuração do deploy automatizado                                                           | Jenkins
