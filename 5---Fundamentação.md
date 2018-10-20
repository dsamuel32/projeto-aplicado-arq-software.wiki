### 5 - Fundamentação

Nesta seção será apresentado qual o motivo da utilização das tecnologias definidas e integração como sistemas de terceiros.

### 5.1 Padrões Utilizados

* Micro Serviços: estilo arquitetural que nos permite quebrar o sistema em vários módulos nos trazendo como vantagem a facilidade de reuso, escalabilidade, redução da complexidade, facilidade na manutenção e facilidade quando precisar acoplar um novo módulo. 
* MVC/DAO: altamente documentado, utilizado mundialmente, separa bem as responsabilidades dentro da aplicação além de ser um padrão simples e de fácil entendimento.
* API Gateway: define um único ponto de entrada para os sistema, facilitando na integração com os clientes (web, app).
* Service Registry: possibilita registrar os serviços disponíveis na instituição em um único lugar, possibilitando substituir serviços existentes (alteração de destinos físicos) e já estarem disponíveis para uso sem a necessidade de codificação.  

### 5.2 Frameworks/Tecnologia

* Spring Boot: Framework que permite a construção de aplicações stand-alone baseadas no Spring Framework de forma fácil e rápida, pois já vem com Embed Tomcat, Jetty or Undertow embarcados (sem necessidade de gerar um arquivo WAR) e não existe a necessidade de efetuar muitas configurações.  
* Spring Security: Framework consolidado no mercado focado em autenticação e autorização de usuários em aplicações Java, altamente customizado.
* Spring Cloud: Framework que incorporou a statc de micro serviços da Netflix que nos prove ferramentas para um rápido desenvolvimento de aplicações distribuídas com os principais padrões de mercado (configuration management, service discovery, circuit breakers, intelligent routing, micro-proxy, control bus, one-time tokens, global locks, leadership election, distributed sessions, cluster state).
* Spring Data: Framework prove um fácil acesso a dados com diversas tecnologias com bancos relacionais e NOSQL alem de diponibilzar formas de acesso através de ORM.
* ReactJS: Framework para construção de componentes web baseado em Javascrit, com uma grande aceitação pela comunidade e de fácil compreenssão.
* Kotlin: Linguagem de programação orientada a objetos e com uma pegada funcional, executada na JVM, reduz extremamente o boilerplate de códigos, além de ser totalmente compativél com bibliotecas Java.
    
### 5.3 APIs de Terceiros

* Zoom: API para criação de uma sala virtual onde acontecerá a interação entre professor e aluno. Escolhida nesse primeiro momento pelo fato de transmissão de vídeo ser algo complexo e por nos disponibilizar todos os recursos necessários para atender bem tanto aluno como professor. 
* Braspag: API de pagamento da Cielo escolhida por ser de uma empresa forte no mercado de pagamento e disponibilizar varias formas de integração (Rest/SOAP).