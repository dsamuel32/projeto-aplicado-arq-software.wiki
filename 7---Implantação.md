### 7 - Implantação

A aplicação foi projeta para ser executado de forma distribuída e possibilitar que seja altamente escalável. Para isso cada módulo vai ser executado em um container Docker e executado no ambiente de cloud computer.

### 7.1 - Diagrama de Deploy

![Diagrama Deploy](https://github.com/dsamuel32/projeto-aplicado-arq-software/blob/master/documentos/deploy.png)

### 7.2 - Build

- Requisitos
    - JDK 8
    - Maven 3+
    - Docker

- Criar network dos containers

```
docker create network projeto-aplicado
```

 - Efetuar build dos projetos
```
mvn clean install
```

- Entrar dentro da pasta mongodb > producao executar o script

```
build.sh
```

 - Para criar cada a imagem de cada projeto é necessário executar o script

```
build.sh
```