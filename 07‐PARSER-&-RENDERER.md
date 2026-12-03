## PARSER and RENDERER

These advanced instructions select Ollama's built-in components for processing a model's chat input and output.

### PARSER

> `PARSER` selects the output parser used to interpret the model's generated stream.

Depending on the selected parser and model family, it can identify and separate ordinary response content, reasoning content, and structured tool calls from the raw generated output.

```dockerfile
PARSER <parser_name>
```

The parser name is implementation-specific. Use a parser name supported by the installed Ollama version and compatible with the model's output format.

### RENDERER

> `RENDERER` selects the component that formats chat messages and tool definitions into the prompt representation expected by the model.

A renderer can handle model-specific message boundaries, role markers, tool definitions, and other prompt-formatting conventions.

```dockerfile
RENDERER <renderer_name>
```

The renderer name is implementation-specific. Use a renderer supported by the installed Ollama version and compatible with the model architecture.

### How PARSER and RENDERER Work Together

- `RENDERER` formats the input conversation before it is sent to the model.
- `PARSER` interprets the model's generated output as it is streamed back.
- When both are configured, Ollama can use a model-family-specific chat path instead of relying solely on a generic Go template or the template embedded in a GGUF file.

Example structure:

```dockerfile
FROM <base_model>
RENDERER <renderer_name>
PARSER <parser_name>
```

> **Important:** These are advanced, version-sensitive settings. The available names are determined by Ollama's built-in implementations. Do not copy arbitrary parser or renderer names from another model; inspect the model's configuration and verify compatibility first.

---