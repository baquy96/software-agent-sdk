# Frequently Asked Questions (FAQ)

This FAQ summarizes the key information from the OpenHands Software Agent SDK README.

---

## General Questions

### Q: What is the OpenHands Software Agent SDK?
**A:** The OpenHands Software Agent SDK is a set of Python and REST APIs for building agents that work with code. It's the engine behind the OpenHands CLI and OpenHands Cloud.

### Q: What can I use the SDK for?
**A:** You can use the SDK for:
- **One-off tasks** - like building a README for your repo
- **Routine maintenance tasks** - like updating dependencies
- **Major tasks** - involving multiple agents, like refactors and rewrites

### Q: Where do agents run?
**A:** Agents can either use the local machine as their workspace, or run inside ephemeral workspaces (e.g., in Docker or Kubernetes) using the Agent Server.

---

## Getting Started

### Q: How do I get started with the SDK?
**A:** Check out the [Getting Started Guide](https://docs.openhands.dev/sdk/getting-started) for installation instructions and detailed setup. You can also explore [examples](https://docs.openhands.dev/sdk/guides/hello-world) to learn more.

### Q: What does a basic SDK usage look like?
**A:** Here's a quick example:

```python
import os
from openhands.sdk import LLM, Agent, Conversation, Tool
from openhands.tools.file_editor import FileEditorTool
from openhands.tools.task_tracker import TaskTrackerTool
from openhands.tools.terminal import TerminalTool

llm = LLM(
    model="anthropic/claude-sonnet-4-5-20250929",
    api_key=os.getenv("LLM_API_KEY"),
)

agent = Agent(
    llm=llm,
    tools=[
        Tool(name=TerminalTool.name),
        Tool(name=FileEditorTool.name),
        Tool(name=TaskTrackerTool.name),
    ],
)

cwd = os.getcwd()
conversation = Conversation(agent=agent, workspace=cwd)
conversation.send_message("Write 3 facts about the current project into FACTS.txt.")
conversation.run()
```

---

## Documentation & Resources

### Q: Where can I find the documentation?
**A:** Visit [https://docs.openhands.dev/sdk](https://docs.openhands.dev/sdk) for:
- [Getting Started Guide](https://docs.openhands.dev/sdk/getting-started) - Installation and setup
- [Architecture & Core Concepts](https://docs.openhands.dev/sdk/arch/overview) - Agents, tools, workspaces, and more
- [Guides](https://docs.openhands.dev/sdk/guides/hello-world) - Hello World, custom tools, MCP, skills, and more
- [API Reference](https://docs.openhands.dev/sdk/guides/agent-server/api-reference/server-details/alive) - Agent Server REST API documentation

### Q: Are there code examples available?
**A:** Yes! The `examples/` directory contains comprehensive usage examples:
- **Standalone SDK** (`examples/01_standalone_sdk/`) - Basic agent usage, custom tools, and microagents
- **Remote Agent Server** (`examples/02_remote_agent_server/`) - Client-server architecture and WebSocket connections
- **GitHub Workflows** (`examples/03_github_workflows/`) - CI/CD integration and automated workflows

---

## Community & Contributing

### Q: How can I contribute to the project?
**A:** For development setup, testing, and contribution guidelines, see [DEVELOPMENT.md](DEVELOPMENT.md).

### Q: How can I connect with the community?
**A:** You can:
- [Join Slack](https://openhands.dev/joinslack) - Connect with the OpenHands community
- Visit the [GitHub Repository](https://github.com/OpenHands/agent-sdk) - Source code and issues
- Read the [Documentation](https://docs.openhands.dev/sdk) - Complete documentation

---

## Citation

### Q: How do I cite this project?
**A:** Use the following BibTeX entry:

```bibtex
@misc{wang2025openhandssoftwareagentsdk,
      title={The OpenHands Software Agent SDK: A Composable and Extensible Foundation for Production Agents}, 
      author={Xingyao Wang and Simon Rosenberg and Juan Michelini and Calvin Smith and Hoang Tran and Engel Nyst and Rohit Malhotra and Xuhui Zhou and Valerie Chen and Robert Brennan and Graham Neubig},
      year={2025},
      eprint={2511.03690},
      archivePrefix={arXiv},
      primaryClass={cs.SE},
      url={https://arxiv.org/abs/2511.03690}, 
}
```

---

## License

### Q: What license is the SDK under?
**A:** The OpenHands Software Agent SDK is released under the MIT License.
