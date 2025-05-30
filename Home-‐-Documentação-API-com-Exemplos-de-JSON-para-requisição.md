# Documentação da API 

---

## Visão Geral

Esta API permite o gerenciamento dos seguintes recursos:

- **Categoria**  
- **Cliente**  
- **Ingrediente**  
- **Pedido**  
- **Produto**

Os endpoints suportam os métodos HTTP padrões: **GET**, **POST**, **PUT** e **DELETE**, conforme aplicável (está descrito logo abaixo os métodos disponiveis para cada um).

---

## Produto

### Descrição
Permite criar, alterar, consultar e deletar produtos do sistema. Produtos são classificados em categorias e podem conter ingredientes, caso forem Lanches, para as demais categorias os Ingredientes enviados no BODY são ignorados na inclusão e alteração.

### Endpoints principais

| Método | Endpoint                  | Descrição                       |
|--------|---------------------------|--------------------------------|
| GET    | /api/produto/{id}         | Obtém um produto pelo Id        |
| POST   | /api/produto/criar        | Cria um novo produto            |
| PUT    | /api/produto/alterar/{id} | Atualiza um produto existente   |
| DELETE | /api/produto/{id}         | Deleta um produto               |

---

### Criação e Alteração de Produto

Para **criar** ou **alterar** um produto, envie o corpo da requisição (JSON) conforme o tipo da categoria.

---

#### Produtos das Categorias:  
- Acompanhamento  
- Bebida  
- Sobremesa  

(CategoriaId terminando em 02, 03 e 04)

Exemplo de JSON para criação/alteração:

```json
{
  "nome": "Batata com Cheddar",
  "preco": 49.99,
  "categoriaId": "00000000-0000-0000-0000-000000000002",
  "descricao": "Batata Grande com Cheddar"
}
```

**Observação:**
A lista de ingredientes pode ser enviada, mas não terá efeito para essas categorias, pois somente produtos do tipo Lanche tem ingredientes mutáveis.

#### Produtos da Categoria: Lanche
(CategoriaId terminando em 01)

Exemplo de JSON para criação/alteração:

```json
{
  "nome": "Big Mac com Molho Tasty",
  "preco": 69.99,
  "categoriaId": "00000000-0000-0000-0000-000000000001",
  "descricao": "Lanche Big Mac Tasty - Grande com 2 Hambúrgueres",
  "ingredientes": [
    {
      "id":"10000000-0000-0000-0000-000000000011",
      "quantidade": 3
    },
    {
      "id":"10000000-0000-0000-0000-000000000014",
      "quantidade": 2
    },
    {
      "id":"10000000-0000-0000-0000-000000000020",
      "quantidade": 1
    },
    {
      "id":"10000000-0000-0000-0000-000000000022",
      "quantidade": 10
    }
  ]
}
``` 
**Observação:**
Para produtos da categoria Lanche, a lista de ingredientes é obrigatória.

## Categoria

### Descrição

Gerencia as categorias dos produtos, como Lanche, Bebida, Acompanhamento, etc.

#### Endpoints
 
|Método | Endpoint | Descrição|
|-------|----------|----------|
|GET | /api/categoria | Lista todas as categorias|
|GET | /api/categoria/{id} | Obtém uma categoria pelo Id|
 
## Cliente

### Descrição 

Gerencia os clientes do sistema.

#### Endpoints
 
|Método | Endpoint | Descrição|
|-- | -- | --|
|GET | /api/cliente/{cpf} | Obtém um cliente pelo CPF|
|POST | /api/cliente/criar | Cria um novo cliente|
|PUT | /api/cliente/alterar/{id} | Atualiza um cliente|
 
Exemplo JSON para criação/alteração

```json
{
  "nome": "Alexandre Silva",
  "email": "alexandre@example.com"
}
```
## Ingrediente

### Descrição 

Gerencia ingredientes que podem ser adicionados aos produtos do tipo Lanche.

#### Endpoints

|Método | Endpoint | Descrição|
|-- | -- | --|
|GET | /api/ingrediente | Lista todos os ingredientes|
|GET | /api/ingrediente/{id} | Obtém um ingrediente pelo Id|
|POST | /api/ingrediente/criar | Cria um novo ingrediente|
|PUT | /api/ingrediente/alterar/{id} | Atualiza um ingrediente|
 
Exemplo JSON para criação/alteração

```json
{
  "nome": "Queijo Cheddar",
  "descricao": "Queijo cheddar saboroso"
}
``` 

## Pedido

### Descrição 

Gerencia os pedidos feitos pelos clientes.

#### Endpoints

|Método | Endpoint | Descrição |
|-- | -- | -- |
|GET | /api/pedido/{id} | Obtém um pedido pelo Id |
|POST | /api/pedido | Cria um novo pedido |
|PATCH | /api/pedido/finalizar/{id} | finalizar um pedido |
|PATCH | /api/pedido/alterarStatus/{id} | alterar o status de um pedido |

Exemplo JSON para criação

```json
{
  "itens": [
    {
      "id": "308a21a8-9ca8-479a-9e08-08fff1d87632",
      "quantidade": 2,
      "ingredientes": [
      {
        "quantidade": 11,
        "id": "10000000-0000-0000-0000-000000000011"
      },
      {
        "quantidade": 11,
        "id": "10000000-0000-0000-0000-000000000014"
      },
      {
        "quantidade": 11,
        "id": "10000000-0000-0000-0000-000000000020"
      },
      {
        "quantidade": 11,
        "id": "10000000-0000-0000-0000-000000000022"
      }
    ]
    },
    {
      "id": "2721c718-5b38-42c1-a540-35d46e38b8fb",
      "quantidade": 2  
    }
  ],
  "clientId": "cee89b37-2d2c-4168-bb8d-7cd2c7620ca5"
}
```

 
 


