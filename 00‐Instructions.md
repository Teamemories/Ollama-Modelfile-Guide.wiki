## Modelfile Instructions

| Instruction  | Application                                  |
| :----------: | :------------------------------------------- |
|    `FROM`    | Specify the base model                       |
| `PARAMETER`  | Set generation and runtime parameters       |
|  `TEMPLATE`  | Define the prompt structure                  |
|   `SYSTEM`   | Define the system prompt                     |
|  `LICENSE`   | Specify the model's license                  |
|  `MESSAGE`   | Define example conversation history         |
|  `DRAFT`     | Specify local draft-model weights            |
|  `PARSER`    | Select an output parser                      |
| `RENDERER`  | Select a prompt renderer                     |
|  `ADAPTER`   | Legacy adapter instruction; see its warning |
| `CAPABILITY` | Declare an additional model capability      |
|  `REQUIRES`  | Specify the minimum Ollama version          |

> **Syntax notes:** Modelfile instruction keywords are case-insensitive, and instructions may appear in any order. `FROM` is conventionally placed first for readability. Values, parameter names, model identifiers, and `MESSAGE` roles should retain their documented spelling; the `MESSAGE` roles are `system`, `user`, and `assistant`.

---