# **Running Cohere North Mini Code in Google Antigravity IDE (Windows / PowerShell)**

This guide documents the verified setup process, configuration parameters, and Windows PowerShell workarounds required to run Cohere's **North Mini Code** inside **Google Antigravity IDE** using the `antigravity-add-model` bridge.

# **Prerequisites**

Ensure the following system dependencies and credentials are ready before proceeding:

* **Windows OS & PowerShell:** Compatible with Windows 10/11 running standard Windows PowerShell 5.1 or modern PowerShell 7+.  
* **Node.js Runtime:** Node.js version `22.13+` and `npm` installed and available in your system `$env:PATH`.  
* **Cohere API Key:** An active key from the Cohere dashboard. Trial keys operate at 20 Requests Per Minute (RPM); production tier accounts support up to 500 RPM.  
* **Google Antigravity IDE:** Installed locally on your workstation.

# **Step 1: Clone and Build `antigravity-add-model`**

Clone the model patching utility and build its distribution artifacts within your workspace.

```
git clone https://github.com/vahapogut/antigravity-add-model.git
cd antigravity-add-model
npm ci --ignore-scripts
npm run build
```

## **Windows PowerShell 5.1 Gotcha: Statement Separators**

In default Windows PowerShell 5.1, chaining commands using the `&&` operator (e.g., `npm ci --ignore-scripts && npm run build`) raises a `ParserError`:

```
ParserError:

Line |   1 |  npm ci --ignore-scripts && npm run build
|---|
     | The token '&&' is not a valid statement separator in this version.
```

To chain commands safely in PowerShell 5.1 without breaking execution on error, run:

```
npm ci --ignore-scripts; if ($LASTEXITCODE -eq 0) { npm run build }
```

Alternatively, upgrade to PowerShell 7+ or execute each command on an individual line.

# **Step 2: Locate Your Real Antigravity IDE `resources` Folder**

The patching tool requires the absolute path to the IDE's internal `resources` folder. Using relative placeholders like `C:\path\to\Antigravity IDE\resources` will fail immediately with an `IDE_NOT_FOUND` error.

Discover your local installation path dynamically using PowerShell:

```
Get-ChildItem "$env:LOCALAPPDATA\Programs", "C:\Program Files" -Directory -ErrorAction SilentlyContinue |
  Where-Object { $_.Name -match "Antigravity" } |
  Select-Object FullName
```

On typical per-user Windows installations, the target path resolves to:t  
C:\\Users\<YourUser\>\\AppData\\Local\\Programs\\Antigravity IDE\\resources

````

Verify that the path exists before proceeding:

```powershell
Test-Path "C:\Users\<YourUser>\AppData\Local\Programs\Antigravity IDE\resources"
````

# **Step 3: Check, Patch, Start the Proxy, and Launch the IDE**

Execute the full four-step pipeline in order from within the `antigravity-add-model` repository root. You must execute `ide:apply` prior to launching the IDE; launching without patching will trigger `IDE_NOT_CONFIGURED`.

```
$res = "C:\Users\<YourUser>\AppData\Local\Programs\Antigravity IDE\resources"
npm run ide:check -- --resources "$res"
npm run ide:apply -- --resources "$res"
npm run proxy:start -- --open
npm run ide:launch -- --resources "$res"
```

## **Operational Notes**

* **Launch Integrity:** Always launch the patched IDE via `npm run ide:launch -- --resources "$res"` rather than standard Windows desktop or Start Menu shortcuts. This ensures environment flags point traffic to the local bridge proxy.  
* **IDE Auto-Updates:** Upstream Antigravity IDE updates will overwrite patched binary resources. If model hooks stop responding after an update, re-run `npm run ide:apply -- --resources "$res"`.

# **Step 4: Add North Mini Code in the Browser Proxy Manager**

## **Important UI Clarification**

Inside Google Antigravity IDE, there is **no** "Custom Models" configuration panel under `Settings -> Models` (that menu is exclusive to the standalone desktop client). Custom models are managed exclusively through the **local proxy web manager**.

When executing `npm run proxy:start -- --open`, your default browser should automatically open the manager interface. If it does not open, check status or open the interface manually:

```
npm run proxy:status
```

*(Default address is typically `http://127.0.0.1:50999`)*

## **Configuration Fields**

Populate the proxy dashboard with the exact values below:

| Field | Configuration Value |
| :---- | :---- |
| **Provider / API Format** | `OpenAI-compatible (Chat Completions)` |
| **API URL** | `https://api.cohere.com/compatibility/v1/chat/completions` |
| **API Key** | *Your active Cohere API key* |
| **Provider model ID** | `north-mini-code-1.0` |
| **Display name** | `North Mini Code` |

Click **Test connection** to validate handshake and quota status, then click **Save model**.

# **Step 5: Select North Mini Code in Antigravity IDE**

1. Complete the Google authentication prompt inside the IDE if requested upon startup.  
2. Open the **Chat / Agent** panel from the primary sidebar.  
3. Locate the model picker dropdown directly above or within the prompt input field.  
4. Select **North Mini Code** (`north-mini-code-1.0`).  
5. **Cache Refresh:** If the model does not appear in the dropdown list, invoke the command palette via `Ctrl+Shift+P`, type **Developer: Reload Window**, and press Enter.

# **Step 6: Handling Sandbox Network Restrictions (GitHub MCP Server)**

## **Why Outbound Network Calls Fail**

Unlike running terminal agents such as OpenCode, Antigravity IDE isolates chat agents inside a secure execution sandbox. Outbound network sockets to external domains are restricted by default, causing tasks requiring direct web access to fail with errors such as:

```
cannot resolve external domains like github.com
```

## **Solution: Connect the GitHub MCP Server**

Model Context Protocol (MCP) servers run outside the execution sandbox on the host OS, relaying structured responses back to the model.

### **1\. Generate GitHub Personal Access Token (PAT)**

Navigate to **GitHub \-\> Settings \-\> Developer settings \-\> Personal access tokens \-\> Tokens (classic)**. Generate a new token with the `repo` scope (add `read:org` if accessing private enterprise repositories).

### **2\. Locate the MCP Configuration File**

If the graphical MCP Store / More Actions (...) menu is missing in your IDE build, modify the global configuration file directly. Locate it in PowerShell:

```
Get-ChildItem "$env:USERPROFILE\.gemini" -Recurse -Filter "*mcp*"
```

Typical Windows paths include:

* `%USERPROFILE%\.gemini\antigravity\mcp_config.json`  
* `%USERPROFILE%\.gemini\config\mcp_config.json`

### **3\. Update `mcp_config.json`**

Insert the GitHub MCP runner specification under `mcpServers`:

```
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_YOUR_TOKEN_HERE"
      }
    }
  }
}
```

### **4\. Reload IDE Environment**

Reload the editor via `Ctrl+Shift+P` \-\> **Developer: Reload Window**, or restart the instance from PowerShell using `npm run ide:launch -- --resources "$res"`.

### **5\. Verify Tool Usage**

Open a fresh chat session with **North Mini Code** selected and explicitly instruct it to employ the MCP connector:*"Using the GitHub MCP server tools, check whether any repositories under `your-username` contain COBOL."*

## **Windows MCP Stdio Diagnostic Test**

If the MCP client fails to connect or tool calls hang indefinitely, verify that the Node package executes correctly in the Windows stdio environment:l  
\$env:GITHUB\_PERSONAL\_ACCESS\_TOKEN="ghp\_YOUR\_TOKEN\_HERE"  
npx \-y @modelcontextprotocol/server-github

```

If the command initializes without thrown module errors or syntax exceptions, the MCP server is operating properly.

## Alternative: OpenCode in the Integrated Terminal

For unrestricted network lookups, raw terminal agent workflows, and access to the native evaluation harness Cohere used during training for North Mini Code, run **OpenCode** directly inside Antigravity IDE's integrated terminal panel (`Ctrl+\``). This allows running unrestricted CLI-level agents alongside the GUI chat panel.
```

