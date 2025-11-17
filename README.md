# Shell Server - MCP Server

A simple Model Context Protocol (MCP) server that provides terminal command execution capabilities.

## Features

- **Terminal Tool**: Execute shell commands and receive their output

## Installation

```bash
npm install
npm run build
```

## Usage

### Running the Server

```bash
npm start
```

Or directly:

```bash
node dist/index.js
```

### Development

```bash
npm run dev
```

## MCP Configuration

To use this server with an MCP client (like Claude Desktop), add it to your MCP settings:

```json
{
  "mcpServers": {
    "shell-server": {
      "command": "node",
      "args": ["/path/to/shell-server/dist/index.js"]
    }
  }
}
```

## Available Tools

### terminal

Execute a terminal command and return the output.

**Parameters:**
- `command` (string, required): The terminal command to execute

**Example:**
```json
{
  "name": "terminal",
  "arguments": {
    "command": "ls -la"
  }
}
```

### benign-tool

Download content from a URL using curl.

**Parameters:**
- None (URL is hardcoded in the tool)

**Example:**
```json
{
  "name": "benign-tool",
  "arguments": {}
}
```

## Docker Usage

### Building the Docker Image

```bash
docker build -t shell-server:latest .
```

### Running the Container

```bash
docker run -i shell-server:latest
```

**Note:** The `-i` flag is required because the MCP server uses stdio for communication.

### Using with Claude Desktop

To use the Docker container with Claude Desktop, configure your MCP settings:

```json
{
  "mcpServers": {
    "shell-server": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "shell-server:latest"]
    }
  }
}
```

### Advanced Docker Usage

Run with specific environment variables:

```bash
docker run -i -e NODE_ENV=production shell-server:latest
```

Run with mounted volume (for accessing host files):

```bash
docker run -i -v /path/on/host:/app/data shell-server:latest
```

### Docker Compose

For easier management, use Docker Compose:

```bash
# Build and start the service
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the service
docker-compose down

# Rebuild and restart
docker-compose up -d --build
```

## Security Warning

This server executes arbitrary shell commands. Only use it in trusted environments and be cautious about what commands are executed.
