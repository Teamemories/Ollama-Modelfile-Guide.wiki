## FROM

> `FROM` specifies the base model to customize.

**Using an existing model:**

```dockerfile
FROM llama3.2
```

**Using a GGUF file:**

```dockerfile
FROM ./model.gguf
```

**Using a Safetensors model:**

```dockerfile
FROM ./model-directory
```

### Advanced FROM Usage

`FROM` can refer to an installed Ollama model, a local GGUF file, or a supported Safetensors model directory. Local paths may be absolute or relative to the directory containing the `Modelfile`.

**Importing a split GGUF model**

Some GGUF models are distributed as multiple shard files. Keep the original shard filenames together and use a wildcard that matches every shard:

```dockerfile
FROM ./model-*.gguf
```

The wildcard must match all parts of the split model. A pattern that misses one or more shards will leave the model incomplete and may cause the import to fail.

**Using a Safetensors directory from the current directory**

If the `Modelfile` is located in the same directory as the Safetensors model files, the current directory can be used as the source:

```dockerfile
FROM .
```

> **Note:** Ollama imports GGUF files as supplied; it does not quantize them during import. Prepare and quantize GGUF weights before importing when quantization is required.

---