# API Documentation

## Overview
This document provides detailed information about the Food Booking Microservices API endpoints.

## Base URLs
- **API Gateway**: http://localhost:5000
- **Restaurant Service**: http://localhost:5001
- **Delivery Service**: http://localhost:5002
- **User Service**: http://localhost:5003

---

## Restaurant Service APIs

### Restaurants

#### Get All Restaurants
```http
GET /restaurant
```
**Response:**
```json
[
  {
    "id": 1,
    "name": "Pizza Palace",
    "address": "123 Main St",
    "phone": "555-0001",
    "email": "contact@pizzapalace.com",
    "cuisine": "Italian",
    "rating": 4.5,
    "isActive": true
  }
]
```

#### Get Restaurant by ID
```http
GET /restaurant/{id}
```

#### Create Restaurant
```http
POST /restaurant
Content-Type: application/json

{
  "name": "New Restaurant",
  "address": "789 Food St",
  "phone": "555-0003",
  "email": "info@newrestaurant.com",
  "cuisine": "Mexican",
  "rating": 4.0
}
```

#### Update Restaurant
```http
PUT /restaurant/{id}
Content-Type: application/json

{
  "id": 1,
  "name": "Updated Restaurant",
  "address": "789 Food St",
  "phone": "555-0003",
  "email": "info@restaurant.com",
  "cuisine": "Mexican",
  "rating": 4.5
}
```

#### Delete Restaurant
```http
DELETE /restaurant/{id}
```

### Menu Items

#### Get Menu Items by Restaurant
```http
GET /restaurant/menu/restaurant/{restaurantId}
```

#### Get Menu Item by ID
```http
GET /restaurant/menu/{id}
```

#### Create Menu Item
```http
POST /restaurant/menu
Content-Type: application/json

{
  "restaurantId": 1,
  "name": "Veggie Pizza",
  "description": "Pizza with fresh vegetables",
  "price": 13.99,
  "category": "Pizza",
  "isAvailable": true,
  "imageUrl": "https://example.com/image.jpg"
}
```

#### Update Menu Item
```http
PUT /restaurant/menu/{id}
Content-Type: application/json

{
  "id": 1,
  "restaurantId": 1,
  "name": "Veggie Pizza",
  "description": "Pizza with fresh vegetables",
  "price": 14.99,
  "category": "Pizza",
  "isAvailable": true
}
```

#### Delete Menu Item
```http
DELETE /restaurant/menu/{id}
```

### Orders

#### Get All Orders
```http
GET /restaurant/order
```

#### Get Order by ID
```http
GET /restaurant/order/{id}
```

#### Get Orders by Restaurant
```http
GET /restaurant/order/restaurant/{restaurantId}
```

#### Get Orders by User
```http
GET /restaurant/order/user/{userId}
```

#### Create Order
```http
POST /restaurant/order
Content-Type: application/json

{
  "restaurantId": 1,
  "userId": 1,
  "items": [
    {
      "menuItemId": 1,
      "quantity": 2,
      "price": 12.99
    },
    {
      "menuItemId": 2,
      "quantity": 1,
      "price": 14.99
    }
  ],
  "specialInstructions": "Extra cheese, no onions"
}
```

#### Update Order Status
```http
PATCH /restaurant/order/{id}/status
Content-Type: application/json

"Confirmed"
```

**Valid Statuses:**
- Pending
- Confirmed
- Preparing
- Ready
- Completed
- Cancelled

---

## Delivery Service APIs

### Deliveries

#### Get All Deliveries
```http
GET /delivery
```

#### Get Delivery by ID
```http
GET /delivery/{id}
```

#### Get Delivery by Order ID
```http
GET /delivery/order/{orderId}
```

#### Get Deliveries by Person ID
```http
GET /delivery/person/{personId}
```

#### Assign Delivery
```http
POST /delivery/assign
Content-Type: application/json

{
  "orderId": 1,
  "pickupAddress": "123 Restaurant St, City",
  "deliveryAddress": "456 Customer Ave, City"
}
```

**Response:**
```json
{
  "id": 1,
  "orderId": 1,
  "deliveryPersonId": 1,
  "pickupAddress": "123 Restaurant St, City",
  "deliveryAddress": "456 Customer Ave, City",
  "status": "Assigned",
  "deliveryFee": 5.99,
  "assignedAt": "2024-02-15T10:30:00Z"
}
```

#### Update Delivery Status
```http
PATCH /delivery/{id}/status
Content-Type: application/json

{
  "status": "PickedUp"
}
```

**Valid Statuses:**
- Assigned
- PickedUp
- InTransit
- Delivered
- Cancelled

### Delivery Persons

#### Get All Delivery Persons
```http
GET /delivery/person
```

#### Get Available Delivery Persons
```http
GET /delivery/person/available
```

#### Get Delivery Person by ID
```http
GET /delivery/person/{id}
```

#### Create Delivery Person
```http
POST /delivery/person
Content-Type: application/json

{
  "name": "Mike Courier",
  "phone": "555-1003",
  "vehicleType": "Car",
  "vehicleNumber": "CR-789",
  "isAvailable": true,
  "rating": 5.0
}
```

#### Update Delivery Person
```http
PUT /delivery/person/{id}
Content-Type: application/json

{
  "id": 1,
  "name": "Mike Courier",
  "phone": "555-1003",
  "vehicleType": "Car",
  "vehicleNumber": "CR-789",
  "isAvailable": false,
  "rating": 4.9
}
```

#### Update Availability
```http
PATCH /delivery/person/{id}/availability
Content-Type: application/json

{
  "isAvailable": true
}
```

### Delivery Tracking

#### Get Tracking by Delivery ID
```http
GET /delivery/tracking/{deliveryId}
```

#### Add Tracking Update
```http
POST /delivery/tracking
Content-Type: application/json

{
  "deliveryId": 1,
  "latitude": 40.7128,
  "longitude": -74.0060,
  "notes": "Picked up from restaurant"
}
```

---

## User Service APIs

### Users

#### Get All Users
```http
GET /user
```

#### Get User by ID
```http
GET /user/{id}
```

#### Get User by Email
```http
GET /user/email/{email}
```

#### Register User
```http
POST /user/register
Content-Type: application/json

{
  "name": "Sarah Johnson",
  "email": "sarah@example.com",
  "phone": "555-0201",
  "password": "SecurePassword123!",
  "address": "789 User St, City"
}
```

**Response:**
```json
{
  "id": 3,
  "name": "Sarah Johnson",
  "email": "sarah@example.com",
  "phone": "555-0201",
  "address": "789 User St, City",
  "role": "Customer",
  "isActive": true,
  "createdAt": "2024-02-15T10:30:00Z"
}
```

#### Login
```http
POST /user/login
Content-Type: application/json

{
  "email": "sarah@example.com",
  "password": "SecurePassword123!"
}
```

**Response:**
```json
{
  "id": 3,
  "name": "Sarah Johnson",
  "email": "sarah@example.com",
  "phone": "555-0201",
  "address": "789 User St, City",
  "role": "Customer"
}
```

#### Update User
```http
PUT /user/{id}
Content-Type: application/json

{
  "id": 3,
  "name": "Sarah J. Updated",
  "email": "sarah@example.com",
  "phone": "555-0202",
  "address": "789 User St, City"
}
```

#### Delete User
```http
DELETE /user/{id}
```

### User Addresses

#### Get Addresses by User ID
```http
GET /user/address/user/{userId}
```

#### Get Address by ID
```http
GET /user/address/{id}
```

#### Add Address
```http
POST /user/address
Content-Type: application/json

{
  "userId": 1,
  "label": "Work",
  "addressLine1": "100 Business Blvd",
  "addressLine2": "Suite 200",
  "city": "New York",
  "state": "NY",
  "zipCode": "10002",
  "isDefault": false
}
```

#### Update Address
```http
PUT /user/address/{id}
Content-Type: application/json

{
  "id": 1,
  "userId": 1,
  "label": "Home",
  "addressLine1": "123 Main St",
  "addressLine2": "Apt 4B",
  "city": "New York",
  "state": "NY",
  "zipCode": "10001",
  "isDefault": true
}
```

#### Delete Address
```http
DELETE /user/address/{id}
```

### Payment Methods

#### Get Payment Methods by User ID
```http
GET /user/payment/user/{userId}
```

#### Get Payment Method by ID
```http
GET /user/payment/{id}
```

#### Add Payment Method
```http
POST /user/payment
Content-Type: application/json

{
  "userId": 1,
  "type": "CreditCard",
  "lastFourDigits": "4242",
  "cardHolderName": "John Doe",
  "expiryMonth": "12",
  "expiryYear": "2026",
  "isDefault": true
}
```

#### Update Payment Method
```http
PUT /user/payment/{id}
Content-Type: application/json

{
  "id": 1,
  "userId": 1,
  "type": "CreditCard",
  "cardHolderName": "John Doe",
  "isDefault": false
}
```

#### Delete Payment Method
```http
DELETE /user/payment/{id}
```

### User Preferences

#### Get Preferences by User ID
```http
GET /user/preferences/{userId}
```

#### Create or Update Preferences
```http
POST /user/preferences
Content-Type: application/json

{
  "userId": 1,
  "favoriteCuisines": "Italian,Mexican,Chinese",
  "emailNotifications": true,
  "smsNotifications": false,
  "dietaryRestrictions": "Vegetarian, No Nuts"
}
```

---

## Common Response Codes

- **200 OK** - Request successful
- **201 Created** - Resource created successfully
- **204 No Content** - Request successful, no content to return
- **400 Bad Request** - Invalid request data
- **401 Unauthorized** - Authentication required
- **404 Not Found** - Resource not found
- **500 Internal Server Error** - Server error

---

## Error Response Format

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Bad Request",
  "status": 400,
  "errors": {
    "field": ["Error message"]
  }
}
```

---

## Complete Workflow Example

### 1. Register and Login
```http
POST /user/register
{
  "name": "Alice Customer",
  "email": "alice@example.com",
  "phone": "555-0300",
  "password": "password123",
  "address": "321 Oak Lane"
}

POST /user/login
{
  "email": "alice@example.com",
  "password": "password123"
}
```

### 2. Browse Restaurants and Menu
```http
GET /restaurant

GET /restaurant/menu/restaurant/1
```

### 3. Create Order
```http
POST /restaurant/order
{
  "restaurantId": 1,
  "userId": 3,
  "items": [
    { "menuItemId": 1, "quantity": 1, "price": 12.99 }
  ]
}
```

### 4. Assign Delivery
```http
POST /delivery/assign
{
  "orderId": 1,
  "pickupAddress": "123 Main St",
  "deliveryAddress": "321 Oak Lane"
}
```

### 5. Track Delivery
```http
GET /delivery/order/1

PATCH /delivery/1/status
{ "status": "PickedUp" }

GET /delivery/tracking/1
```

### 6. Complete Order
```http
PATCH /restaurant/order/1/status
"Completed"

PATCH /delivery/1/status
{ "status": "Delivered" }
```

---

## Postman Collection

Import this collection to test all APIs:
[Download Postman Collection](./FoodBooking.postman_collection.json)

---

## Authentication (Future Enhancement)

When JWT authentication is implemented, include the token in headers:

```http
Authorization: Bearer <your-jwt-token>
```
