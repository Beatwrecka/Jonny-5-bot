# Jonny's Lab: Hermes Agent Installation Guide

This guide provides step-by-step instructions for installing and configuring your tailored Hermes Agent on your 2019 MacBook Pro (macOS Sequoia 15.7.5).

---

## 1. Prerequisites
- **Python 3.11+**: Installed via [python.org](https://www.python.org/) or `brew install python@3.11`.
- **uv**: The fast Python package manager. Install with:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- **Blender**: Installed in `/Applications/Blender.app`.

---

## 2. Transfer & Initialization
1.  **Transfer**: Move this `hermes-agent` folder to your new Mac (e.g., to `~/Programming/hermes-agent`).
2.  **Environment Setup**:
    ```bash
    cd ~/Programming/hermes-agent
    chmod +x setup-hermes.sh
    ./setup-hermes.sh
    ```
3.  **Activate Virtual Env**:
    ```bash
    source venv/bin/activate
    ```

---

## 3. Configuration & Secrets
1.  **Run Setup Wizard**:
    ```bash
    python -m hermes_cli.main setup
    ```
    *This will prompt you for your API keys (Anthropic, OpenAI, etc.).*
2.  **Identity Setup**: 
    Copy the pre-configured [SOUL.md](docker/SOUL.md) to your local config:
    ```bash
    cp docker/SOUL.md ~/.hermes/SOUL.md
    ```

---

## 4. Skills & Personalization
- **Jonny's Lab Docs**: I have already placed your core architecture files in `knowledge/jonnys-lab/`.
- **Blender Skill**: I have created a template in `knowledge/skills/blender_skill.md`. You can ask Hermes: 
  > "Read the Blender skill in knowledge/skills/ and help me create a 3D mock-up."
- **ADHD Support**: Start asking Hermes to "Help me break down this project into small steps" to trigger its executive function persona.

---

## 5. Connecting Messaging (Telegram/WhatsApp)
1.  **Telegram**: Add your `TELEGRAM_BOT_TOKEN` to `~/.hermes/.env`.
2.  **WhatsApp**: Follow the `hermes whatsapp --setup` flow if needed.
3.  **Start Gateway**:
    ```bash
    python -m gateway.run
    ```

---

## Troubleshooting
- **OS Version**: Since you are on Sequoia 15.7.5, most tools will work natively. If you encounter missing dependencies for multimedia, run `brew install ffmpeg`.
- **Permissions**: Ensure `.env` is owner-only: `chmod 600 ~/.hermes/.env`.
