# MinhaPrimeiraApi

API REST desenvolvida em C# com ASP.NET Core para gerenciamento de usuários. O projeto foi desenvolvido como parte dos meus estudos em desenvolvimento backend, com o objetivo de aplicar conceitos de arquitetura em camadas, organização de código, persistência de dados e testes automatizados.

## Sobre o projeto

A API permite realizar operações de cadastro, consulta, atualização e exclusão de usuários (CRUD).

Durante o desenvolvimento, procurei separar as responsabilidades de cada camada e aplicar conceitos que são utilizados no desenvolvimento de aplicações backend.

## Tecnologias utilizadas

- **C#** – Linguagem utilizada no desenvolvimento.
- **ASP.NET Core (.NET 10)** – Construção da API REST.
- **Entity Framework Core** – Mapeamento objeto-relacional e acesso ao banco de dados.
- **SQL Server** – Banco de dados utilizado na aplicação.
- **FluentValidation** – Validação dos dados recebidos pela API.
- **Swagger / OpenAPI** – Documentação e testes dos endpoints.
- **xUnit** – Framework utilizado nos testes automatizados.
- **SQLite** – Banco de dados em memória utilizado nos testes de integração.

## Funcionalidades

- Cadastro de usuários.
- Listagem de usuários.
- Busca de usuário por ID.
- Atualização de dados de usuários.
- Exclusão de usuários.
- Validação dos dados recebidos nas requisições.
- Verificação de e-mails duplicados.
- Tratamento global de exceções.

## Endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/usuario` | Lista todos os usuários. |
| GET | `/api/usuario/{id}` | Busca um usuário pelo ID. |
| POST | `/api/usuario` | Cadastra um novo usuário. |
| PUT | `/api/usuario/{id}` | Atualiza os dados de um usuário. |
| DELETE | `/api/usuario/{id}` | Remove um usuário. |

## Organização do projeto

O projeto utiliza uma arquitetura em camadas para separar as responsabilidades e facilitar a manutenção do código.

- **Controllers:** recebem as requisições HTTP e encaminham as operações para a camada de serviço.
- **Services:** concentram as regras de negócio da aplicação.
- **Repositories:** responsáveis pelo acesso e persistência dos dados.
- **Interfaces:** definem contratos para abstração das dependências.
- **Models:** representam as entidades da aplicação.
- **DTOs:** definem os dados utilizados na comunicação entre cliente e API.
- **Mappers:** realizam a conversão entre entidades e DTOs.
- **Validators:** concentram as regras de validação das requisições.
- **Middlewares:** realizam o tratamento global de exceções.

A aplicação também utiliza injeção de dependência para gerenciar os serviços e repositórios.

## Testes de integração

O projeto possui testes de integração desenvolvidos com xUnit e WebApplicationFactory.

Para os testes, foi utilizado SQLite em memória no lugar do SQL Server, permitindo executar os cenários sem depender de uma instância externa do banco de dados.

Os testes verificam o comportamento dos endpoints, incluindo operações CRUD, validações e respostas HTTP.

Também foram implementados cenários para verificar o tratamento de exceções durante a execução da API.

Para executar os testes:

```bash
dotnet test
```

## Como executar o projeto

### Pré-requisitos

- .NET 10 SDK
- SQL Server
- Git

### 1. Clone o repositório

```bash
git clone https://github.com/byteaugusto/crud-usuarios-api.git
```

### 2. Acesse a pasta do projeto

```bash
cd MinhaPrimeiraApi
```

### 3. Configure a conexão com o banco de dados

Configure a connection string `DefaultConnection` no arquivo `appsettings.json`, apontando para sua instância local do SQL Server.

### 4. Execute as migrations

```bash
dotnet ef database update
```

### 5. Execute a aplicação

```bash
dotnet run
```

Também é possível utilizar o Hot Reload durante o desenvolvimento:

```bash
dotnet watch run
```

### 6. Acesse o Swagger

Após iniciar a aplicação, acesse o endereço disponibilizado no terminal. Por padrão, o Swagger pode ser acessado em:

```text
https://localhost:7245/swagger/index.html
```

A porta pode variar de acordo com a configuração local.

## Preview da API

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1f31a0b4-23e6-418f-8f48-10fdaac9f8a0" />

## Objetivo

Este projeto representa uma etapa importante do meu aprendizado em C# e desenvolvimento backend.

Além de implementar operações CRUD, busquei entender como estruturar uma API, separar responsabilidades, trabalhar com persistência de dados e testar o comportamento da aplicação.

O desenvolvimento continua sendo utilizado como forma de praticar e aprofundar meus conhecimentos em .NET.

## Autor

**Matheus Augusto**

Desenvolvedor C#/.NET em evolução.

GitHub: [@byteaugusto](https://github.com/byteaugusto)
