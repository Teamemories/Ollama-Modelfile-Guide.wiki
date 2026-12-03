## Building, Running, and Inspecting Models

A Modelfile describes how a customized model should be assembled. The Ollama CLI provides the commands used to create that model, run it, and inspect its generated configuration.

### 1. Create a model

Save the configuration in a file named `Modelfile`, then build a model from it:

```bash
ollama create my-custom-model -f ./Modelfile
```

- `my-custom-model` is the name assigned to the resulting model.
- `-f` specifies the path to the Modelfile.

When the Modelfile is in the current directory and is named `Modelfile`, the `-f` option can be omitted:

```bash
ollama create my-custom-model
```

### 2. Run the model

After creation, start an interactive session:

```bash
ollama run my-custom-model
```

### 3. Inspect the generated Modelfile

To display the configuration associated with an existing model:

```bash
ollama show --modelfile my-custom-model
```

This prints a Modelfile representation of the model's configuration. It is useful for examining the template and parameters or creating a new customized model based on an existing one. The displayed file may contain local blob paths and generated details, so review the `FROM` line before reusing it on another machine.

---