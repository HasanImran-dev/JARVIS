Markdown
# ⚡ JARVIS-ULTRON AGENT HQ (v17.0 Turbo Pro-Coder)

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-06B6D4?style=flat-square)
![CustomTkinter](https://img.shields.io/badge/GUI-CustomTkinter%202D%20Sim-F43F5E?style=flat-square)
![DeepSeek & Ollama](https://img.shields.io/badge/Brain-DeepSeek%20V3%20%7C%20Ollama-10B981?style=flat-square)
![License MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)

An open-source **6-Agent AI Swarm Orchestrator & 2D Isometric Virtual Office** built with Python, CustomTkinter, SQLite WAL memory, and OpenAI-compatible tool calling (DeepSeek V3 / local Ollama).

JARVIS bridges the gap between heavy terminal-only multi-agent frameworks and simple voice scripts by combining a live 2D visual control hub, hands-free voice interaction, and sandboxed local code/system execution on standard consumer hardware.

---

## ✨ Key Features

- **6-Agent Swarm Orchestration:** Dynamic task routing across specialized sub-agents for coding, research, system operations, and planning.
- **2D Isometric Virtual Office GUI:** Real-time visual agent workspace built with `CustomTkinter` so you can watch agents collaborate and execute tasks live.
- **Hybrid Cloud & Local Brain:** Seamless switching between local privacy-first inference (`Ollama` / `llama3.1`) and cloud reasoning (`DeepSeek V3`) via OpenAI-compatible endpoints.
- **Persistent SQLite WAL Memory:** Concurrent, crash-safe conversation and task state storage using SQLite Write-Ahead Logging.
- **Hands-Free Voice Pipeline:** Optional speech-to-text input and spoken TTS feedback for continuous desktop interaction.
- **Safe-by-Default Execution:** Ships with `SAFE_MODE="true"` and shell/Python execution disabled out of the box until explicitly enabled by the user.

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone [https://github.com/HasanImran-dev/JARVIS.git](https://github.com/HasanImran-dev/JARVIS.git)
cd JARVIS
2. Install Dependencies
Bash
pip install -r requirements.txt
3. Configure Environment Variables
Copy the example environment template and add your preferred model settings:

Bash
cp .env.example .env
Edit .env to choose between local Ollama (default) or DeepSeek Cloud:

Code snippet
DEEPSEEK_API_KEY="your_deepseek_api_key_here"
DEEPSEEK_BASE_URL="[https://api.deepseek.com](https://api.deepseek.com)"

DEFAULT_ENGINE="ollama:llama3.1"
OLLAMA_BASE_URL="http://localhost:11434/v1"

SAFE_MODE="true"
ALLOW_SHELL_EXECUTION="false"
ALLOW_PYTHON_EXECUTION="false"
VOICE_ENABLED="false"
4. Launch JARVIS
Bash
python main.py
🗺️ Roadmap
[ ] Modular plugin API for registering custom tools without modifying main.py

[ ] Cross-platform audio driver improvements for Windows and Linux

[ ] Automated unit test suite for sandboxed command execution

[ ] Pre-packaged standalone releases

🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to fork the repository, create a feature branch, and open a Pull Request.

📄 License
Distributed under the MIT License. See LICENSE for more information.
