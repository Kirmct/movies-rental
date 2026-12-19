
# Locadora de Dvds

[![CI](https://github.com/Kirmct/movies-rental/actions/workflows/ci.yml/badge.svg)](https://github.com/Kirmct/movies-rental/actions/workflows/ci.yml)

Projeto consiste na implementação do backend de uma locadora de Dvds. Foi utilizado mensageria com RabbitMQ para comunicação entre Apis, C# e .NET, bancos de dados relacionais e não relacionais, além de cacheamento e padrões e projeto para melhor arquitetura da solução.


## Funcionalidades

- CRUD de Diretores
- CRUD de Dvds
- Aluguel e Devolução de Dvds


## Stack utilizada


**Back-end:** C# e .NET 8, RabbitMQ, SQL Server, MongoDB, Redis (Cache).

**Patterns:** DDD, CQRS, Clean Arch, Clean Code.


## Aprendizados

Com este projeto pude me aprofundar e conhecer mais sobre mensagerias, como trabalhar com filas e usar múltiplos bancos de dados em uma aplicação. Além de estruturar de maneira eficiente e organizada a arquitetura do projeto.

## Configuração

A senha do SQL Server não fica no repositório: o `appsettings.json` usa o marcador `YOUR_PASSWORD`. Defina a connection string real com uma variável de ambiente antes de rodar a API:

```bash
export ConnectionStrings__SqlConnection="Server=localhost,1433;Database=MoviesRentalDb;User Id=sa;Password=<sua senha>;TrustServerCertificate=true"
```

