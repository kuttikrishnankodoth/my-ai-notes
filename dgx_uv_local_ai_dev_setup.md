# 🚀 DGX Spark: Local AI Developer Setup

This guide covers the end-to-end workflow to initialize a fresh project on the NVIDIA DGX Spark, serve a local Llama 3.1 model, and connect via a secure SSH tunnel from a Mac.

---

## 1. Remote Connection (Mac to DGX)

Establish a secure bridge to your DGX. This maps the remote Jupyter port to your local machine so you can access the interface via `localhost` in your local browser.

```bash
# Run on your Mac terminal
# Replace <REMOTE_IP> with your DGX IP address (e.g., Tailscale IP)
ssh -L 8888:localhost:8888 <USER>@<REMOTE_IP>
```

## 2. Project Initialization (DGX)

Follow these steps to create a reproducible environment using `uv`. This ensures your dependencies are isolated from the system Python.

```bash
# Create workspace
mkdir -p ~/Projects/lang-chain
cd ~/Projects/lang-chain

# Initialize uv project
uv init

# Add essential AI & environment tools
uv add jupyterlab ipykernel langchain-openai python-dotenv

# Register the local virtual environment as a Jupyter kernel
uv run python -m ipykernel install --user --name=langchain-dev --display-name "Python (LangChain-Dev)"
```

## 3. Launching the Environment

Start the Jupyter server within the isolated project context. The `--no-browser` flag is used since the server is running on the remote DGX and we are accessing it via the tunnel created in Step 1.

```bash
# Ensure you are in the project folder
uv run jupyter lab --no-browser --port=8888 --ip=0.0.0.0
```

## 4. Notebook Configuration

Use these "Magics" in your first Jupyter cells to finalize your local NIM connectivity and environment variables.

### Cell 1: Environment Setup

```python
# Install python-dotenv if missing (using shell escape)
!uv pip install python-dotenv
```

### Cell 2: Configure Local NIM Endpoint

```python
%%writefile .env
# Replace <REMOTE_IP> with your DGX IP address
OPENAI_API_BASE=http://<REMOTE_IP>:8000/v1
OPENAI_API_KEY=not-used
```

## 5. Connection Verification

Once the `.env` is created, use this snippet in a new cell to verify your connection to the Llama 3.1 model.

```python
import os
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

# Load variables from .env
load_dotenv()

# Initialize the LLM pointing to the local NIM
llm = ChatOpenAI(
    model="meta/llama-3.1-8b-instruct",
    openai_api_key=os.getenv("OPENAI_API_KEY"),
    openai_api_base=os.getenv("OPENAI_API_BASE")
)

# Test invocation
try:
    response = llm.invoke("Hello, verify you are running on the DGX Spark.")
    print(f"Success! Response: \n{response.content}")
except Exception as e:
    print(f"Connection failed: {e}")
```

---

## 📝 Notes

- Ensure the NIM container is running on your DGX before attempting connection verification
- Replace all instances of `<REMOTE_IP>` and `<USER>` with your actual values
- The SSH tunnel must remain active while using Jupyter Lab
