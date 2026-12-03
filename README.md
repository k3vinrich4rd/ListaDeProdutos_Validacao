# Lista de Produtos com validação
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- `ExceptionHandlerProdutos` com `@ExceptionHandler` e `ResponseEntity` para respostas de erro
- Validação das entradas de produto no controller
- Mesma arquitetura em camadas da lista de produtos original

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Data JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `postgres` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/example/listaDeProdutosValidacoes/exception/ExceptionHandlerProdutos.java`](src/main/java/com/example/listaDeProdutosValidacoes/exception/ExceptionHandlerProdutos.java) — tratamento de exceções
- [`src/main/java/com/example/listaDeProdutosValidacoes/controller/ProdutosController.java`](src/main/java/com/example/listaDeProdutosValidacoes/controller/ProdutosController.java) — endpoints
- [`src/main/java/com/example/listaDeProdutosValidacoes/model/ProdutosModel.java`](src/main/java/com/example/listaDeProdutosValidacoes/model/ProdutosModel.java) — entidade

## O que eu faria diferente hoje
- Centralizar erros com `@RestControllerAdvice` e um formato de resposta de erro padrão.
- Cobrir com testes JUnit 5 + Mockito (e Testcontainers para o banco), em vez de testar só chamando a API na mão.
