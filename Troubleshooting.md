# Troubleshooting

## The status pill is red / a tool says it can't reach Ollama

The tools run in your browser and call Ollama directly, and Ollama blocks browser requests by default. Work through the one-time setup on [[Getting-Started]]:

- **macOS:** `ollama pull qwen2.5`, then `launchctl setenv OLLAMA_ORIGINS "*"`, then restart Ollama (`pkill Ollama; open -a Ollama`) so it takes effect.
- **Linux:** add `Environment="OLLAMA_ORIGINS=*"` under `[Service]` via `systemctl edit ollama.service`, then `sudo systemctl restart ollama`.
- The wildcard is safe locally — Ollama only listens on `localhost`.
- When fixed, the pill reads **`ollama · N models`**; if it's red, the tool shows the exact fix for your platform.

## A JSON-shaped tool behaves erratically

Pull a 7B+ instruct model first (the setup uses `qwen2.5`): the JSON tools want a model that handles strict JSON reliably. Switch models in the tool and retry before assuming a bug.

## What the token meter means

Every tool has a built-in token meter that counts each call and shows the cloud-equivalent cost — i.e. what that brain would cost on a paid API — even though your local run itself costs only electricity.

Back to [[Home]].
