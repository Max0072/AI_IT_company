# AI IT Company - Experimental AI Development Assistant

**Requirements:** Python 3.8+, OpenAI API key  
**Built with:** LangGraph, OpenAI GPT models  
**License:** MIT

A work-in-progress AI assistant that attempts to help with software development using a team of AI agents. Each agent handles different parts of the development process, though results may vary.

## Features

- **Product Management**: Tries to gather project requirements through conversation
- **Project Planning**: Attempts to generate technical specs and break down tasks
- **Team Leadership**: Routes tasks between different AI agents
- **Smart Routing**: Decides which agent should handle which task
- **Code Validation**: Basic code review and testing (when it works)
- **Auto-fixing**: Attempts to fix errors it finds
- **Project Building**: Tries to compile and run the generated code

## Architecture

The system is built using **LangGraph** and follows a state-based workflow with specialized AI agents:

```mermaid
graph TD
    A[Product Manager] --> B[Project Manager]
    B --> C[Team Lead]
    C --> D[Coding Router]
    D --> E[Validator]
    E --> F{Validation Check}
    F -->|Success| G[Build Project]
    F -->|Failure| H[Auto Fixer]
    H --> D
    G --> I[End]
```

### AI Agent Roles

| Agent | Responsibility | Model |
|-------|---------------|-------|
| **Product Manager** | Requirements gathering, client interaction | GPT-4o |
| **Project Manager** | Technical planning, MVP specification | GPT-4o |
| **Team Lead** | Task coordination, agent assignment | GPT-4o |
| **Coding Router** | Dynamic task routing to specialists | GPT-4o |
| **Validator** | Code review, testing, quality assurance | GPT-4o |
| **Auto Fixer** | Error resolution, code optimization | GPT-o3-mini |
| **Builder** | Project compilation, deployment | GPT-o1 |

## Quick Start

### Prerequisites

- Python 3.8+
- OpenAI API key
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Ai-IT-company.git
   cd Ai-IT-company
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   # Create a .env file
   echo "OPENAI_API_KEY=your_openai_api_key_here" > .env
   ```

4. **Run the application**
   ```bash
   python main.py
   ```

## Usage

1. **Start the Program**: Run `python main.py`
2. **Describe Your Project**: Chat with the Product Manager agent about what you want to build
3. **Wait and See**: The agents will try to turn your idea into code
4. **Check the Results**: See what the agents came up with (debugging may be required)
5. **Hope for the Best**: Sometimes you get working code, sometimes you don't


## Configuration

Set your OpenAI API key in a `.env` file:
```
OPENAI_API_KEY=your_openai_api_key_here
```

## Project Structure

```
Ai-IT-company/
├── config/
│   ├── config.py          # API and model configuration
│   ├── prompts.py         # Agent prompt templates
│   └── states.py          # LangGraph state definitions
├── nodes/
│   ├── autofixer.py       # Error resolution agent
│   ├── builder.py         # Project compilation agent
│   ├── coding_router.py   # Task routing logic
│   ├── product_manager.py # Requirements gathering
│   ├── project_manager.py # Technical planning
│   ├── team_lead.py       # Task coordination
│   └── validator.py       # Code validation
├── texts/
│   ├── agents.json        # Agent configurations
│   ├── product_description.md
│   ├── project_description.md
│   └── prompts.json
├── main.py               # Application entry point
└── requirements.txt      # Python dependencies
```

## Experimental Features

- Agents that sometimes work together (emphasis on sometimes)
- Support for various programming languages (with mixed results)
- Error recovery that occasionally works
- Progress updates that may or may not be accurate
- Testing features that are still being tested

## Acknowledgments

- **LangGraph** for the powerful agent orchestration framework
- **OpenAI** for providing advanced language models
- **LangChain** ecosystem for AI application development tools

---

