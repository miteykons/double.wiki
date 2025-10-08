# 🧠 SGR Deep Research

> **Production-ready Schema-Guided Reasoning for automated research**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![OpenAI Compatible](https://img.shields.io/badge/OpenAI-Compatible-green.svg)](https://openai.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)

---

## 🚀 What is SGR Deep Research?

SGR Deep Research is an **agent-driven research system** that uses **Schema-Guided Reasoning (SGR)** to automate complex research tasks. Unlike traditional AI agents that struggle with decision-making, SGR forces structured reasoning, making it reliable even with smaller language models.

### ✨ Key Features

- 🤖 **Multiple Agent Types** - SGR, Function Calling, and Hybrid approaches
- 🔍 **Real-time Web Search** - Powered by Tavily API
- 📊 **Structured Reasoning** - Step-by-step decision making
- 🌐 **OpenAI-Compatible API** - Drop-in replacement for OpenAI
- 📝 **Automatic Reports** - Comprehensive research reports with citations
- 🔄 **Agent Interruption** - Clarification and refinement support
- 🐳 **Docker Ready** - Easy deployment and scaling

---

## 🎯 Quick Start

### 1. Installation
```bash
# Clone the repository
git clone https://github.com/miteykons/double.git
cd double

# Install dependencies
pip install -e .

# Configure API keys
cp src/config.yaml.example config.yaml
# Edit config.yaml with your API keys
```

### 2. Run the Server
```bash
# Start the research server
python -m sgr_deep_research

# Server will be available at http://localhost:8010
```

### 3. Make Your First Research Request
```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8010/v1",
    api_key="dummy"
)

response = client.chat.completions.create(
    model="sgr-agent",
    messages=[{"role": "user", "content": "Research AI market trends 2024"}],
    stream=True
)

for chunk in response:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

---

## 📚 Documentation

### 🏠 **Getting Started**
- [Quick Start Guide](🚀-SGR:-Quick-Start) - Get up and running in minutes
- [Configuration](⚙️-SGR:-Configuration) - Setup and configuration options
- [Agent Types](📊-SGR:-Summary-table) - Understanding different agent approaches

### 🔧 **Development**
- [API Reference](🔌-SGR:-Description-API) - Complete API documentation
- [Integration Examples](📚-SGR:-Integration-&-Examples) - Code examples and tutorials
- [Agent Workflow](📊-SGR:-Agent's-Workflow) - How agents process research tasks

### 🧠 **Advanced Topics**
- [SGR vs Function Calling](🧠-SGR-vs-Function-Calling:-When-to-Use-Each-Approach) - When to use each approach
- [Demonstration](👀-SGR:-Demonstration) - Live examples and demos
- [Future Development](🚀-SGR:-Future-Development-Plans) - Roadmap and upcoming features

---

## 🎮 Try It Live

### Web Interface
Experience SGR Deep Research through our interactive web interface:

[![Web Interface Demo](https://github.com/user-attachments/assets/9e1c46c0-0c13-45dd-8b35-a3198f946451)](https://github.com/user-attachments/assets/9e1c46c0-0c13-45dd-8b35-a3198f946451)

### Terminal CLI
See how it works from the command line:

[![Terminal CLI Demo](https://github.com/user-attachments/assets/a5e34116-7853-43c2-ba93-2db811b8584a)](https://github.com/user-attachments/assets/a5e34116-7853-43c2-ba93-2db811b8584a)

---

## 🤝 Community & Support

### 💬 Get Help
- **GitHub Issues** - Bug reports and feature requests
- **Discussions** - Questions and community chat
- **Telegram** - [@sgr-community](https://t.me/sgr-community) - Real-time support

### 🤝 Contribute
We welcome contributions! See our [Contributing Guide](../CONTRIBUTING.md) for details.

### 👥 Team
Built by the **neuraldeep** community with pure enthusiasm:
- **SGR Concept Creator**: [@abdullin](https://t.me/llm_under_hood)
- **Project Coordinator**: [@VaKovaLskii](https://t.me/neuraldeep)
- **Lead Developer**: [@virrius](https://t.me/virrius_tech)
- **API Development**: [Pavel Zloi](https://t.me/evilfreelancer)
- **DevOps**: [@mixaill76](https://t.me/mixaill76)

---

## 🏆 Why SGR Deep Research?

### 🎯 **Solves Real Problems**
- **Local Model Support** - Works with models as small as 4B parameters
- **Reliable Reasoning** - Structured approach prevents hallucination
- **Production Ready** - Built for real-world deployment

### 🔬 **Based on Research**
Inspired by [Schema-Guided Reasoning](https://abdullin.com/schema-guided-reasoning/demo) work from "LLM Under the Hood" community and AI R&D Hub of [TIMETOACT GROUP Österreich](https://www.timetoact-group.at).

### 📊 **Proven Results**
- **15-25% accuracy** improvement over pure Function Calling on small models
- **Deterministic execution** regardless of model size
- **Visible reasoning** - every step is logged and auditable

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](../LICENSE) file for details.

---

## 🌟 Star Us!

If you find SGR Deep Research useful, please give us a ⭐ on GitHub!

---

*Built with ❤️ by the neuraldeep community*