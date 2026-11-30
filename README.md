# API REST - Baozi Store

Projeto desenvolvido para a atividade prática da disciplina de Desenvolvimento Web Back-End (UNINTER).

**Aluno:** José Vitor Pereira Silva — RU: 5290644

## Tecnologias Utilizadas
- Java 17
- Spring Boot 3.3.5
- Spring Web (REST / MVC)
- Spring Data JPA
- Banco de Dados Relacional H2 (em memória)

## Estrutura do Projeto
- `com.baozistore.api.model`: Entidades JPA (`Cliente`, `Produto`, `Pedido`)
- `com.baozistore.api.repository`: Interfaces `JpaRepository`
- `com.baozistore.api.controller`: Endpoints REST (`POST`, `GET`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}`)

## Como Executar
```bash
mvn spring-boot:run
```
A API ficará disponível em `http://localhost:8080`.

## Endpoints Principais
- `/clientes`
- `/produtos`
- `/pedidos`
