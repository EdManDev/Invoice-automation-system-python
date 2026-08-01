# Invoice Automation System - Python

A Python-based invoice automation system that leverages RavenDB for data storage and management.

## Prerequisites

- [Docker](https://www.docker.com/get-started) - Required for running RavenDB

## Getting Started

### Starting the Database Server

The project uses Docker Compose to run RavenDB. From the `server` directory:

```bash
cd server
docker compose up
```

This will start RavenDB with the following ports exposed:
- `8080` - HTTP API and Web Studio
- `38888` - TCP transport

### Initial Database Setup

When you first run RavenDB, you'll need to complete the initial setup:

1. Open your browser and navigate to: **http://127.0.0.1:8080/wizard/index.html**
2. Follow the setup wizard to configure your database instance

## Project Structure

```
Invoice-automation-system-python/
├── server/
│   ├── docker-compose.yml    # RavenDB service configuration
│   └── ravendbdata/          # RavenDB data volume (created automatically)
└── README.md
```

## Development

The database configuration allows unsecured access from the private network, making it suitable for local development.

## License

TBD
