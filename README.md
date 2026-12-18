# APICatalogo

API REST para catálogo de produtos e categorias, desenvolvida em ASP.NET Core durante o curso da Udemy do Macoratti.

## Recursos

- CRUD de produtos e categorias
- Produtos por categoria
- Paginação e filtro por nome ou faixa de preço
- Cadastro e autenticação de usuários com ASP.NET Core Identity
- Autorização por roles e políticas JWT
- Refresh tokens
- Mapeamento de DTOs com AutoMapper
- Repositórios com Unit of Work
- Documentação interativa com Swagger
- Tratamento centralizado de exceções e logging personalizado
- Suporte a CORS e JSON Patch

## Tecnologias

- .NET 8 / ASP.NET Core Web API
- Entity Framework Core 8
- Pomelo.EntityFrameworkCore.MySql
- ASP.NET Core Identity
- JWT Bearer Authentication
- AutoMapper
- Swagger / Swashbuckle
- X.PagedList
- MySQL

## Estrutura do projeto

```text
APICatalogo/
├── Context/           # DbContext do Entity Framework
├── Controllers/       # Endpoints da API
├── DTOs/              # Objetos de entrada e saída
├── Extensions/        # Extensões da aplicação
├── Filters/           # Filtros de ações e exceções
├── Logging/           # Logging personalizado
├── Migrations/        # Migrações do banco de dados
├── Models/            # Entidades e modelos de domínio
├── Pagination/        # Parâmetros de paginação e filtros
├── Properties/        # Configuração de inicialização
├── Repositories/      # Repositórios e Unit of Work
├── Services/          # Serviços de aplicação e tokens
└── Validation/        # Regras de validação
```

## Pré-requisitos

- [.NET SDK 8.0](https://dotnet.microsoft.com/download)
- MySQL 8 ou compatível
- EF Core CLI opcional:

```bash
dotnet tool install --global dotnet-ef
```

## Configuração

### 1. Clone o projeto

```bash
git clone https://github.com/joaopedrodevl/APICatalogo.git
cd APICatalogo
```

### 2. Configure o banco de dados

Atualize `ConnectionStrings:DefaultConnection` no `appsettings.json` ou use variáveis de ambiente:

```bash
export ConnectionStrings__DefaultConnection="Server=localhost;Database=ApiCatalogoDB;Uid=SEU_USUARIO;Pwd=SUA_SENHA"
```

No Windows PowerShell:

```powershell
$env:ConnectionStrings__DefaultConnection="Server=localhost;Database=ApiCatalogoDB;Uid=SEU_USUARIO;Pwd=SUA_SENHA"
```

### 3. Configure o JWT

O projeto usa as configurações `JWT:SecretKey`, `JWT:ValidIssuer`, `JWT:ValidAudience`, `JWT:TokenValidityInMinutes` e `JWT:RefreshTokenValidityInMinutes`. Para desenvolvimento, prefira o gerenciador de secrets:

```bash
dotnet user-secrets init
dotnet user-secrets set "JWT:SecretKey" "GERE_UMA_CHAVE_LONGA_E_SECRETA"
dotnet user-secrets set "JWT:ValidIssuer" "https://localhost:7200"
dotnet user-secrets set "JWT:ValidAudience" "https://localhost:7200"
```

Não utilize credenciais reais ou chaves JWT em arquivos versionados.

### 4. Crie o banco de dados

```bash
dotnet ef database update
```

### 5. Execute a API

```bash
dotnet run
```

As URLs padrão estão definidas em `Properties/launchSettings.json`:

- HTTP: `http://localhost:5240`
- HTTPS: `https://localhost:7200`
- Swagger: `https://localhost:7200/swagger`

## Autenticação

### Fluxo básico

1. Cadastre um usuário em `POST /Auth/register`.
2. Entre em `POST /Auth/login` com `UserName` e `Password`.
3. Use o token retornado no cabeçalho das rotas protegidas:

```http
Authorization: Bearer SEU_TOKEN
```

4. Renove o token em `POST /Auth/refresh-token`.
5. Revogue o refresh token em `POST /Auth/revoke/{username}`.

> **Atenção:** as opções de autenticação são registradas em `Program.cs`, mas `app.UseAuthentication()` está comentado. Para proteger endpoints por JWT em execução, descomente essa linha antes de iniciar a autenticação.

## Principais endpoints

### Autenticação

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/Auth/register` | Cadastra um usuário |
| `POST` | `/Auth/login` | Gera access token e refresh token |
| `POST` | `/Auth/refresh-token` | Renova os tokens |
| `POST` | `/Auth/revoke/{username}` | Revoga o refresh token |
| `POST` | `/Auth/CreateRole` | Cria uma role; requer `SuperAdminOnly` |
| `POST` | `/Auth/AddUserToRole` | Vincula usuário a uma role; requer `SuperAdminOnly` |

### Categorias

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/Categorias` | Lista categorias; requer autenticação |
| `GET` | `/Categorias/{id}` | Busca uma categoria |
| `GET` | `/Categorias/pagination` | Lista categorias paginadas |
| `GET` | `/Categorias/filter/nome/pagination` | Filtra categorias por nome com paginação |
| `POST` | `/Categorias` | Cria uma categoria |
| `PUT` | `/Categorias/{id}` | Atualiza uma categoria |
| `DELETE` | `/Categorias/{id}` | Remove uma categoria; requer role `Admin` |

### Produtos

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/Produtos` | Lista produtos; requer policy `UserOnly` |
| `GET` | `/Produtos/{id}` | Busca um produto |
| `GET` | `/Produtos/produtos/{id}` | Lista produtos de uma categoria |
| `GET` | `/Produtos/pagination` | Lista produtos paginados |
| `GET` | `/Produtos/filter/preco/pagination` | Filtra produtos por preço com paginação |
| `POST` | `/Produtos` | Cria um produto |
| `PUT` | `/Produtos/{id}` | Atualiza um produto |
| `PATCH` | `/Produtos/{id}/UpdatePartial` | Atualiza parcialmente um produto |
| `DELETE` | `/Produtos/{id}` | Remove um produto |

Consulte `/swagger` para visualizar modelos, parâmetros e respostas completas de todos os endpoints.

## Paginação

Os endpoints paginados enviam os metadados no cabeçalho `X-Pagination`:

```json
{
  "Count": 10,
  "PageSize": 10,
  "PageCount": 1,
  "TotalItemCount": 10,
  "HasNextPage": false,
  "HasPreviousPage": false
}
```

Os parâmetros variam entre `CategoriasParameters`, `CategoriasFiltroNome`, `ProdutosParameters` e `ProdutosFiltroPreco`.

## Build e verificação

```bash
dotnet restore
dotnet build
dotnet run
```

## Licença

Projeto educacional. Nenhuma licença foi definida no repositório.
