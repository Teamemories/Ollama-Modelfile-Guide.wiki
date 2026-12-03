# Ollama Modelfile: Comprehensive Configuration Guide

---

## Table of Contents

- [Modelfile Instructions](#modelfile-instructions)
- [FROM](#from)
  - [Advanced FROM Usage](#advanced-from-usage)
- [PARAMETER: Generation and Runtime Parameters](#parameter-generation-and-runtime-parameters)
  - [Sampling Parameters](#sampling-parameters)
  - [Repetition Parameters](#repetition-parameters)
  - [Mirostat Parameters](#mirostat-parameters)
  - [Context and Generation Parameters](#context-and-generation-parameters)
  - [Runtime Parameters](#runtime-parameters)
  - [Deprecated Parameters](#deprecated-parameters)
- [TEMPLATE](#template)
- [SYSTEM](#system)
- [MESSAGE](#message)
- [DRAFT](#draft)
- [PARSER and RENDERER](#parser-and-renderer)
- [ADAPTER](#adapter)
- [LICENSE](#license)
- [CAPABILITY](#capability)
- [REQUIRES](#requires)
- [Building, Running, and Inspecting Models](#building-running-and-inspecting-models)
- [References](#references)

## References

- [Ollama Modelfile Reference](https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx)
- [Ollama: Importing Models](https://github.com/ollama/ollama/blob/main/docs/import.mdx)
- [Ollama Modelfile Parser](https://github.com/ollama/ollama/blob/main/parser/parser.go)
- [Ollama Create Command Implementation](https://github.com/ollama/ollama/blob/main/cmd/create_safetensors.go)
- [Ollama API Types](https://github.com/ollama/ollama/blob/main/api/types.go)
- [llama.cpp Sampling Documentation](https://github.com/ggml-org/llama.cpp/blob/master/examples/main/README.md)

> Ollama's Modelfile syntax and supported options evolve over time. Check the official reference and the source code for the exact Ollama version installed on your system before relying on version-sensitive features.

---