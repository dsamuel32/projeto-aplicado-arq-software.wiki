### 2 - Visão Geral

Nesta seção será apresentado os módulos dos sistema e os padrões para construção da arquitetura e como cada módulo será organizado.

### 2.1 - Módulos

* Cadastro Aluno/Professor: responsável por manter os cadastros dos usuários (alunos/professores).
* Notificação: responsável por enviar notificações aos usuários. Ex: Quando um aluno agendar uma aula.
* Pagamento: responsável por controlar o pagamento das aulas e se integrar com o sistema de pagamentos da Braspag.
* Agendamento: responsável por disponibilizar recursos referente a aulas (cadastro/agendamento) além de se integrar com API do Zoom e disponibilizar aos usuários acesso a sala de aula virtual criada.
* Relatório: responsável por disponibilizar relatórios aos usuários.

### 2.2 - Padrões Utilizados

A arquitetura escolhida permite ao sistema uma maior modularizarão, facilitando a manutenção do software e a integração com futuros módulos previstos. Para atender esses requisitos foi utilizado os padrões de micro serviços e MVC (Model, View, Controller), DAO (Data Access Object) e API Gateway. 

### 2.2.1 - Micro Serviços  

Estilo arquitetural que divide um projeto de grande porte em pequenos módulo onde cada um é responsável por partes do negocio da empresa, possuem seu ambiente de execução e de deploy isolados se integrando na maioria das vezes através de mecanismos leves com por exemplo de APIs com recursos HTTP (Rest). 

### 2.2.2 - MVC (Model, View, Controller)/DAO (Data Access Object)

Para a construção de cada módulo (micro serviço) será utilizado os padrões MVC e DAO. Segue abaixo uma breve explicação sobre esses padrões.

A camada Model é responsável por estabelecer o domínio da aplicação na solução proposta, inerentes ao contexto. Ela se comunica diretamente apenas com as camadas Controller e DAO.

A camada Controller é responsável por processar as informações provenientes da View, ou seja, informações solicitadas pelo usuário, controlando o fluxo da aplicação e utilizando ou alterando dados da Model. Essa camada também estabelece comunicação com o banco de dados por intermédio da camada DAO.

Dessa forma, a camada DAO (Data Access Object) é responsável por realizar a persistência no banco de dados.

Na imagem abaixo pode ser vista a estrutura de comunicação estabelecida entre as camadas.

![Visão MVC](https://github.com/dsamuel32/projeto-aplicado-arq-software/blob/master/documentos/mvc.png)

### 2.2.3 - Service Registry - Eureka 

É uma forma de registrar todos os serviços disponíveis dentro da instituição e permitir que qualquer um consiga utiliza-los sem o conhecimento onde recurso se encontra. 

Para facilitar a utilização de service registry a Netflix criou o Eureka que é uma ferramenta que permite que cadas micro serviço se registre de forma dinâmica e sejam encontrados por outros módulos de forma dinâmica.

A imagem abaixo demostra como os serviços vão ser registrados no módulo de service registry (Eureka).

![Diagrama de Registro no Discovery Service](https://github.com/dsamuel32/projeto-aplicado-arq-software/blob/master/documentos/visao_geral_registro_eureka.png)

### 2.2.4 - API Gateway - Zull

É um padrão que define um único ponto de entrada para um conjunto de micro serviços. 

Na arquitetura vai ser utilizado o Zuul ferramenta desenvolvida pela Netflix e incorporada dentro do Spring Cloud que os possibilita integrar com o nosso service resistry (Eureka), além de efetuar o papel de load balance. 

A imagem abaixo mostra como os serviços vão se comunicar via api gateway (Zull).

![Diagrama Chamadas de Serviços](https://github.com/dsamuel32/projeto-aplicado-arq-software/blob/master/documentos/visao_geral_chamada_api.png)