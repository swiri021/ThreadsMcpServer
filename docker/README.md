# Docker Setup for ThreadsMcpNet

This directory contains Docker configuration files for running ThreadsMcpNet in containers.

## Files

- `Dockerfile` - Multi-stage Dockerfile for building the .NET 8 application
- `docker-compose.yml` - Docker Compose configuration including Redis
- `.env.docker.example` - Example environment variables for Docker

## Quick Start

### 1. Configure Environment Variables

Copy the example environment file and fill in your Threads API credentials:

```bash
cd docker
cp .env.docker.example .env.docker
```

Edit `.env.docker` and set:
- `APP_ID` - Your Threads App ID
- `APP_SECRET` - Your Threads App Secret
- `REDIRECT_URI` - OAuth redirect URI (default: http://localhost:8080/callback)

### 2. Start with Docker Compose

From the `docker` directory:

```bash
docker-compose --env-file .env.docker up -d
```

Or from the project root:

```bash
docker-compose -f docker/docker-compose.yml --env-file docker/.env.docker up -d
```

This will:
- Start a Redis container for caching
- Build and start the ThreadsMcpNet application
- Expose the application on http://localhost:8080

### 3. Access the Application

- Web Interface: http://localhost:8080/init
- API Endpoints: http://localhost:8080/api/
- MCP Protocol: http://localhost:8080/mcp

### 4. View Logs

```bash
# View all logs
docker-compose -f docker/docker-compose.yml logs -f

# View only app logs
docker-compose -f docker/docker-compose.yml logs -f threads-mcp

# View only Redis logs
docker-compose -f docker/docker-compose.yml logs -f redis
```

### 5. Stop Services

```bash
docker-compose -f docker/docker-compose.yml down
```

To remove volumes as well:

```bash
docker-compose -f docker/docker-compose.yml down -v
```

## Using Standalone Dockerfile

If you want to build and run just the application without Docker Compose:

### Build the Image

```bash
docker build -f docker/Dockerfile -t threads-mcp .
```

### Run the Container

```bash
docker run -d \
  --name threads-mcp \
  -p 8080:8080 \
  -e APP_ID=your_app_id \
  -e APP_SECRET=your_app_secret \
  -e REDIRECT_URI=http://localhost:8080/callback \
  -e Redis__Host=your_redis_host \
  -e Redis__Password=your_redis_password \
  threads-mcp
```

## Running in MCP Mode (Stdio)

To run the container in MCP stdio mode for Claude Desktop:

```bash
docker run -i \
  --name threads-mcp-stdio \
  -e APP_ID=your_app_id \
  -e APP_SECRET=your_app_secret \
  -e REDIRECT_URI=http://localhost:8080/callback \
  -e Redis__Host=your_redis_host \
  threads-mcp \
  dotnet ThreadsMcpNet.dll --mcp
```

## Configuration

### Environment Variables

The following environment variables can be set:

| Variable | Description | Default |
|----------|-------------|---------|
| `HOST` | Threads API host | https://graph.threads.net/ |
| `APP_ID` | Threads App ID | Required |
| `APP_SECRET` | Threads App Secret | Required |
| `REDIRECT_URI` | OAuth redirect URI | Required |
| `Redis__Host` | Redis hostname | redis |
| `Redis__User` | Redis username | (empty) |
| `Redis__Password` | Redis password | (empty) |
| `Redis__Database` | Redis database number | 0 |
| `PORT` | Application port | 8080 |

### Redis Configuration

By default, docker-compose.yml uses a local Redis container. If you want to use an external Redis instance:

1. Remove or comment out the `redis` service in `docker-compose.yml`
2. Update the Redis environment variables in the `threads-mcp` service

## Troubleshooting

### Connection Issues

If the application can't connect to Redis:
- Check Redis is running: `docker-compose -f docker/docker-compose.yml ps`
- Check logs: `docker-compose -f docker/docker-compose.yml logs redis`
- Verify network connectivity: `docker network ls`

### Build Issues

If the build fails:
- Ensure you're running the build from the project root directory
- Check .dockerignore isn't excluding necessary files
- Verify .NET 8 SDK is being pulled correctly

### Permission Issues

If you encounter permission issues with the cache directory:
```bash
docker-compose -f docker/docker-compose.yml exec threads-mcp chmod -R 777 /app/cache
```

## Production Deployment

For production deployments:

1. Use environment-specific `.env` files
2. Configure proper Redis authentication
3. Use HTTPS for REDIRECT_URI
4. Consider using Docker secrets for sensitive data
5. Set up proper logging and monitoring
6. Configure resource limits in docker-compose.yml

Example resource limits:

```yaml
services:
  threads-mcp:
    # ... other config ...
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
```
