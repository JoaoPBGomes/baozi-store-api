# Baozi Store API #

API REST desenvolvida em Java com Spring Boot e Spring Data JPA para gerenciamento de clientes, produtos e pedidos da "Baozi Store", utilizando MySQL como banco de dados relacional. API REST construída com objetivo acadêmico.

1 - Tecnologias e Pré-requisitos

*Java 21 (ou versão compatível do JDK)
*Maven (ou Maven Wrapper `./mvnw` incluído no projeto)
*MySQL 8.x com o banco de dados `baozi_store` criado
*VS Code com extensões de Java / Spring Boot (opcional, para execução pela IDE)
*Postman para teste dos endpoints HTTP

2 - Configuração do Banco de Dados

Antes de rodar a aplicação, crie o schema no MySQL:

CREATE DATABASE baozi_store;

3 - Configuração das propriedades

As credenciais padrão configuradas em `src/main/resources/application.properties` são:

spring.application.name=baozi-store

spring.datasource.url=jdbc:mysql://localhost:3306/baozi_store?serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=1234

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true