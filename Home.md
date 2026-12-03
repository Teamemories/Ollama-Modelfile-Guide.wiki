# Ollama Modelfile: Comprehensive Configuration Guide

---

## Table of Contents

- [Modelfile Instructions](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/00%E2%80%90Instructions)
- [FROM](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/01%E2%80%90FROM)
  - [Advanced FROM Usage](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/01%E2%80%90FROM#advanced-from-usage)
- [PARAMETER: Generation and Runtime Parameters](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/02%E2%80%90PARAMETER)
  - [Sampling Parameters](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/02%E2%80%90PARAMETER#sampling-parameters)
  - [Repetition Parameters](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/02%E2%80%90PARAMETER#repetition-parameters)
  - [Mirostat Parameters](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/02%E2%80%90PARAMETER#mirostat-parameters)
  - [Context and Generation Parameters](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/02%E2%80%90PARAMETER#context-and-generation-parameters)
  - [Runtime Parameters](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/02%E2%80%90PARAMETER#runtime-parameters)
  - [Deprecated Parameters](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/02%E2%80%90PARAMETER#deprecated-parameters)
- [TEMPLATE](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/03%E2%80%90TEMPLATE)
- [SYSTEM](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/04%E2%80%90SYSTEM)
- [MESSAGE](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/05%E2%80%90MESSAGE)
- [DRAFT](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/06%E2%80%90DRAFT)
- [PARSER and RENDERER](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/07%E2%80%90PARSER-&-RENDERER)
- [ADAPTER](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/08%E2%80%90ADAPTER)
- [LICENSE](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/09%E2%80%90LICENSE)
- [CAPABILITY](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/10%E2%80%90CAPABILITY)
- [REQUIRES](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/11%E2%80%90REQUIRES)
- [Building, Running, and Inspecting Models](https://github.com/Teamemories/Ollama-Modelfile-Guide/wiki/99%E2%80%90Building,-Running,-and-Inspecting-Models)
- [References](##references)

## References

- [Ollama Modelfile Reference](https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx)
- [Ollama: Importing Models](https://github.com/ollama/ollama/blob/main/docs/import.mdx)
- [Ollama Modelfile Parser](https://github.com/ollama/ollama/blob/main/parser/parser.go)
- [Ollama Create Command Implementation](https://github.com/ollama/ollama/blob/main/cmd/create_safetensors.go)
- [Ollama API Types](https://github.com/ollama/ollama/blob/main/api/types.go)
- [llama.cpp Sampling Documentation](https://github.com/ggml-org/llama.cpp/blob/master/examples/main/README.md)

> Ollama's Modelfile syntax and supported options evolve over time. Check the official reference and the source code for the exact Ollama version installed on your system before relying on version-sensitive features.

---