# pgremlin Local

Local inference for coding agents, on top of llama.cpp's `llama-server`. It does five
things:

1. **Fit.** Lists every quantisation of a model against your machine: size, whether it
   fits with 20% of RAM kept free, the context and parallel slots that fit beside it, and
   a decode speed predicted by a cost model (labelled as predicted).
2. **Launch.** Prints the `llama-server` command sized for that model on this machine.
   Nothing starts unless you pass `--run`.
3. **Schedule.** A loopback proxy in front of the server: a bounded queue, a KV budget
   checked against free memory, and each call sent to the free slot whose cached prompt
   shares the longest prefix with it. It has not yet beaten `llama-server` alone on
   throughput in a measured workload.
4. **Connect.** Writes the local endpoint into OpenCode, Codex CLI, Continue, Aider, Goose
   or pgremlin; for Cline it prints the settings to enter. Dry run by default.
5. **Check.** A quality gate that measures whether a speed setting changes the model's
   answers against a reference config before the setting is trusted.

It does not replace llama.cpp: it sizes, schedules and checks around it.

This repository holds the downloads and the release notes for each version. The source is
not published here.

## Requirements

- Python 3.11 or newer. The command uses only the standard library.
- A `llama-server` binary from [llama.cpp](https://github.com/ggml-org/llama.cpp), on your
  `PATH` or passed with `--server-bin`, for `launch` and the proxy. `fit` and `connect`
  do not need it.
- Tested on Apple Silicon (an M5 Max Mac, macOS). Other platforms are untested.

## Install

With [uv](https://docs.astral.sh/uv/):

```
uv tool install https://github.com/pgremlin/pgremlin-local/releases/download/v0.1.0/pgremlin_local-0.1.0-py3-none-any.whl
```

Or with pip, in a virtual environment:

```
pip install https://github.com/pgremlin/pgremlin-local/releases/download/v0.1.0/pgremlin_local-0.1.0-py3-none-any.whl
```

Check the download against `SHA256SUMS` on the release page:

```
shasum -a 256 pgremlin_local-0.1.0-py3-none-any.whl
```

## Use

```
pgremlin-local --version
pgremlin-local fit unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF
pgremlin-local launch MODEL [--quant Q] [--run]
pgremlin-local connect AGENT|all --ref MODEL [--write]
pgremlin-local status [--watch SECONDS]
```

`MODEL` is a GGUF path, a folder, an Ollama name (`qwen3-coder:30b`) or a Hugging Face
repository id. `fit` on a Hugging Face id reads the repository's file list and one GGUF
header over the network; it downloads no weights.

Without a measured profile of your machine, `fit` reads RAM from the OS and assumes the
memory and SSD bandwidths, and says so in its output. The profile is read from
`$PGREMLIN_LOCAL_RESULTS`, else `./results`, else `~/.cache/pgremlin-local`.

## Status

Early. Expect the command line to change. See each release's notes for what was tested
and how.

## Licence

From 0.1.0, the Functional Source License 1.1, ALv2 Future License (`LICENSE.md`): free
for any purpose except a competing commercial product, and each version becomes Apache 2.0
two years after its release. `NOTICE` has the details and the third-party software it
works with.

- Product: https://pgremlin.com
