# CleanArchMvc

Aplicação web de catálogo de produtos e categorias em ASP.NET Core MVC, criada para estudar Clean Architecture.

## Funcionalidades

- Cadastro, edição, consulta e exclusão de produtos e categorias
- Validação das regras de negócio nas entidades de domínio
- Dados iniciais de produtos e categorias criados pelas migrations

## Arquitetura

| Projeto | Responsabilidade |
| --- | --- |
| `CleanArchMvc.Domain` | Entidades, validações e contratos dos repositórios |
| `CleanArchMvc.Application` | Serviços, DTOs, mapeamentos e casos de uso |
| `CleanArchMvc.Infra.Data` | Entity Framework Core, repositórios, migrations e Identity |
| `CleanArchMvc.Infra.IoC` | Registro das dependências |
| `CleanArchMvc.WebUI` | Controllers, views e configuração da aplicação |
| `CleanArchMvc.Domain.Tests` | Testes de unidade do domínio |

## Tecnologias

C#, .NET 5, ASP.NET Core MVC, Entity Framework Core, SQL Server, AutoMapper, xUnit, FluentAssertions e Docker.

## Como executar

Pré-requisitos: SDK do .NET com o runtime do .NET 5, Docker e a ferramenta `dotnet-ef`.

1. Clone o repositório:

   ```bash
   git clone https://github.com/pablokz1/CleanArchMvc.git
   cd CleanArchMvc
   ```

2. Suba o SQL Server:

   ```bash
   docker compose up -d
   ```

3. Confira se a senha em `CleanArchMvc.WebUI/appsettings.json` é a mesma do `docker-compose.yml` e crie o banco:

   ```bash
   dotnet ef database update --project CleanArchMvc.Infra.Data --startup-project CleanArchMvc.WebUI
   ```

4. Inicie a aplicação e acesse https://localhost:5001:

   ```bash
   dotnet run --project CleanArchMvc.WebUI
   ```

## Testes

```bash
dotnet test
```

Para rodar em uma versão mais nova do .NET, sem o runtime do .NET 5, defina a variável de ambiente `DOTNET_ROLL_FORWARD=Major`.

## Em andamento

- **Autenticação:** o ASP.NET Core Identity está configurado, mas faltam as telas de login e cadastro.
- **CQRS com MediatR:** os comandos, consultas e handlers de produtos existem, mas ainda não estão ligados aos serviços.
