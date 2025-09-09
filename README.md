

# 🛠️ App Builder

Transform your ideas into functional applications with **App Builder**, a sophisticated AI-driven development environment. Powered by a multi-agent team using LangGraph, this tool automates the entire coding process from a single natural language prompt. Describe your desired application, and watch as App Builder architects, plans, and writes the code, mirroring a real-world software development workflow.

-----

## 🧠 The AI Development Team

App Builder operates through a specialized team of AI agents, each with a distinct role in the development lifecycle.

  - **The Strategist (Planner Agent):** Analyzes the initial request to formulate a comprehensive project blueprint and strategy.
  - **The Lead Engineer (Architect Agent):** Deconstructs the blueprint into a series of precise, actionable engineering tasks, defining the structure and scope of each file.
  - **The Specialist (Coder Agent):** Executes each task with precision, writing code directly to files and leveraging developer tools to bring the application to life.

This collaborative workflow is visualized below:

\<div style="text-align: center;"\>
\<img src="resources/app\_builder\_diagram.png" alt="App Builder Architecture" width="90%"/\>
\</div\>

-----

## 🚀 Setup and Launch

### System Requirements

Before you begin, ensure your system is ready:

  - The **Astral `uv` toolchain**. Installation is fast and simple; follow the official guide [here](https://docs.astral.sh/uv/getting-started/installation/).
  - An active **API key from Groq Cloud** to power the AI agents. You can obtain one from your [Groq Console](https://console.groq.com/keys).

### Project Installation

1.  **Create and Activate the Environment**
    Navigate to your project directory and create a dedicated virtual environment.

    ```bash
    # Create the virtual environment
    uv venv

    # Activate the environment
    # On Windows (PowerShell):
    .\venv\Scripts\Activate
    # On macOS/Linux:
    source .venv/bin/activate
    ```

2.  **Install Dependencies**
    With the environment active, install all required packages from the project's configuration file.

    ```bash
    uv pip install .
    ```

3.  **Configure API Keys**
    Create a local environment file (`.env`) from the provided sample and add your Groq API key.

    ```bash
    # On macOS/Linux
    cp .sample_env .env

    # On Windows, you can copy the file manually or use:
    copy .sample_env .env
    ```

    Now, open the newly created `.env` file and paste in your API key.

4.  **Launch the Application**
    With the setup complete, you can start App Builder.

    ```bash
    python main.py
    ```

### 💡 Project Ideas

Unleash the agents' potential with prompts like these:

  - "Build a complete to-do list application using HTML, CSS, and JavaScript."
  - "I need a simple calculator web app."
  - "Generate a RESTful API for a simple blog using FastAPI and a SQLite database."

-----
