# 🔗 Encurtador de URL – API REST

## 📌 Visão Geral
Este projeto é uma **API REST de encurtamento de URLs**, desenvolvida com **Spring Boot** e **Java 21**, oferecendo operações completas de **CRUD**, persistência em **PostgreSQL** e execução via **Docker**.

---

## Stack do Projeto:
- Java 21
- Spring Boot
- Spring Web (REST)
- Spring Data JPA
- Maven
- PostgreSQL
- Docker
- Docker Compose

## Passos do projeto 

- Use o link abaixo como exemplo para criar seu projeto, logicamente alterando os dados do Project Metadata.

[Link para o https://start.spring.io](https://start.spring.io/#!type=maven-project&language=java&platformVersion=3.5.9&packaging=jar&configurationFileFormat=yaml&jvmVersion=21&groupId=com.github.braullio&artifactId=exemplo&name=exemplo&description=Projeto%20Spring%20Boot%20com%20Java%2021%20e%20PostgreSQL&packageName=com.github.braullio.exemplo&dependencies=web,data-jpa,postgresql,lombok,devtools)

- Fazer um commit no github pessoal com o arquivo gerado, esse commit necessariamente tem que chamar: 
```
git init
```

- Para alterações / implementações de novos codigos tenha em mente:
  - Crie um branch com no maximo 10 arquivos 
  - Quando ficar pronta a branch me informe pelo whastapp
  - Seja simples


> ## Dicas
> - Para Spring: [Youtube](https://www.youtube.com/results?search_query=projeto+web+spring+) <br>
> - Para Docker: [Youtube](https://www.youtube.com/results?search_query=docker+iniciantes) <br>
> - Para Postgrsql: [Youtube](https://www.youtube.com/results?search_query=postgresql+docker)
> - Seria interessante vc dar uma lida ou falar com o chatgpt, para que serve cada dependencia ou cada item desse Readme.md
> - Se esta em duvida de como escrever um commit ou até mesmo branch, lembresse tem documentação da comunidadade: 
>   - https://www.conventionalcommits.org/en/v1.0.0/
>   - https://conventional-branch.github.io/

---

## 🌐 Endpoints Principais

### Criar URL
```
Metodo: POST 
End-point: /api/urls

# Request:
{
  "url": "https://www.google.com"
}

# Response:
{
  "id": 1,
  "code": "aZ91xQ",
  "short-url": "http://localhost:8080/aZ91xQ"
}
```

---

## 📚 Documentação Oficial
- Spring Boot: https://spring.io/projects/spring-boot
- Java 21: https://docs.oracle.com/en/java/javase/21/
- Docker: https://docs.docker.com/
