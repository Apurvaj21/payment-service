# SmartPay - Payment Service

## Overview

Payment Service processes payments and communicates with Order Service to update order status.

## Features

* Process payments (SUCCESS / FAILED simulation)
* Prevent duplicate payments for same order
* Inter-service communication using RestTemplate
* Updates order status after payment
* Exception handling for clean API responses

## Tech Stack

* Spring Boot
* Spring Security
* JWT
* MySQL
* REST APIs
* RestTemplate

## API Endpoints

### Process Payment

POST /payments

### Test Endpoint

GET /payments/test

## How to Run

1. Start Order Service first
2. Configure MySQL
3. Run Payment Service
4. Use JWT token for secured APIs

## Flow

Payment → Process → Call Order Service → Update status (SUCCESS / FAILED)


