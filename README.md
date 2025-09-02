# template_api_go

This template provides a ready-to-use Go API project with a clean architecture structure. It includes built-in support for:

- Database configuration (MySQL)
- Hot reloading with Air
- MVC-like organization (controllers, models, services)
- Separate route definitions
- Example resources (people and planets)

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) with the [Go extension](https://marketplace.visualstudio.com/items?itemName=golang.Go).

## Project Setup

1. Install Go (version 1.21 or later)
2. Install Air for hot reloading:
```sh
go install github.com/cosmtrek/air@latest
```
3. Copy `.env.example` to `.env` and configure your database settings:
```sh
cp .env.example .env
```

## Development Commands

### Run with hot-reload
```sh
air
```

### Run without hot-reload
```sh
go run server.go
```

## Project Structure

- `controllers/`: Request handlers
- `models/`: Data models
- `services/`: Business logic
- `routes/`: Route definitions
- `database/`: Database configuration and connection
