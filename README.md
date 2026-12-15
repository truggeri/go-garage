# Go-Garage

A vehicle management application written in Go that helps users track and manage their vehicles, maintenance records, and fuel consumption.

## Features

- Vehicle tracking and management
- Maintenance record history
- Fuel consumption tracking
- RESTful API
- SQLite database for data persistence
- Structured logging
- Docker support

## Quick Start

### Using Docker (Recommended)

```shell
# Start the application
docker compose up -d

# View logs
docker compose logs -f

# Stop the application
docker compose down
```

The application will be available at <http://localhost:8080>

### Local Development

#### Prerequisites

- Go 1.26 or later
- SQLite3
- Make (optional, for convenience commands)

#### Setup

1. Clone the repository:

   ```shell
   git clone https://github.com/truggeri/go-garage.git
   cd go-garage
   ```

2. Copy the example environment file:

   ```shell
   cp .env.example .env
   ```

3. Install dependencies:

   ```shell
   go mod download
   ```

4. Build the application:

   ```shell
   make build
   # or
   go build -o bin/go-garage ./cmd/server
   ```

5. Run the application:

   ```shell
   make run
   # or
   ./bin/go-garage
   ```

## Configuration

Configuration is managed through environment variables. See `.env.example` for available options.

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `ENVIRONMENT` | `development` | Application environment (development/production) |
| `APP_PORT` | `8080` | Port the server listens on |
| `SERVER_HOST` | `0.0.0.0` | Host the server binds to |
| `LOG_LEVEL` | `info` | Logging level (debug/info/warn/error) |
| `LOG_FORMAT` | `json` | Log output format (json/text) |
| `DB_PATH` | `./data/go-garage.db` | Path to SQLite database file |
| `JWT_SECRET` | _(required in production)_ | JWT secret key |

## Documentation

- [API Specification](spec/openapi.yaml) - Complete OpenAPI specification
- [Development Setup Guide](docs/DEVELOPMENT.md) - Comprehensive guide for setting up your development environment
- [Docker Setup Guide](docs/DOCKER.md) - Docker installation and usage instructions
- [Logging Documentation](docs/LOGGING.md) - Logging configuration and best practices
- [Contributing Guidelines](CONTRIBUTING.md) - How to contribute to the project
- [Project Specifications](spec/) - Detailed project specifications and milestones

## Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details on:

- Setting up your development environment
- Coding standards and best practices
- Testing requirements
- Pull request process
- Reporting issues

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

Built with:

- [gorilla/mux](https://github.com/gorilla/mux) - HTTP router
- [mattn/go-sqlite3](https://github.com/mattn/go-sqlite3) - SQLite driver
- [golang-migrate](https://github.com/golang-migrate/migrate) - Database migrations
- [godotenv](https://github.com/joho/godotenv) - Environment variable management
- [testify](https://github.com/stretchr/testify) - Testing toolkit
