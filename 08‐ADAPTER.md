## ADAPTER

> **Compatibility warning:** The current Ollama API marks the Modelfile adapter field as deprecated and states that LoRA adapters are no longer supported. This section is retained for legacy reference; do not assume that this instruction works in current releases.

`ADAPTER` was historically used to apply an adapter to a base model, including adapters produced through fine-tuning methods such as LoRA and QLoRA.

```dockerfile
FROM llama3.2

ADAPTER ./my-lora-adapter
```

---