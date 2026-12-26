<h1 align="center">🛒 E-commerce API</h1>

<p align="center">
  API REST para o catálogo de um e-commerce, com autenticação JWT e controle de acesso por perfil.
</p>

<p align="center">
  <img alt=".NET 6" src="https://img.shields.io/badge/.NET-6-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img alt="C#" src="https://img.shields.io/badge/C%23-10-239120?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img alt="JWT" src="https://img.shields.io/badge/auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white"/>
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16A34A?style=for-the-badge"/>
</p>

---

## 📖 Sobre

API que expõe o catálogo de produtos de uma loja virtual: **produtos**, **categorias** e **informações complementares de produto**. O acesso é autenticado com JWT, e as operações de escrita são restritas a administradores.

## ✨ Funcionalidades

- 📦 **Produtos:** CRUD completo com SKU validado, tamanho, cor, gênero, preço, status e estoque
- 🗂️ **Categorias:** CRUD completo, com os produtos relacionados
- ℹ️ **Detalhes de produto:** data de inclusão, disponibilidade em fábrica e responsável pelo cadastro
- 🔐 **Autenticação e autorização:** registro e login com ASP.NET Core Identity, token JWT e perfis `Admin` e `User`
- 📄 **Paginação** nas listagens
- 🧯 **Tratamento global de exceções** com resposta de erro padronizada
- 🌐 **Política de CORS** restrita às origens configuradas

## 📡 Endpoints

### Autenticação

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/auth/user/register` | Registra um usuário |
| `POST` | `/api/auth/user/login` | Autentica e retorna o token JWT |

### Produtos

| Método | Rota | Descrição | Perfil |
|---|---|---|---|
| `GET` | `/api/Product` | Lista os produtos (paginado) | User |
| `GET` | `/api/Product/{id}` | Consulta um produto | User |
| `POST` | `/api/Product` | Cadastra um produto | Admin |
| `PUT` | `/api/Product/{id}` | Atualiza um produto | Admin |
| `DELETE` | `/api/Product/{id}` | Remove um produto | Admin |

### Categorias

| Método | Rota | Descrição | Perfil |
|---|---|---|---|
| `GET` | `/api/Category` | Lista as categorias | User |
| `GET` | `/api/Category/{id}` | Consulta uma categoria | User |
| `POST` | `/api/Category` | Cadastra uma categoria | Admin |
| `PUT` | `/api/Category/{id}` | Atualiza uma categoria | Admin |
| `DELETE` | `/api/Category/{id}` | Remove uma categoria | Admin |

### Detalhes de produto

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/AboutProduct` | Lista os detalhes de todos os produtos |
| `GET` | `/api/AboutProduct/{id}` | Consulta um registro de detalhe |
| `GET` | `/api/AboutProduct/product/{id}` | Consulta os detalhes de um produto |

Os exemplos de requisição e resposta ficam disponíveis no Swagger ao executar a API. Para autenticar no Swagger, use **Authorize** e informe `Bearer <token>`.

## 🏗️ Estrutura

```text
MinhaApi/
├── Controllers/   Endpoints da API
├── Models/        Entidades do catálogo
├── DTOs/          Contratos de entrada e saída e mapeamentos
├── Repository/    Repositórios e Unit of Work
├── Data/          DbContext e mapeamentos do EF Core
├── Pagination/    Parâmetros e lista paginada
├── Validations/   Validações customizadas (SKU)
└── Extensions/    Middleware de tratamento de exceções
```

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| Linguagem e runtime | C# · .NET 6 |
| API | ASP.NET Core · Swagger |
| Segurança | ASP.NET Core Identity · JWT Bearer |
| Persistência | Entity Framework Core · MySQL (Pomelo) |
| Padrões | Repository · Unit of Work · DTO |

## 🚀 Como executar

**Pré-requisitos:** .NET 6 SDK e MySQL.

```bash
# 1. Clone o repositório
git clone https://github.com/tallesvini/ecommerce-api.git
cd ecommerce-api/MinhaApi

# 2. Configure a conexão e a chave JWT
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=ecommerce;Uid=<usuario>;Pwd=<senha>"
dotnet user-secrets set "Jwt:Key" "<chave-com-pelo-menos-32-caracteres>"

# 3. Aplique as migrations
dotnet ef database update

# 4. Execute a API
dotnet run
```

> 🔒 Não versione credenciais nem a chave JWT. Use `dotnet user-secrets` ou variáveis de ambiente.

## 🗺️ Próximos passos

- [ ] Testes unitários e de integração
- [ ] Separar o projeto em camadas (domínio, aplicação e infraestrutura)
- [ ] Atualizar para a versão LTS mais recente do .NET
- [ ] Docker Compose com a API e o banco

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE).

## 👤 Autor

**Talles Vinicius** · [GitHub](https://github.com/tallesvini) · [LinkedIn](https://www.linkedin.com/in/tallesvinicius/)
