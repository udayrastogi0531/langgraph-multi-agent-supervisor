# LangGraph Multi-Agent Supervisor with Human-in-the-Loop

An elegant, state-of-the-art implementation of the **Multi-Agent Supervisor Pattern** built with [LangGraph](https://github.com/langchain-ai/langgraph) and [LangChain](https://github.com/langchain-ai/langchain). This system manages conversation routing, orchestrates specialized agents, and implements a custom **Human-in-the-loop (HITL)** approval flow to resolve missing parameters dynamically.

---

## 🌟 Key Features

- **Supervisor Routing**: Central orchestrator LLM dynamically routes work to specialized child agents or handles terminal states.
- **Specialized Agents**:
  - **City Agent**: Uses custom tools to resolve random cities for a country name.
  - **Weather Agent**: Predicts weather of a city for a given season.
- **Human-in-the-loop State Machine**: Pauses agent execution to prompt users for missing inputs (e.g. country name or season) and seamlessly resumes execution once information is gathered.
- **Checkpointing**: Full conversation memory state persistence with `MemorySaver` allowing conversational history tracking and resume capability.
- **Multi-LLM Integration**: Configurations prepared for OpenAI (`gpt-4o-mini`), Google GenAI (`gemini-1.5-flash`), and Anthropic (`claude-3-5-haiku`).

---

## 📐 Architecture & State Flow

The following Mermaid diagram visualizes the StateGraph flow, including conditional routers and human-in-the-loop transition states:

```mermaid
graph TD
    %% Style configs
    classDef startEnd fill:#f9f,stroke:#333,stroke-width:2px;
    classDef supervisorNode fill:#85C1E9,stroke:#333,stroke-width:1px;
    classDef agentNode fill:#82E0AA,stroke:#333,stroke-width:1px;
    classDef humanNode fill:#F5B041,stroke:#333,stroke-width:1px;
    classDef decisionNode fill:#ECE5B6,stroke:#333,stroke-dasharray: 5 5;

    START((START)):::startEnd --> StartDecision{start_state}:::decisionNode
    StartDecision -->|human_approval = False| Supervisor[supervisor_node]:::supervisorNode
    StartDecision -->|human_approval = True| Human[human_node]:::humanNode

    %% Supervisor routes
    Supervisor --> SupervisorDecision{Router LLM Output}:::decisionNode
    SupervisorDecision -->|city| City[city_node]:::agentNode
    SupervisorDecision -->|weather| Weather[weather_node]:::agentNode
    SupervisorDecision -->|FINISH / __end__| END((END)):::startEnd
    SupervisorDecision -->|CHAT-WITH-USER / TASK-X-DONE| Human

    %% City Node Flow
    City --> CityAgentResult{Agent Output}:::decisionNode
    CityAgentResult -->|CHAT-WITH-USER| SetHumanCity[Set block_signal=city & human_approval=True]
    SetHumanCity --> Human
    CityAgentResult -->|Success / Back to Orchestrator| Supervisor

    %% Weather Node Flow
    Weather --> WeatherAgentResult{Agent Output}:::decisionNode
    WeatherAgentResult -->|CHAT-WITH-USER| SetHumanWeather[Set block_signal=weather & human_approval=True]
    SetHumanWeather --> Human
    WeatherAgentResult -->|Success / Back to Orchestrator| Supervisor

    %% Human Node Flow
    Human --> HumanDecision{human_state_node}:::decisionNode
    HumanDecision -->|AIMessage with ToolCalls| ToolMessage[HumanToolMessage]:::humanNode
    HumanDecision -->|Not a HumanMessage| END
    HumanDecision -->|Else / Wait Input| Human

    %% Tool Message Flow
    ToolMessage -->|Process ToolCall & Set human_approval=False| RouteBack{Go to block_signal}:::decisionNode
    RouteBack -->|city| City
    RouteBack -->|weather| Weather
    RouteBack -->|supervisor| Supervisor
```

---

## 📂 Project Structure

```
├── multi-agent supervisor/
│   └── doc1.ipynb          # Core Jupyter notebook containing all implementations
├── .gitignore              # Version control ignore specifications
├── LICENSE                 # MIT License attribution
└── requirements.txt        # Project package dependencies
```

---

## 🛠️ Setup & Installation

### 1. Prerequisites
- Python 3.11+
- [Git](https://git-scm.com/)

### 2. Installation
Clone the repository and install the dependencies:
```bash
git clone https://github.com/udayrastogi0531/langgraph-multi-agent-supervisor.git
cd langgraph-multi-agent-supervisor
```

Set up a virtual environment:
```bash
python -m venv venv
# On Windows (Powershell)
venv\Scripts\Activate.ps1
# On macOS / Linux
source venv/bin/activate
```

Install requirements:
```bash
pip install -r requirements.txt
```

### 3. Environment Variables
Create a `.env` file in the root of the project and populate your API credentials:
```env
LANGCHAIN_API_KEY="your-langsmith-api-key"
LANGCHAIN_TRACING_V2="true"

OPENAI_API_KEY="your-openai-api-key"
GOOGLE_API_KEY="your-google-api-key"
ANTHROPIC_API_KEY="your-anthropic-api-key"
```

---

## 💻 Code walkthrough

### 🧠 Graph State Schema
The graph state carries custom tracking fields alongside standard message histories:
```python
class State(MessagesState):
    next: str
    human_approval: bool = False
    block_signal: str = ""
```

### 🔀 Supervisor node
Reads the current message state, uses `with_structured_output` to parse the `Router` JSON response, and routes control:
- **`CHAT-WITH-USER`**: Emits a message asking the user for parameters and transitions to `human`.
- **`FINISH`**: Ends the graph.
- **Otherwise**: Dispatches control to the target agent worker node.

### 👥 Worker nodes
- **City Node**: Calls `city_agent` with the `generate_city` tool to pick a city for the specified country. If details are missing, it sends a `CHAT-WITH-USER` message block signal.
- **Weather Node**: Calls `weather_agent` with the `predict_weather` tool. If the season or city name is missing, it raises the `CHAT-WITH-USER` interrupt.

---

## 📜 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

Copyright (c) 2026 Uday Rastogi. All rights reserved.
