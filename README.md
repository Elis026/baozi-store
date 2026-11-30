# Baozi Store – API REST

Trabalho da disciplina **Desenvolvimento Web Back-End** (UNINTER).
Aluna: Elis Oliveira Souza – RU 5234424

API REST de uma pequena loja de pão chinês (baozi) para controlar **clientes**, **produtos** e **pedidos**.

## Tecnologias
- Java 17
- Spring Boot 3 (Spring Web + Spring Data JPA)
- Banco relacional H2 (arquivo em `./data`)
- Maven
- Postman (testes)

## Estrutura (padrão MVC do Spring)
```
src/main/java/com/baozistore
├── BaoziStoreApplication.java
├── model/        Cliente, Produto, Pedido (entidades JPA)
├── repository/   ClienteRepository, ProdutoRepository, PedidoRepository
└── controller/   ClienteController, ProdutoController, PedidoController
```

## Como executar
1. Abra o projeto no IntelliJ IDEA ou Eclipse (projeto Maven).
2. Execute a classe `BaoziStoreApplication`.
3. A API sobe em `http://localhost:8080`.
4. Console do banco: `http://localhost:8080/h2-console`
   - JDBC URL: `jdbc:h2:file:./data/baozistore`
   - Usuário: `sa` – Senha: `senha123`

## Endpoints
| Método | Rota | Descrição |
|---|---|---|
| POST | /clientes | Cria um cliente |
| GET | /clientes | Lista todos os clientes |
| GET | /clientes/{id} | Consulta um cliente por ID |
| PUT | /clientes/{id} | Atualiza um cliente (opcional) |
| DELETE | /clientes/{id} | Apaga um cliente |
| POST | /produtos | Cria um produto |
| GET | /produtos | Lista todos os produtos |
| GET | /produtos/{id} | Consulta um produto por ID |
| PUT | /produtos/{id} | Atualiza um produto (opcional) |
| DELETE | /produtos/{id} | Apaga um produto |
| POST | /pedidos | Cria um pedido |
| GET | /pedidos | Lista todos os pedidos |
| GET | /pedidos/{id} | Consulta um pedido por ID |
| PUT | /pedidos/{id} | Atualiza um pedido (opcional) |
| DELETE | /pedidos/{id} | Apaga um pedido |

## Exemplos de JSON
Cliente:
```json
{ "nome": "Elis5234424", "clienteDesde": "2026-11-30" }
```
Produto:
```json
{ "nome": "Baozi Tradicional", "preco": 8.50, "estoque": true }
```
Pedido:
```json
{ "clienteId": 1, "produtoId": 1, "quantidade": 6 }
```

A coleção `BaoziStore.postman_collection.json` (na raiz do projeto) já traz todas as requisições prontas para importar no Postman.
