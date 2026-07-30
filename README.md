# HR Assist

HR Assist is an MCP (Model Context Protocol) server that exposes HR tools — such as onboarding a new employee — to an MCP client. This repository implements the **MCP server**; **Claude Desktop** acts as the **MCP client** that discovers and invokes its tools.

## Technical Architecture

- **MCP Client:** Claude Desktop
- **MCP Server:** This codebase, which registers HR-related tools (e.g., new employee onboarding) that Claude Desktop can call

## 🛠️ Setup Instructions

Follow these steps to set up and run HR Assist.

### 1. Install dependencies

Run the following as shown in the course video tutorial:

```bash
uv init
uv add mcp[cli]
```

### 2. Configure `claude_desktop_config.json`

Add the following configuration to your `claude_desktop_config.json` file:

```json
{
  "mcpServers": {
    "hr-assist": {
      "command": "C:\\Users\\abhi\\.local\\bin\\uv",
      "args": [
        "--directory",
        "C:\\code\\abhi-amc-hr-assist",
        "run",
        "server.py"
      ],
      "env": {
        "CB_EMAIL": "YOUR_EMAIL",
        "CB_EMAIL_PWD": "YOUR_APP_PASSWORD"
      }
    }
  }
}
```

- Replace `YOUR_EMAIL` with your actual email address.
- Replace `YOUR_APP_PASSWORD` with your email provider's app-specific password (e.g., a Gmail App Password).

> **Note:** The original snippet had a typo (`C::\\code\\...`) — the corrected path above uses a single colon (`C:\\code\\...`).

## Usage

1. In Claude Desktop, click the **+** icon and select **Add from hr-assist**, then send the request.
2. Fill in the details for the new employee:

   <img src="Resources/image.jpg" alt="Claude desktop prompt with fields" style="width:auto;height:300px;padding-left:30px">

Alternatively, you can skip the form and simply write a custom prompt describing the new employee — the agent will take it from there.