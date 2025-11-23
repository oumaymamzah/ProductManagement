# Product Management API - Clean Architecture

## 📋 Description
API REST de gestion de produits développée avec ASP.NET Core 8.0 suivant les principes de Clean Architecture.

## 🏗️ Architecture
- **Domain Layer** : Entités et règles métier
- **Application Layer** : DTOs, Interfaces, Services
- **Infrastructure Layer** : DbContext, Repositories, EF Core
- **Presentation Layer** : API Controllers, Endpoints

## 🛠️ Technologies
- ASP.NET Core 8.0
- Entity Framework Core 8.0
- SQL Server
- Swagger/OpenAPI

## 📦 Installation

### Prérequis
- .NET 8.0 SDK
- SQL Server ou SQL Server LocalDB
- Visual Studio 2022

### Étapes
1. Cloner le repository
```bash
git clone https://github.com/TonNom/ProductManagement.git
```

2. Restaurer les packages
```bash
dotnet restore
```

3. Configurer la chaîne de connexion dans `ProductsAPI/appsettings.json`

4. Créer la base de données
```bash
cd InfrastructureLayer
dotnet ef database update --startup-project ../ProductsAPI/ProductsAPI.csproj
```

5. Lancer l'application
```bash
dotnet run --project ProductsAPI
```

## 🚀 Utilisation
L'API sera disponible sur `https://localhost:7xxx`

Swagger UI : `https://localhost:7xxx/swagger`

## 📡 Endpoints
- `GET /api/Product` - Récupérer tous les produits
- `GET /api/Product/{id}` - Récupérer un produit par ID
- `POST /api/Product` - Créer un nouveau produit
- `PUT /api/Product/{id}` - Mettre à jour un produit
- `DELETE /api/Product/{id}` - Supprimer un produit

