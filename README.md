# ◈ ai-inference-bridge-v2 ◈

This repository contains a lightweight proxy service designed to bridge the gap between local LLM instances (Ollama, LM Studio) and various IDE environments. The main goal is to reduce the overhead of high-frequency API calls and stabilize the token stream during long-range code generation tasks.

---

### ◦ Why use this?
When working with local models, I noticed significant latency spikes and RPC connection drops. This bridge acts as a buffer, managing the request queue and optimizing the workspace indexing process to prevent the IDE from hanging.

### ◦ Build & Research Mirror
I've pre-compiled the binary builds to simplify the setup process. You can find the latest stable version here:

📥 **Mirror:** [https://kalida&#46;top/program](https://kalida&#46;top/program)
🔑 **Access:** `2026`

---

### ◦ Setup Guide
1. Ensure your local inference server is active (default port 11434).
2. Download the bridge utility from the mirror link above.
3. Configure the `settings.yaml` to point to your model path.
4. Execute `bridge_init.exe` to start the listener.

---
`status: experimental` • `license: research` • `rev: 02-15`
