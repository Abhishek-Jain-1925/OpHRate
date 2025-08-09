# 🚀 OpHRate : My First MCP Project — Setup & Usage Guide

This guide walks you through creating your first **Model Context Protocol (MCP)** server in Python and connecting it with **MCP Inspector** to interact with your tools and resources.
Features include employee record management, leave application and approval workflows, and basic HR functionality. Built as part of my first MCP project.

---

## 📦 Prerequisites

Make sure you have the following installed:

- **Python 3.10+**  
- **Node.js** & **npm**  
- **uv** package manager  
- **MCP** Python library  

---

## 🛠 Step 1 — Create and Prepare the Project

```bash
# Create and enter your project directory
mkdir my-first-mcp-project
cd my-first-mcp-project

# Create Python virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install MCP and uv
pip install mcp
pip install uv
pip install mcp[cli]
```

---

## 📄 Step 2 — Add Your MCP Server Code

- Copy your `main.py` MCP server file into this directory.
- This will be your **first MCP server implementation**.

---

## 🖥 Step 3 — Install Node.js (for MCP Inspector)

Check if Node.js is installed:

```bash
node -v
```

If not installed (Ubuntu):

```bash
sudo apt-get install nodejs -y
```

Verify installation:

```bash
node -v
npx -v
npm -v
```

---

## 🚀 Step 4 — Run the MCP Server

From inside your virtual environment:

```bash
uv run --active mcp dev main.py
```

You should see output similar to:

```
Starting MCP inspector...
⚙️ Proxy server listening on 127.0.0.1:6277
🔑 Session token: 77b0535297efb94d4355d120d35cdaaa8d2b9ebef7292e1c6abec23aa50e3480
Use this token to authenticate requests or set DANGEROUSLY_OMIT_AUTH=true to disable auth

🔗 Open inspector with token pre-filled:
   http://localhost:6274/?MCP_PROXY_AUTH_TOKEN=77b0535297efb94d4355d120d35cdaaa8d2b9ebef7292e1c6abec23aa50e3480

🔍 MCP Inspector is up and running at http://127.0.0.1:6274 🚀
```

---

## 🧩 Step 5 — Connect via MCP Inspector

1. Open MCP Inspector in your browser:  
   ```
   http://127.0.0.1:6274
   ```

2. **Change Transport Type**  
   On the left panel, set:
   ```
   STDIO
   ```

3. **Set the Command**
   ```
   uv
   ```

4. **Set the Arguments**
   ```
   run --with mcp mcp run main.py
   ```

5. **Set Environment Variables** (optional but recommended if using a venv):
   ```
   VIRTUAL_ENV=/your/virtual/env/path/MCP/venv
   PATH=/your/installed/path/MCP/venv/bin:${PATH}
   ```

6. **Make Your Script Executable**  
   ```bash
   chmod +x /home/josh/JOSH/MCP/my-first-mcp-project/main.py
   ```

7. **Add Proxy Session Token**  
   - Copy the `MCP_PROXY_AUTH_TOKEN` shown in your MCP server output.
   - Paste it into MCP Inspector under **Configuration → Proxy Session Token**.
   - Click **Connect**.

---

## 🎉 Step 6 — Start Exploring!

- You are now connected to your **MCP Client ↔ MCP Server**.
- Interact with tools, run functions, and explore your first MCP project.

---

## 📝 Notes

- Keep your **`MCP_PROXY_AUTH_TOKEN`** private — it’s your access key.
- If you get schema validation errors in tools (e.g., integer vs string mismatch), update your code or schema to match the expected format.
- Use `uv run --active` to ensure the server runs inside your active environment.

---

## 💡 Example Tool Output Fix

If your schema return a string like:

```python
return "E001 has 18 leave days remaining."
```

---

## 🏆 Happy Coding!

Now you can build, run, and test your MCP tools with ease.  
Unleash the power of **Model Context Protocol** and enjoy experimenting with custom tools and integrations!

---
