## TEMPLATE

> `TEMPLATE` defines the structure of the prompt sent to the model.

> Ollama uses **Go template syntax** for templates.

| Variable          | Description                |
| :---------------- | :------------------------- |
| `{{ .System }}`   | System Prompt              |
| `{{ .Response }}` | Place to Generate Response |
| `{{ .Prompt }}`   | User Prompt                |

> The exact template format depends on the model architecture and its expected conversation format.

---