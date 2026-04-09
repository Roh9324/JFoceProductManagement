# Product Order Management System

## About the Project

This is a basic backend application built using Spring Boot. It manages users, products, categories, and orders.

The idea is to simulate a simple order system where users can place orders and product quantity gets updated accordingly.

## Technologies Used

* Java
* Spring Boot
* Spring Data JPA
* MySQL

## Features

* Create and manage users and roles
* Add and view products
* Create categories
* Place orders
* Quantity updates after order

## APIs

### Products

* POST /products
* GET /products
* DELETE /products/{id}

### Categories

* POST /categories

### Users

* POST /users
* GET /users/{username}

### Orders

* POST /orders
* GET /orders/my
* GET /orders/all

## Sample Request

Create Product:
{
"name": "Laptop",
"price": 50000,
"quantity": 10,
"enabled": true,
"categoryId": 1
}

Create User:
{
"username": "rohan",
"password": "1234",
"roleId": 1
}

Place Order:
{
"productId": 1,
"quantity": 2
}

## How to Run

1. Import the project into your IDE
2. Update database details in application.properties
3. Run the application
4. Test APIs using Postman

## Note

This project focuses mainly on backend logic and API development. Security can be enhanced further if needed.
