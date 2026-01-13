# Waldur Mastermind API Documentation (Local)

This is a simple setup to browse the Waldur Mastermind API documentation locally using Swagger UI. Since Waldur doesn't serve the OpenAPI schema directly, we're using a static export here.

## Prerequisites

- Docker and Docker Compose installed on your desktop.
- Access to your Waldur instance to export the latest API schema.

## Exporting the API Schema

First, you need to export the OpenAPI schema from your Waldur instance. Run this command where you have Waldur running:

```bash
docker exec waldur-mastermind-api waldur spectacular --format openapi-json > openapi.json
```

This will create an `openapi.json` file with the complete API documentation. If you need to update the schema later (after upgrading Waldur or adding plugins), just run this command again.

## Getting Started

### Prepare the Directory

Ensure your local folder contains the following three files:

- `docker-compose.yml`
- `openapi.json` (generated using the command above)
- `README.md`

### Launch the Documentation

Open your terminal or PowerShell in this folder and run:

```bash
docker compose up -d
```

### Access the UI

Open your browser and navigate to:

http://localhost:4000

## Management Commands

| Action | Command |
|--------|---------|
| Start/Update | `docker compose up -d` |
| Stop | `docker compose stop` |
| Restart | `docker compose restart` |
| Remove Container | `docker compose down` |
| View Logs | `docker compose logs -f` |

## Troubleshooting

- **Port 4000 Conflict**: If another application is using port 4000, edit the `docker-compose.yml` file and change "4000:8080" to another port like "5000:8080".
- **Invalid Schema**: If Swagger UI displays an error, ensure your `openapi.json` starts with `{`. If it starts with Python warnings (e.g., `/usr/local/lib/...`), regenerate the file using the `2>/dev/null` flag mentioned above.
- **Large File Performance**: The Waldur API is extensive. If the UI feels sluggish, try using the OpenAPI (Swagger) Editor extension in VS Code to view the `openapi.json` file directly.
