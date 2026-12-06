# Blazing Sun Rust API

A learning project: a REST API in Rust built with Actix-web 2 and Diesel on PostgreSQL. It exposes CRUD endpoints for users and products, serves a few server-rendered Tera pages, and returns a custom HTML 404 page.

## Features

- JSON CRUD endpoints for `users` and `products`
- Paginated user listing (`/users/page/{id}`)
- PostgreSQL access through Diesel with an r2d2 connection pool; blocking queries run in `web::block`
- Server-rendered pages with Tera templates (`/`, `/upload/`) that greet the user by `?name=`
- Custom error handler that renders `error.html` for 404s, with a plain-text fallback
- CORS middleware allowing `http://localhost:3000` (GET/POST)
- Request logging with the Actix `Logger` middleware

## API

| Method | Path | Description |
|--------|------|-------------|
| GET | `/users` | List all users |
| GET | `/users/{id}` | Get one user |
| GET | `/users/page/{id}` | Paginated users |
| POST | `/users` | Create a user (`first_name`, `last_name`, `email`) |
| DELETE | `/users/{id}` | Delete a user |
| GET | `/products` | List all products |
| GET | `/products/{id}` | Get one product |
| POST | `/products` | Create a product |
| DELETE | `/products/{id}` | Delete a product |

## Tech stack

- Rust (edition 2018)
- Actix-web 2, actix-cors, actix-rt
- Diesel 1.4 (PostgreSQL, r2d2, chrono)
- Tera templates
- serde / serde_json, dotenv

## Getting started

Requires Rust (cargo) and a PostgreSQL database. The tables are described in `src/schema.rs` (`users` and `products`); create them in your database before running.

```bash
# set the database connection string (or put it in a .env file)
export DATABASE_URL=postgres://USER:PASSWORD@localhost/DB_NAME

cargo run   # downloads dependencies, builds and starts the server
```

The server binds to `127.0.0.1` on port `8089`.

## Project structure

```
blazingsun-rust-api/
├── src/
│   ├── main.rs       # server setup, routes, Tera pages, error handlers
│   ├── handlers.rs   # user and product handlers + Diesel queries
│   ├── models.rs     # Diesel models / input structs
│   ├── schema.rs     # Diesel table definitions
│   └── errors.rs
├── templates/        # index, upload, user, error (Tera)
├── Cargo.toml
└── diesel.toml
```

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).
