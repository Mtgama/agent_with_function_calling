# 🤖 AI Agent (Multi-Modal)

A professional AI Agent built with **Gradio** and **OpenAI GPT-4o**, featuring multi-modal capabilities including text, image generation, vision analysis, speech synthesis, database operations, web scraping, and safe file system management.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 💬 **Multi-Modal Chat** | Chat interface with support for text and file uploads (images, PDFs, etc.) |
| 🖼️ **Image Generation** | Generate images from text prompts using AI models |
| 👁️ **Vision Analysis** | Analyze uploaded images and answer questions about them |
| 🔊 **Text-to-Speech** | Convert text to audio files with multiple voice options |
| 🌐 **Web Scraping** | Fetch and extract content from websites |
| 🗄️ **Database Operations** | Read from and write to SQLite databases |
| 📁 **Safe File Operations** | Create folders and write files securely within the workspace |
| 🛠️ **Tool Calling** | Automatic multi-step tool execution with planning |

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- OpenAI API key (or compatible API endpoint)

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd <repo-name>

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env and add your API key
```

### Running the Agent

```bash
python test.py
```

The Gradio interface will launch and be accessible at `http://localhost:7860`.

---

## 🔧 Configuration

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your-api-key-here
```

Or set the environment variable directly:

```bash
export OPENAI_API_KEY="your-api-key-here"
```

The agent uses `https://api.gapgpt.app/v1` as the base URL by default. You can modify this in `test.py`:

```python
BASE_URL = 'https://api.gapgpt.app/v1'
```

---

## 🧰 Available Tools

The agent has access to the following tools:

1. **Weather** (`get_city_temp`) - Get current temperature for any city
2. **System Commands** (`run_system_cmd`) - Execute safe shell commands
3. **Folder Creation** (`create_folder`) - Create directories safely within workspace
4. **File Writing** (`write_text_file`) - Write text files safely within workspace
5. **Database Write** (`write_to_db`) - Insert records into SQLite databases
6. **Database Read** (`read_from_db`) - Query SQLite databases
7. **Web Scraping** (`fetch_website`) - Extract content from URLs
8. **Image Generation** (`generate_image`) - Generate images from prompts
9. **Text-to-Speech** (`text_to_speech`) - Convert text to MP3 audio
10. **File Reading** (`read_file_content`) - Read PDF, TXT, and MD files
11. **Image Analysis** (`analyze_image`) - Analyze images with vision AI

---

## 📝 Usage Examples

### Simple Chat
```
User: What is the weather in Tehran?
Agent: [Uses get_city_temp tool] The current temperature in Tehran is 25°C.
```

### Multi-Step Task with Planning
```
User: Create a folder named "project" and write a Python hello world file inside it.
Agent: [Plan: 1. Create folder, 2. Write file]
      [Uses create_folder tool] → Folder created
      [Uses write_text_file tool] → File written
      Done! Created "project/hello.py" with your code.
```

### Image Generation
```
User: Generate an image of Azadi Tower at sunset
Agent: [Uses generate_image tool] → Image generated and displayed in chat
```

### Vision Analysis
```
User: [Uploads image] What do you see in this image?
Agent: [Uses analyze_image tool] This image shows...
```

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Gradio UI     │────▶│   agent_logic    │────▶│   OpenAI API    │
│  (ChatInterface)│     │   (Multi-step)   │     │   (GPT-4o)      │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │
                               ▼
                        ┌──────────────┐
                        │  Tool Loop   │
                        │ (Max 8 rounds)│
                        └──────────────┘
                               │
                               ▼
                        ┌──────────────┐
                        │ Tool Results │
                        │  (Accumulate)│
                        └──────────────┘
```

### Key Components

- **`agent_logic()`** - Main orchestrator that handles multi-turn tool execution
- **`run_tool_call()`** - Safe tool execution with error handling
- **`gradio_history_to_openai_messages()`** - Converts Gradio message format to OpenAI format
- **`image_response()`** - Formats generated images for Gradio chat display

---

## 🛡️ Safety Features

- **Workspace Restriction** - File operations are restricted to the current working directory
- **Path Validation** - `safe_workspace_path()` prevents directory traversal attacks
- **Sandboxed Commands** - System commands run in isolated subprocesses
- **Error Handling** - All tools have comprehensive error handling

---

## 📦 Dependencies

```
openai
gradio
requests
python-dotenv
beautifulsoup4
pypdf
Pillow
```

Install all with:
```bash
pip install openai gradio requests python-dotenv beautifulsoup4 pypdf Pillow
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgments

- Built with [Gradio](https://gradio.app/) for the UI
- Powered by [OpenAI](https://openai.com/) GPT-4o
- Inspired by the LLM Engineering course

---

**Made with ❤️ by Mehrdad**
