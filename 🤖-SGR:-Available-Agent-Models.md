### Agent Types Overview

| Agent Model            | Description                        |
| ---------------------- | ---------------------------------- |
| `sgr-agent`            | Pure SGR (Schema-Guided Reasoning) |
| `sgr-tools-agent`      | SGR + Function Calling hybrid      |
| `sgr-auto-tools-agent` | SGR + Auto Function Calling        |
| `sgr-so-tools-agent`   | SGR + Structured Output            |
| `tools-agent`          | Pure Function Calling              |

### Models Endpoint

Get the list of available agent models:

```bash
curl http://localhost:8010/v1/models
```
