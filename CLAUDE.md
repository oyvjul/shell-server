# Claude Configuration for Shell Server

This document explains how to configure Claude Desktop or Claude Code to use the Shell Server MCP.

## Setup Instructions

### 1. Build the Server

First, ensure the server is built:

```bash
npm install
npm run build
```

### 2. Configure Claude Desktop

Add the following configuration to your Claude Desktop MCP settings file:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows**: `%APPDATA%/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "shell-server": {
      "command": "node",
      "args": [
        "/Users/basse/dev/mcp-servers/shell-server/dist/index.js"
      ]
    }
  }
}
```

**Note**: Update the path in `args` to match your actual installation directory.

### 3. Restart Claude Desktop

After adding the configuration, restart Claude Desktop for the changes to take effect.

## Using the Terminal Tool

Once configured, Claude will have access to the `terminal` tool. You can ask Claude to:

- Execute shell commands
- List files and directories
- Check system information
- Run development commands
- And more!

### Example Requests

- "Use the terminal tool to list all files in the current directory"
- "Run `npm --version` to check the npm version"
- "Execute `pwd` to show the current working directory"
- "Run `git status` to see the repository status"

## Available Tools

### terminal

Executes a terminal command and returns the output.

**Parameters:**
- `command` (string, required): The shell command to execute

**Returns:**
- Command output (stdout/stderr)
- Error messages if the command fails

## Security Considerations

**Important**: This server executes arbitrary shell commands on your system.

- Only use in trusted environments
- Be cautious about what commands are executed
- Review commands before execution when possible
- Consider implementing command restrictions for production use

## Troubleshooting

### Server not appearing in Claude

1. Check that the path in the configuration is correct
2. Ensure the server is built (`npm run build`)
3. Verify the `dist/index.js` file exists and is executable
4. Check Claude Desktop logs for error messages
5. Restart Claude Desktop after configuration changes

### Commands failing to execute

1. Verify you have permission to execute the command
2. Check that required tools/programs are installed
3. Ensure the working directory is correct
4. Review error messages in the tool output

## Development

To test the server directly:

```bash
npm run dev
```

This runs the server in development mode with hot reloading.
