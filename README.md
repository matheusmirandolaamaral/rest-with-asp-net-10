# REST API com ASP.NET Core (.NET 10)

API REST em C# e ASP.NET Core desenvolvida como **projeto de estudo**, acompanhando um curso de APIs com .NET. O foco é praticar a construção de uma API em camadas, com operações CRUD, versionamento de endpoints e documentação.

## O que o projeto faz

- CRUD de **pessoas** (`Person`) e **livros** (`Book`).
- Busca paginada e ordenada, e busca por nome.
- Versionamento de endpoints (V1 e V2 do controller de pessoas).
- Documentação dos endpoints com Swagger/OpenAPI e Scalar.

## Arquitetura

O código é separado em camadas, cada uma com interface e implementação:

```
Controller  ->  Service  ->  Repository  ->  Banco de dados
                  |
                 DTO / Converter (separam a API do modelo de domínio)
```

| Pasta | Responsabilidade |
|---|---|
| `Controllers/V1`, `Controllers/V2` | Recebem as requisições HTTP e devolvem as respostas |
| `Service` | Regras de negócio |
| `Repository` | Acesso aos dados |
| `Model` | Entidades |
| `Data/DTO` | Objetos de transferência de dados |
| `db/migrations` | Scripts SQL versionados |

## Endpoints de exemplo (Person V1)

| Verbo | Rota | Descrição |
|---|---|---|
| GET | `api/Person/v1/{sortDirection}/{pageSize}/{page}` | Lista paginada e ordenada, com filtro opcional por nome |
| GET | `api/Person/v1/{id}` | Busca uma pessoa pelo ID |
| POST | `api/Person/v1` | Cria uma pessoa |
| PUT | `api/Person/v1` | Atualiza uma pessoa |
| DELETE | `api/Person/v1/{id}` | Exclui uma pessoa |
| PATCH | `api/Person/v1/{id}` | Desabilita uma pessoa |

Os endpoints exigem autenticação por token (Bearer).

## Tecnologias

- C# e .NET 10
- ASP.NET Core Web API
- SQL Server
- Swagger/OpenAPI e Scalar
- Git e GitHub

## Como rodar

1. Instale o [.NET SDK 10](https://dotnet.microsoft.com/download) e tenha um SQL Server disponível.
2. Clone o repositório:
   ```bash
   git clone https://github.com/matheusmirandolaamaral/rest-with-asp-net-10.git
   cd rest-with-asp-net-10/RestWithAspNet10/RestWithAspNet10
   ```
3. Configure a connection string do SQL Server e os dados de token em `appsettings.json` (ou em variáveis de ambiente).
4. Execute:
   ```bash
   dotnet run
   ```
5. Abra a documentação dos endpoints no navegador (Swagger ou Scalar).

## Aprendizados e próximos passos

- Praticar a separação em camadas e o uso de interfaces.
- Aprofundar autenticação, testes automatizados e deploy.

## Autor

Matheus Mirandola Amaral · [LinkedIn](https://linkedin.com/in/matheusmirandola-298778381) · [GitHub](https://github.com/matheusmirandolaamaral)
