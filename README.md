# Skinet - E-Commerce Platform

A modern e-commerce application built with ASP.NET Core and Angular using Clean Architecture principles.

## 🚀 Features

### Core Functionality
- **Product Catalog**: Browse, search, filter, and paginate through products
- **User Authentication**: Complete user registration, login, and JWT authentication
- **Shopping Cart**: Redis-cached shopping basket functionality
- **Order Management**: Full order creation and management workflow
- **Payment Integration**: Payment processing capabilities
- **User Profile**: User address management and profile updates

### Technical Highlights
- **Clean Architecture**: Domain-driven design with separation of concerns
- **Specification Pattern**: Flexible query building with specifications
- **Caching Strategy**: Redis caching with custom cache attributes
- **Error Handling**: Global exception middleware
- **API Documentation**: Swagger/OpenAPI integration
- **Responsive Design**: Angular with Bootstrap 4

## 🏗️ Technology Stack

### Backend
- **Framework**: ASP.NET Core 3.1
- **Database**: SQLite (Development) / MySQL (Production)
- **Caching**: Redis
- **ORM**: Entity Framework Core
- **Authentication**: JWT Bearer Tokens
- **Mapping**: AutoMapper
- **API Documentation**: Swagger

### Frontend
- **Framework**: Angular 9
- **UI Library**: Bootstrap 4, NgBootstrap
- **State Management**: Angular Services
- **HTTP Client**: Angular HttpClient
- **Styling**: SCSS, Bootswatch themes

## 📁 Project Structure

```
Skinet3.1/
├── API/                    # Web API Layer
│   ├── Controllers/        # API Controllers
│   ├── Dtos/              # Data Transfer Objects
│   ├── Extensions/        # Extension Methods
│   ├── Helpers/           # Helper Classes
│   └── Middleware/        # Custom Middleware
├── Core/                  # Core Business Layer
│   ├── Entities/          # Domain Entities
│   ├── Interfaces/        # Interface Definitions
│   └── Specifications/    # Specification Pattern Implementation
├── Infrastructure/        # Infrastructure Layer
│   ├── Data/              # Data Access
│   ├── Identity/          # Identity & Authentication
│   └── Services/          # External Services
└── client/                # Angular Frontend Application
    └── src/app/
        ├── account/       # User Account Module
        ├── basket/        # Shopping Cart Module
        ├── checkout/      # Checkout Module
        ├── core/          # Core Services
        ├── home/          # Home Module
        ├── orders/        # Orders Module
        ├── shared/        # Shared Components
        └── shop/          # Shop Module
```

## 🚀 Quick Start

### Prerequisites
- .NET Core 3.1 SDK
- Node.js (v12+)
- Redis Server
- SQL Server/MySQL (for production)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Skinet3.1
   ```

2. **Start Redis Server**
   ```bash
   # Using Docker
   docker run -d -p 6379:6379 redis:alpine

   # Or install Redis locally
   ```

3. **Setup Backend**
   ```bash
   # Restore NuGet packages
   dotnet restore

   # Apply database migrations
   cd API
   dotnet ef database update -p ../Infrastructure -s .

   # Start the API server
   dotnet run
   ```
   API will be available at `https://localhost:5001`

4. **Setup Frontend**
   ```bash
   cd client

   # Install dependencies
   npm install

   # Start development server
   npm start
   ```
   Frontend will be available at `http://localhost:4200`

## 🔧 Development Commands

### Backend (.NET Core)
```bash
# Build the solution
dotnet build

# Run the API (from API directory)
cd API
dotnet run

# Create new database migration
dotnet ef migrations add <MigrationName> -p Infrastructure -s API

# Update database
dotnet ef database update -p Infrastructure -s API
```

### Frontend (Angular)
```bash
# Navigate to client directory
cd client

# Start development server
npm run start
# or
ng serve

# Build for production
npm run build
# or
ng build --prod

# Run tests
npm run test

# Run linting
npm run lint

# Run e2e tests
npm run e2e
```

## 🔌 API Endpoints

### Products
- `GET /api/products` - Get products with pagination and filtering
- `GET /api/products/{id}` - Get single product
- `GET /api/products/brands` - Get product brands
- `GET /api/products/types` - Get product types

### Authentication
- `POST /api/account/login` - User login
- `POST /api/account/register` - User registration
- `GET /api/account` - Get current user info
- `GET /api/account/address` - Get user address
- `PUT /api/account/address` - Update user address

### Basket
- `GET /api/basket` - Get basket
- `POST /api/basket` - Update basket
- `DELETE /api/basket` - Delete basket

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders` - Get user orders
- `GET /api/orders/{id}` - Get order details
- `GET /api/orders/deliveryMethods` - Get delivery methods

## 🔒 Authentication & Authorization

The application uses JWT Bearer tokens for authentication:
- Users receive JWT tokens upon registration/login
- Tokens are sent in the Authorization header for subsequent API requests
- Protected endpoints require valid JWT tokens

## 🗄️ Database Configuration

### Development Environment
- **Main Database**: SQLite (`skinet.db`)
- **Identity Database**: SQLite (`identity.db`)
- **Cache**: Redis (localhost:6379)

### Production Environment
- **Main Database**: MySQL
- **Identity Database**: MySQL
- **Cache**: Redis

Connection strings are configured in `appsettings.json`.

## 🎨 UI/UX Features

- **Responsive Design**: Mobile and desktop friendly
- **Bootstrap Theming**: Bootswatch theme integration
- **Loading Animations**: NGX-Spinner integration
- **Toast Notifications**: NGX-Toastr integration
- **Breadcrumb Navigation**: XNG-Breadcrumb integration

## 🧪 Testing

```bash
# Run Angular unit tests
cd client
npm run test

# Run end-to-end tests
npm run e2e
```

## 📝 Configuration

### API Configuration (appsettings.Development.json)
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data source=skinet.db",
    "IdentityConnection": "Data source=identity.db",
    "Redis": "localhost"
  },
  "Token": {
    "Key": "your-secret-key",
    "Issuer": "https://localhost:5001"
  }
}
```

### Angular Environment Configuration
Frontend configuration files are located in `client/src/environments/`

## 🤝 Contributing

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Troubleshooting

### Common Issues
1. **Redis Connection Error**: Ensure Redis server is running
2. **Database Error**: Run `dotnet ef database update` to create databases
3. **CORS Error**: Ensure API and client are running on correct ports

### Development Tips
- API runs on `https://localhost:5001` by default
- Client runs on `http://localhost:4200` by default
- Swagger documentation is available at `https://localhost:5001/swagger`
- Redis cache improves performance but can be disabled during development

## 📞 Support

For issues and feature requests, please create an [Issue](../../issues).