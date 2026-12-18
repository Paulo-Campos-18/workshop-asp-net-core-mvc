# SalesWebMvc — Workshop ASP.NET Core MVC

> **Projeto de curso:** este repositório foi desenvolvido acompanhando um workshop/curso de ASP.NET Core MVC, como forma de estudo. Não é um produto autoral nem um sistema em produção — ele registra o que pratiquei e aprendi ao longo do curso.

## Sobre o sistema

Aplicação web de **gestão de vendas** com:

- Cadastro de **departamentos** e **vendedores** (CRUD completo);
- Registro de **registros de vendas** vinculados aos vendedores;
- **Busca de vendas** por período e agrupamento por departamento;
- Tratamento de erros e validações de formulário.

## Stack

- **C#** e **ASP.NET Core MVC**
- **Entity Framework Core** (migrations e seeding)
- **MySQL**
- **HTML/CSS** (Razor Views e Bootstrap)

## Como rodar

Pré-requisitos: SDK do .NET e MySQL instalados.

1. Clone o repositório e entre na pasta do projeto:

   ```bash
   git clone https://github.com/Paulo-Campos-18/workshop-asp-net-core-mvc.git
   cd workshop-asp-net-core-mvc/SalesWebMvc
   ```

2. Configure a connection string `SalesWebMvcContext` em `appsettings.json`, substituindo `SUA_SENHA` pela senha do seu MySQL local — ou, melhor, defina-a fora do código, por variável de ambiente:

   ```bash
   # Linux/macOS
   export ConnectionStrings__SalesWebMvcContext="server=localhost;userid=root;password=SUA_SENHA;database=saleswebmvcappdb"
   ```

   Nunca versione senha real no repositório.

3. Aplique as migrations e execute:

   ```bash
   dotnet ef database update
   dotnet run
   ```

4. Acesse o endereço exibido no terminal (por exemplo, `https://localhost:5001`).

## O que aprendi

- Estrutura de uma aplicação **MVC** no ASP.NET Core (controllers, views Razor, models e view models);
- **Entity Framework Core**: DbContext, migrations, relacionamentos e consultas com LINQ;
- Injeção de dependência e camada de **serviços**;
- Validações, tratamento de exceções e mensagens de erro amigáveis;
- Buscas com filtros e agrupamentos sobre registros de vendas.
