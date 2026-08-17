Markdown
# 🚁 DroneCrud

Sistema desenvolvido em **ASP.NET Core MVC** utilizando a linguagem **C#** e o padrão arquitetural **Model-View-Controller (MVC)**.

O projeto tem como objetivo demonstrar a implementação de um sistema CRUD (Create, Read, Update e Delete) para gerenciamento de dados de Drones, utilizando boas práticas de desenvolvimento, persistência de dados com Entity Framework Core e interface responsiva, moderna e customizada com Bootstrap e CSS.

---

## 📋 Tecnologias Utilizadas

- C#
- .NET 8 (ou versão atual utilizada)
- ASP.NET Core MVC
- SQL Server
- Entity Framework Core
- Bootstrap 5
- CSS Customizado (Dashboard UI)
- jQuery

---

## 📦 Pacotes Utilizados

O projeto utiliza os seguintes pacotes do Entity Framework Core:

- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.EntityFrameworkCore.Tools
- Microsoft.EntityFrameworkCore.Design
- Microsoft.VisualStudio.Web.CodeGeneration.Design

---

## 🗄 Banco de Dados

O banco de dados foi desenvolvido utilizando o **SQL Server**.

A criação da estrutura do banco foi realizada através da abordagem **Code First**, utilizando **Migrations** do Entity Framework Core.

---

## 🚀 Funcionalidades

- Cadastro de Drones (Modelo, Preço, Hélices, Data de Cadastro)
- Alteração de registros existentes
- Exclusão segura de registros
- Consulta e listagem de dados
- Interface responsiva com cards e botões customizados

---

## 🎨 Interface

A interface foi desenvolvida focando em uma experiência de usuário (UX) limpa e moderna, utilizando:

- Bootstrap 5
- Razor Views
- CSS Customizado (Efeitos de hover, sombras, paleta de cores baseada em Indigo e Orange)
- jQuery

---

# 📷 Telas do Sistema

## Tela Inicial

![Tela Inicial](imagens/tela-inicial.png)

---

## Lista de Drones

![Lista de Drones](imagens/drones-index.png)

---

# ▶️ Como Executar o Projeto

## Clone o repositório

```bash
[https://github.com/seu-usuario/DroneCrud.git](https://github.com/seu-usuario/DroneCrud.git)
(Lembre-se de substituir o link acima pelo link real do seu repositório no GitHub)

Abra a solução
Abra o arquivo .sln do projeto utilizando o Visual Studio 2022.

Configure a conexão
Edite o arquivo:

JSON
appsettings.json
Configure a ConnectionStrings para apontar para a sua instância local do SQL Server:

JSON
"ConnectionStrings": {
  "conexao": "Server=SEU_SERVIDOR\\SQLEXPRESS; Database=DbDrone; User Id=sa; password=sua_senha; TrustServerCertificate=True"
}
Execute as Migrations
No Console do Gerenciador de Pacotes (Package Manager Console) execute:

PowerShell
Update-Database
Ou utilize o .NET CLI no terminal:

Bash
dotnet ef database update
Execute o projeto
Pressione F5 ou clique em Iniciar (Run) no Visual Studio para rodar a aplicação no seu navegador.

📂 Estrutura do Projeto
Plaintext
DroneCrud
│
├── Controllers
│   ├── HomeController.cs
│   └── DroneController.cs
├── Models
│   ├── Drone.cs
│   └── DroneContext.cs
├── Views
│   ├── Drone
│   ├── Home
│   └── Shared
├── Migrations
├── wwwroot
│   ├── css
│   │   └── site.css
│   └── js
└── Program.cs
💻 Desenvolvido com
ASP.NET Core MVC

C#

SQL Server

Entity Framework Core

Bootstrap

👨‍💻 Autores
Desenvolvedor
Gustavo Chagas Cruz Albuquerque (Substitua pelo seu nome se necessário)

Professor
Wallace Oliveira dos Santos
