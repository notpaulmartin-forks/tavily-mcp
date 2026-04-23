# Tavily MCP Server

Forked from [tavily-ai/tavily-mcp](https://github.com/tavily-ai/tavily-mcp).

- Adds configurable `TAVILY_BASE_URL` for the search endpoint.
- Adds configurable `TAVILY_BASE_URL_EXTRACT` for the extract endpoint.
- Keeps the upstream Tavily MCP tools and behavior otherwise unchanged.

This fork exists for environments where you need the MCP server to call Tavily through a proxy or alternate base URL instead of the default hosted API endpoints.

## Install Instructions

### Option 1: Run directly from GitHub

Once this fork is published, you can run it without publishing to npm by using npm's GitHub package spec support:

```bash
npm exec --yes --package=github:notpaulmartin-forks/tavily-mcp -- tavily-mcp --list-tools
```

For MCP clients that use `command` and `args`, the equivalent configuration is:

```json
{
  "mcpServers": {
    "tavily-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "--package=github:notpaulmartin-forks/tavily-mcp",
        "tavily-mcp"
      ],
      "env": {
        "TAVILY_API_KEY": "your-api-key-here",
        "TAVILY_BASE_URL": "https://proxy.mydomain.com/search/tavily"
      }
    }
  }
}
```

You can also use a git URL instead of the GitHub shorthand:

```bash
npm exec --yes --package=git+https://github.com/notpaulmartin-forks/tavily-mcp.git -- tavily-mcp --list-tools
```

### Option 2: Clone and build locally

```bash
git clone https://github.com/notpaulmartin-forks/tavily-mcp.git
cd tavily-mcp
npm ci
npm run build
```

Then point your MCP client at the built entrypoint:

```json
{
  "mcpServers": {
    "tavily-mcp": {
      "command": "node",
      "args": ["/path/to/your/fork/build/index.js"],
      "env": {
        "TAVILY_API_KEY": "your-api-key-here",
        "TAVILY_BASE_URL": "https://proxy.mydomain.com/search/tavily"
      }
    }
  }
}
```

## How To Use

Set `TAVILY_API_KEY` as usual.

Set `TAVILY_BASE_URL` when search requests should go through a proxy or alternate endpoint.

Set `TAVILY_BASE_URL_EXTRACT` only if extract requests should use a different proxy or endpoint than search. If it is unset, extract continues to use Tavily's default hosted endpoint.

### Helpful Resources
- [Tutorial](https://medium.com/@dustin_36183/building-a-knowledge-graph-assistant-combining-tavily-and-neo4j-mcp-servers-with-claude-db92de075df9) on combining Tavily MCP with Neo4j MCP server
- [Tutorial](https://medium.com/@dustin_36183/connect-your-coding-assistant-to-the-web-integrating-tavily-mcp-with-cline-in-vs-code-5f923a4983d1) on integrating Tavily MCP with Cline in VS Code

## Remote MCP Server

Connect directly to Tavily's remote MCP server instead of running it locally. This provides a seamless experience without requiring local installation or configuration.

Simply use the remote MCP server URL with your Tavily API key:

``` 
https://mcp.tavily.com/mcp/?tavilyApiKey=<your-api-key> 
```
 Get your Tavily API key from [tavily.com](https://www.tavily.com/).

Alternatively, you can pass your API key through an Authorization header if the MCP client supports this:

```
Authorization: Bearer <your-api-key>
```
**Note:** When using the remote MCP, you can specify default parameters for all requests by including a `DEFAULT_PARAMETERS` header containing a JSON object with your desired defaults. Example:


```json
{"include_images":true, "search_depth": "basic", "max_results": 10}
```

## Connect to Claude Code

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) is Anthropic's official CLI tool for Claude. You can add the Tavily MCP server using the `claude mcp add` command. There are two ways to authenticate:

#### Option 1: API Key in URL

Pass your API key directly in the URL. Replace `<your-api-key>` with your actual [Tavily API key](https://www.tavily.com/):

```bash
claude mcp add --transport http tavily https://mcp.tavily.com/mcp/?tavilyApiKey=<your-api-key>
```

#### Option 2: OAuth Authentication Flow

Add the server without an API key in the URL:

```bash
claude mcp add --transport http tavily https://mcp.tavily.com/mcp
```

After adding, you'll need to complete the authentication flow:
1. Run `claude` to start Claude Code
2. Type `/mcp` to open the MCP server management
3. Select the Tavily server and complete the authentication process

**Tip:** Add `--scope user` to either command to make the Tavily MCP server available globally across all your projects:

```bash
claude mcp add --transport http --scope user tavily https://mcp.tavily.com/mcp/?tavilyApiKey=<your-api-key>
```

Once configured, you'll have access to the Tavily search, extract, map, and crawl tools.

## Connect to Cursor
[![Install MCP Server](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=tavily-remote-mcp&config=eyJjb21tYW5kIjoibnB4IC15IG1jcC1yZW1vdGUgaHR0cHM6Ly9tY3AudGF2aWx5LmNvbS9tY3AvP3RhdmlseUFwaUtleT08eW91ci1hcGkta2V5PiIsImVudiI6e319)

Click the ⬆️ Add to Cursor ⬆️ button, this will do most of the work for you but you will still need to edit the configuration to add your API-KEY. You can get a Tavily API key [here](https://www.tavily.com/).


once you click the button you should be redirect to Cursor ...

### Step 1
Click the install button

![](assets/cursor-step1.png)


### Step 2
You should see the MCP is now installed, if the blue slide is not already turned on, manually turn it on. You also need to edit the configuration to include your own Tavily API key.
![](assets/cursor-step2.png)

### Step 3
You will then be redirected to your `mcp.json` file where you have to add `your-api-key`.

```json
{
  "mcpServers": {
    "tavily-remote-mcp": {
      "command": "npx -y mcp-remote https://mcp.tavily.com/mcp/?tavilyApiKey=<your-api-key>",
      "env": {}
    }
  }
}
```

### Remote MCP Server OAuth Flow

The Tavily Remote MCP server supports secure OAuth authentication, allowing you to connect and authorize seamlessly with compatible clients.

#### How to Set Up OAuth Authentication

**A. Using MCP Inspector:**

* Open the MCP Inspector and click "Open Auth Settings".
* Select the OAuth flow and complete these steps:
   1. Metadata discovery
   2. Client registration
   3. Preparing authorization
   4. Request authorization and obtain the authorization code
   5. Token request
   6. Authentication complete

Once finished, you will receive an access token that lets you securely make authenticated requests to the Tavily Remote MCP server.

**B. Using other MCP Clients (Example: Cursor):**

You can configure your MCP client to use OAuth without including your Tavily API key in the URL. For example, in your `mcp.json`:

```json
{
  "mcpServers": {
    "tavily-remote-mcp": {
      "command": "npx mcp-remote https://mcp.tavily.com/mcp",
      "env": {}
    }
  }
}
```

If you need to clear stored OAuth credentials and reauthenticate, run:

```bash
rm -rf ~/.mcp-auth
```

> **Note:**
> - OAuth authentication is optional. You can still use API key authentication at any time by including your Tavily API key in the URL query parameter (`?tavilyApiKey=...`) or by setting it in the `Authorization` header, as described above.

#### Selecting Which API Key Is Used for OAuth

After successful OAuth authentication, you can control which API key is used by naming it `mcp_auth_default`:

- If you set a key named `mcp_auth_default` in your **personal account**, that key will be used for the auth flow.
- If you are part of a **team** that has a key named `mcp_auth_default`, that key will be used for the auth flow.
- If you have **both** a personal key and a team key named `mcp_auth_default`, the **personal key will be prioritized**.
- If no `mcp_auth_default` key is set, the `default` key in your personal account will be used. If no `default` key is set, the first available key will be used.

## Local MCP

### Prerequisites

Before you begin, ensure you have:

- [Tavily API key](https://app.tavily.com/home)
  - If you don't have a Tavily API key, you can sign up for a free account [here](https://app.tavily.com/home)
- [Claude Desktop](https://claude.ai/download) or [Cursor](https://cursor.sh)
- [Node.js](https://nodejs.org/) (v20 or higher)
  - You can verify your Node.js installation by running:
    - `node --version`
- [Git](https://git-scm.com/downloads) installed (only needed if using Git installation method)
  - On macOS: `brew install git`
  - On Linux: 
    - Debian/Ubuntu: `sudo apt install git`
    - RedHat/CentOS: `sudo yum install git`
  - On Windows: Download [Git for Windows](https://git-scm.com/download/win)

### Running From GitHub

This fork is not intended to be installed from the npm registry. Use one of these instead:

```bash
npm exec --yes --package=github:notpaulmartin-forks/tavily-mcp -- tavily-mcp
```

```bash
npm exec --yes --package=git+https://github.com/notpaulmartin-forks/tavily-mcp.git -- tavily-mcp
```

### Running From A Local Clone

```bash
npm ci
npm run build
node build/index.js
```

## Default Parameters Configuration

You can set default parameter values for the `tavily-search` tool using the `DEFAULT_PARAMETERS` environment variable. This allows you to configure default search behavior without specifying these parameters in every request.

### Example Configuration

```bash
export DEFAULT_PARAMETERS='{"include_images": true}'
```

### Example usage from Client
```json
{
  "mcpServers": {
    "tavily-mcp": {
      "command": "node",
      "args": ["/path/to/your/fork/build/index.js"],
      "env": {
        "TAVILY_API_KEY": "your-api-key-here",
        "TAVILY_BASE_URL": "https://proxy.mydomain.com/search/tavily",
        "TAVILY_BASE_URL_EXTRACT": "https://proxy.mydomain.com/extract/tavily",
        "DEFAULT_PARAMETERS": "{\"include_images\": true, \"max_results\": 15, \"search_depth\": \"advanced\"}"
      }
    }
  }
}
```

`TAVILY_BASE_URL` overrides the Tavily search endpoint and `TAVILY_BASE_URL_EXTRACT` overrides the extract endpoint. If unset, the server uses Tavily's default hosted URLs.

## Acknowledgments ✨

- [Model Context Protocol](https://modelcontextprotocol.io) for the MCP specification
- [Anthropic](https://anthropic.com) for Claude Desktop
