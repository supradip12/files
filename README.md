# Food Booking Microservices

A complete .NET microservices architecture for an online food booking system with API Gateway, Swagger documentation, and three independent services following the Controller-Service-Repository pattern.

## Architecture Overview

```
API Gateway (Port 5000)
    ├── Restaurant Service (Port 5001)
    ├── Delivery Service (Port 5002)
    └── User Service (Port 5003)
```

## Services

### 1. Restaurant Service (Port 5001)
Manages restaurants, menu items, and orders.

**Endpoints:**
- `GET /api/restaurant` - Get all restaurants
- `GET /api/restaurant/{id}` - Get restaurant by ID
- `POST /api/restaurant` - Create restaurant
- `PUT /api/restaurant/{id}` - Update restaurant
- `DELETE /api/restaurant/{id}` - Delete restaurant

- `GET /api/restaurant/menu/restaurant/{restaurantId}` - Get menu items by restaurant
- `POST /api/restaurant/menu` - Add menu item
- `PUT /api/restaurant/menu/{id}` - Update menu item
- `DELETE /api/restaurant/menu/{id}` - Delete menu item

- `GET /api/restaurant/order` - Get all orders
- `GET /api/restaurant/order/{id}` - Get order by ID
- `GET /api/restaurant/order/restaurant/{restaurantId}` - Get orders by restaurant
- `GET /api/restaurant/order/user/{userId}` - Get orders by user
- `POST /api/restaurant/order` - Create order
- `PATCH /api/restaurant/order/{id}/status` - Update order status

### 2. Delivery Service (Port 5002)
Manages deliveries, delivery persons, and tracking.

**Endpoints:**
- `GET /api/delivery` - Get all deliveries
- `GET /api/delivery/{id}` - Get delivery by ID
- `GET /api/delivery/order/{orderId}` - Get delivery by order ID
- `POST /api/delivery/assign` - Assign delivery
- `PATCH /api/delivery/{id}/status` - Update delivery status

- `GET /api/delivery/person` - Get all delivery persons
- `GET /api/delivery/person/available` - Get available delivery persons
- `POST /api/delivery/person` - Add delivery person
- `PUT /api/delivery/person/{id}` - Update delivery person

- `GET /api/delivery/tracking/{deliveryId}` - Get tracking for delivery
- `POST /api/delivery/tracking` - Add tracking update

### 3. User Service (Port 5003)
Manages users, addresses, payment methods, and preferences.

**Endpoints:**
- `GET /api/user` - Get all users
- `GET /api/user/{id}` - Get user by ID
- `POST /api/user/register` - Register new user
- `POST /api/user/login` - User login
- `PUT /api/user/{id}` - Update user
- `DELETE /api/user/{id}` - Delete user

- `GET /api/user/address/user/{userId}` - Get addresses by user
- `POST /api/user/address` - Add address
- `PUT /api/user/address/{id}` - Update address
- `DELETE /api/user/address/{id}` - Delete address

- `GET /api/user/payment/user/{userId}` - Get payment methods by user
- `POST /api/user/payment` - Add payment method
- `PUT /api/user/payment/{id}` - Update payment method
- `DELETE /api/user/payment/{id}` - Delete payment method

- `GET /api/user/preferences/{userId}` - Get user preferences
- `POST /api/user/preferences` - Update user preferences

### 4. API Gateway (Port 5000)
Routes requests to appropriate microservices using Ocelot.

**Routes:**
- `/restaurant/*` → Restaurant Service
- `/delivery/*` → Delivery Service
- `/user/*` → User Service

## Project Structure

Each service follows the same layered architecture:

```
ServiceName/
├── Controllers/          # API endpoints
├── Services/            # Business logic
├── Repository/          # Data access layer
├── Models/             # Domain models
├── Data/               # DbContext
├── Program.cs          # Application entry point
└── ServiceName.csproj  # Project file
```

## Technology Stack

- **.NET 8.0** - Framework
- **ASP.NET Core Web API** - RESTful APIs
- **Entity Framework Core** - ORM
- **InMemory Database** - Data persistence (for demo)
- **Ocelot** - API Gateway
- **Swagger/OpenAPI** - API documentation
- **Dependency Injection** - Built-in DI container

## Setup and Installation

### Prerequisites
- .NET 8.0 SDK or later
- Visual Studio 2022 / VS Code / Rider

### Installation Steps

1. **Clone or download the project**

2. **Restore NuGet packages**
   ```bash
   dotnet restore
   ```

3. **Build the solution**
   ```bash
   dotnet build
   ```

## Running the Application

### Option 1: Run all services individually

Open 4 terminal windows and run:

**Terminal 1 - API Gateway:**
```bash
cd ApiGateway
dotnet run
```

**Terminal 2 - Restaurant Service:**
```bash
cd RestaurantService
dotnet run
```

**Terminal 3 - Delivery Service:**
```bash
cd DeliveryService
dotnet run
```

**Terminal 4 - User Service:**
```bash
cd UserService
dotnet run
```

### Option 2: Using Visual Studio
1. Set multiple startup projects
2. Right-click solution → Properties → Multiple Startup Projects
3. Set all 4 projects to "Start"
4. Press F5

## Access Points

Once running, access the services at:

- **API Gateway**: http://localhost:5000
- **Restaurant Service**: http://localhost:5001/swagger
- **Delivery Service**: http://localhost:5002/swagger
- **User Service**: http://localhost:5003/swagger

## Sample API Calls

### 1. Register a User
```http
POST http://localhost:5000/user/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-1234",
  "password": "password123",
  "address": "123 Main St"
}
```

### 2. Login
```http
POST http://localhost:5000/user/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

### 3. Get All Restaurants
```http
GET http://localhost:5000/restaurant
```

### 4. Get Menu Items for a Restaurant
```http
GET http://localhost:5000/restaurant/menu/restaurant/1
```

### 5. Create an Order
```http
POST http://localhost:5000/restaurant/order
Content-Type: application/json

{
  "restaurantId": 1,
  "userId": 1,
  "items": [
    {
      "menuItemId": 1,
      "quantity": 2,
      "price": 12.99
    }
  ],
  "specialInstructions": "Extra cheese please"
}
```

### 6. Assign Delivery
```http
POST http://localhost:5000/delivery/assign
Content-Type: application/json

{
  "orderId": 1,
  "pickupAddress": "123 Restaurant St",
  "deliveryAddress": "456 Customer Ave"
}
```

### 7. Update Delivery Status
```http
PATCH http://localhost:5000/delivery/1/status
Content-Type: application/json

{
  "status": "Delivered"
}
```

## Design Patterns Used

1. **Repository Pattern** - Abstracts data access logic
2. **Dependency Injection** - Loose coupling between components
3. **Service Layer Pattern** - Encapsulates business logic
4. **API Gateway Pattern** - Single entry point for all clients
5. **Microservices Architecture** - Independent, scalable services

## Database

Currently uses **In-Memory Database** for demonstration. To use a real database:

1. Install appropriate EF Core provider (SQL Server, PostgreSQL, MySQL)
2. Update `Program.cs` in each service:
   ```csharp
   builder.Services.AddDbContext<DbContext>(options =>
       options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
   ```
3. Add connection string to `appsettings.json`
4. Run migrations:
   ```bash
   dotnet ef migrations add InitialCreate
   dotnet ef database update
   ```

## Features

✅ Complete CRUD operations for all entities  
✅ Swagger/OpenAPI documentation for all services  
✅ API Gateway with Ocelot  
✅ Three-tier architecture (Controller-Service-Repository)  
✅ Dependency Injection  
✅ InMemory database with seed data  
✅ CORS enabled  
✅ RESTful API design  
✅ Status management for orders and deliveries  
✅ User authentication (login/register)  
✅ Address and payment method management  

## Extending the Application

### Adding Authentication
1. Install `Microsoft.AspNetCore.Authentication.JwtBearer`
2. Configure JWT in `Program.cs`
3. Add `[Authorize]` attributes to controllers

### Adding Message Queue
1. Install RabbitMQ or Azure Service Bus client
2. Implement event publishing for order creation
3. Subscribe to events in Delivery Service

### Adding Logging
1. Install Serilog
2. Configure structured logging
3. Add log aggregation (ELK, Application Insights)

### Adding API Versioning
1. Install `Microsoft.AspNetCore.Mvc.Versioning`
2. Configure versioning in `Program.cs`
3. Version your controllers

## Testing

### Unit Tests Example
```csharp
[Fact]
public async Task GetRestaurantById_ReturnsRestaurant()
{
    // Arrange
    var mockRepo = new Mock<IRestaurantRepository>();
    var service = new RestaurantService(mockRepo.Object);
    
    // Act
    var result = await service.GetRestaurantByIdAsync(1);
    
    // Assert
    Assert.NotNull(result);
}
```

## Production Considerations

- [ ] Replace InMemory database with persistent storage
- [ ] Implement proper password hashing (BCrypt/PBKDF2)
- [ ] Add JWT authentication and authorization
- [ ] Implement API rate limiting
- [ ] Add comprehensive logging and monitoring
- [ ] Implement circuit breaker pattern (Polly)
- [ ] Add health checks
- [ ] Containerize with Docker
- [ ] Set up CI/CD pipeline
- [ ] Add integration tests
- [ ] Implement API versioning
- [ ] Add distributed tracing (OpenTelemetry)
- [ ] Implement caching (Redis)
- [ ] Add message queue for async communication

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.

## Contact

For questions or suggestions, please open an issue on the repository.
