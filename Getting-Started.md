# Getting started — one-time setup (every tool needs this)

The tools run in your browser and call Ollama directly. Ollama blocks browser requests by default, so you have to let it through **once**:

**macOS**

```bash
ollama pull qwen2.5                    # a 7B+ instruct model; the JSON tools want this
launchctl setenv OLLAMA_ORIGINS "*"    # let the browser reach Ollama
pkill Ollama; open -a Ollama           # restart so it takes effect
```

**Linux**

```bash
ollama pull qwen2.5
systemctl edit ollama.service          # add the line below under [Service]
#   Environment="OLLAMA_ORIGINS=*"
sudo systemctl restart ollama
```

The wildcard is safe locally — Ollama only listens on `localhost`. Now open any tool. The status pill should read **`ollama · N models`**; if it's red, the tool shows the exact fix.

Back to [[Home]].
