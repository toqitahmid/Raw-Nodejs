# Raw-Nodejs

A lightweight product API built with TypeScript and Node.js core HTTP modules. This project demonstrates routing, controllers, services, JSON-based persistence, and request-body parsing without a web framework.

## Overview

Raw-Nodejs starts a native Node.js HTTP server on port `5000` and serves product data from a local JSON file. It provides basic CRUD-style operations for products while keeping route handling and application logic in separate modules.

## Features

- Native Node.js HTTP server
- Framework-free request routing
- JSON responses
- List all products
- Retrieve a product by ID
- Create a product
- Update a product
- Read and write product data in `src/db/product.json`
- Strict TypeScript configuration
- Development server with automatic restarts

## Technology Stack

- **Runtime:** Node.js
- **Language:** TypeScript
- **HTTP Server:** Node.js `http` module
- **Development Runner:** `tsx`
- **Persistence:** Local JSON file
- **Package Manager:** npm

## Project Structure

```text
.
├── src/
│   ├── controllers/
│   │   ├── product.controller.ts
│   │   └── root.controller.ts
│   ├── db/
│   │   └── product.json
│   ├── routes/
│   │   └── routes.ts
│   ├── services/
│   │   └── product.services.ts
│   ├── utils/
│   │   └── parseBody.ts
│   └── server.ts
├── package.json
├── package-lock.json
└── tsconfig.json
```

## API Specification

Base URL:

```text
http://localhost:5000
```

### Product Model

```json
{
  "id": 1,
  "name": "product-1",
  "price": 30
}
```

| Field | Type | Description |
|---|---|---|
| `id` | number | Unique product identifier |
| `name` | string | Product name |
| `price` | number | Product price |

### GET /

Returns a root status message.

Response:

```json
{
  "message": "You are in root"
}
```

### GET /products

Returns all products.

Response:

```json
{
  "message": "Here are your products",
  "data": [
    {
      "id": 1,
      "name": "product-1",
      "price": 30
    }
  ]
}
```

### GET /products/:id

Returns one product by numeric ID.

Example:

```text
GET /products/1
```

Success response:

```json
{
  "message": "product successfully retreived",
  "data": {
    "id": 1,
    "name": "product-1",
    "price": 30
  }
}
```

### POST /products

Creates a product by appending the request body to the product list.

Request body:

```json
{
  "id": 6,
  "name": "product-6",
  "price": 60
}
```

Success response:

```json
{
  "message": "product add successfully",
  "data": {
    "id": 6,
    "name": "product-6",
    "price": 60
  }
}
```

### PUT /products

Updates an existing product whose `id` matches the request body's `id`.

Request body:

```json
{
  "id": 1,
  "name": "updated-product",
  "price": 35
}
```

Success response:

```json
{
  "message": "Product update successfully!",
  "data": {
    "id": 1,
    "name": "updated-product",
    "price": 35
  }
}
```

## Data Persistence

Products are stored in:

```text
src/db/product.json
```

The service module reads the file with `readFileSync` and writes changes with `writeFileSync`. Changes are applied immediately to the local JSON file and do not require a database server.

## Requirements

- Node.js
- npm

## Installation

```bash
npm install
```

## Running the Server

```bash
npm run server
```

The development script runs `src/server.ts` with `tsx watch`, and the server listens on:

```text
http://localhost:5000
```

## Example Requests

### Get all products

```bash
curl http://localhost:5000/products
```

### Get a product

```bash
curl http://localhost:5000/products/1
```

### Create a product

```bash
curl -X POST http://localhost:5000/products \
  -H "Content-Type: application/json" \
  -d '{"id":6,"name":"product-6","price":60}'
```

### Update a product

```bash
curl -X PUT http://localhost:5000/products \
  -H "Content-Type: application/json" \
  -d '{"id":1,"name":"updated-product","price":35}'
```

## TypeScript Configuration

The project uses strict TypeScript settings, ESNext modules and target output, a `src` root directory, and `dist` output directory. Source maps and declaration files are enabled.

## Testing

No automated test suite is currently configured. The `npm test` script exits with an error and should be replaced with a test runner and test cases when test coverage is added.

## Current Limitations

- Uses a JSON file instead of a database
- Does not support DELETE requests
- Uses status code `200` for many error responses
- Does not validate request bodies comprehensively
- Does not verify duplicate IDs
- Has no authentication or authorization
- Has no automated test suite
- Server startup and data paths assume execution from the project root

## Future Improvements

- Add PUT and DELETE request documentation and validation
- Use a database such as PostgreSQL or MongoDB
- Add schema validation
- Use consistent HTTP status codes
- Add unit and integration tests
- Add environment-based configuration
- Add logging and request error handling
- Add pagination and filtering

## Author

Toqi Tahmid

## License

ISC