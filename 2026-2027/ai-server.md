# Faculty Deploy Server (CPU) and Ready-to-Use CPU Models

The faculty gives the PPI teams one shared server (CPU only, no GPU):

* **Part A, deploy:** you run your own backend (FastAPI, Flask, Node...) on it, and it gets a public address,
  `https://www.scs.ubbcluj.ro/aiinference/N/`, that anyone can open without the VPN.
* **Part B, models:** an open language model, **gpt-oss-20b**, already runs on it. Your app calls it with your team's API key, from home or from the server. Your data stays inside the faculty.

To reach the server itself (SSH, the model's API) you need the faculty VPN.
To **train** a model on a GPU, use the [faculty GPU servers (MLHub)](./gpu-training.md) instead; this server is for running your app.

> **The most important rule: install nothing on the system.** The server is shared by every team.
> Everything you install goes **only into your own venv**, inside your own folder:
> no `sudo`, no `apt`, no `pip install` outside the venv, no `pip install --user`, no `npm install -g`.
> If you need something on the system, ask the professor on MS Teams.

---

# Part A. Deploy your app

## 1. Connect to the faculty VPN

The server is only reachable through the faculty VPN (WireGuard).
The faculty's official guide: [**WireGuard setup (IT manual, cs.ubbcluj.ro)**](https://www.cs.ubbcluj.ro/internal/itmanual/wireguard/wireguard.html).
In short:

1. Open [**https://www.cs.ubbcluj.ro/vpn/**](https://www.cs.ubbcluj.ro/vpn/) and click **Sign in with Microsoft**, with your university account.
2. Generate and download your WireGuard configuration file.
3. Install **WireGuard** from [wireguard.com/install](https://www.wireguard.com/install/) (Windows, macOS, Linux, Android, iOS).
4. In WireGuard: **Import tunnel(s) from file**, choose the downloaded file, then click **Activate**.

> The configuration file is personal. Do not share it and do not commit it to git.

Check that the VPN works (it should answer `{"status":"ok"}`):

```bash
curl http://172.30.249.193:8080/llm/health
```

## 2. Log in to the server (SSH)

| | |
|---|---|
| **Server (IP)** | `172.30.249.193` (only with the VPN on) |
| **Port** | 22 (the SSH default) |
| **User and password** | ask the professor in a **private message on MS Teams** |

* **Windows:** [MobaXterm](https://mobaxterm.mobatek.net/) → **Session → SSH**, Remote host `172.30.249.193`, tick *Specify username* and type the user, then the password when asked.
  The panel on the left (SFTP) is where you drag files from Windows to the server.
* **Linux / macOS / any terminal:**

```bash
ssh <user>@172.30.249.193
```

The account is **shared by all teams**: work only in your own folder. Do not stop, delete or edit other teams' files, sessions or processes.
Do not put the password in git, in code or in screenshots.

## 3. Your working folder

One folder per team, named after your team number. All the examples below are for team 7: replace `7` with your number.

```bash
mkdir -p ~/team7
cd ~/team7
```

Copy your code into it: drag the files in the MobaXterm SFTP panel, or `git clone` your repo.
Copy the code and the data your app needs, not `.venv`, `node_modules` or `__pycache__`: you build those on the server.

## 4. A tmux session

Everything you start in a plain SSH session stops when you close MobaXterm. Inside **tmux**, it keeps running.

```bash
tmux new -s team7                 # first time: a new session named after your team
tmux attach -t team7              # later: go back into it
# leave it running and go out: Ctrl+B, then D
tmux ls                           # all the sessions on the server
```

## 5. Your own venv (install only there)

Inside tmux, in your folder:

```bash
cd ~/team7
python3 -m venv .venv             # once: creates ~/team7/.venv
source .venv/bin/activate         # every time you open a new terminal or tmux window
which python                      # must print .../team7/.venv/bin/python
python -m pip install -r requirements.txt
```

When the venv is active, the prompt starts with `(.venv)`. **Run pip only when you see it.**
To leave the venv: `deactivate`.

Secrets (API keys) go in a `.env` file in your folder, never in git: `chmod 600 .env`.

## 6. Your path and your port

Team N uses the path **`/aiinference/N`** and the port **`9000 + N`**: team 7 has `/aiinference/7` and `9007`, team 12 has `/aiinference/12` and `9012`.
Do not use another team's port.

Your app must answer **on that path** (the server does not cut the prefix) and listen **only on 127.0.0.1**. In FastAPI:

```python
from fastapi import APIRouter, FastAPI
import uvicorn

app = FastAPI()
router = APIRouter(prefix="/aiinference/7")          # your path

@router.get("/health")
def health():
    return {"status": "ok"}

app.include_router(router)

if __name__ == "__main__":
    uvicorn.run(app, host="127.0.0.1", port=9007)    # your port
```

If the app also serves an HTML page, the page must call the API with **relative URLs** (`fetch("predict")`, not `fetch("/predict")`). Then it works both on your laptop and behind `/aiinference/7/`.

## 7. Start the server

In tmux, with the venv active:

```bash
cd ~/team7
source .venv/bin/activate
python -u app.py 2>&1 | tee -a app.log
# then Ctrl+B, D: the app keeps running after you log out
```

`tee -a app.log` shows the log on screen and also appends it to `app.log`. `python -u` writes every line at once.
Check it from the server:

```bash
curl http://127.0.0.1:9007/aiinference/7/health
```

## 8. Open it to the internet: your route in Traefik

Traefik (the reverse proxy) sends `https://www.scs.ubbcluj.ro/aiinference/N/...` to port `9000 + N`. Its routes live in one file shared by all teams, `~/SYSCONFIG/traefik-reverses.yml`.
A broken file breaks **every team's link**, so:

1. Say on MS Teams that you are editing it (one team at a time).
2. **Make a backup first, next to it, with your team's name in it:**

```bash
cp ~/SYSCONFIG/traefik-reverses.yml ~/SYSCONFIG/traefik-reverses.yml.bak-team7
nano ~/SYSCONFIG/traefik-reverses.yml
```

3. Add **only your two blocks**: the router under the existing `routers:` and the service under the existing `services:`. Change nothing else.
If your router is already in the file, only check that the port is yours.

```yaml
http:
  routers:
    # ... other teams: do not touch
    aiinference-7:
      rule: "PathPrefix(`/aiinference/7`)"
      entryPoints: ["web8080"]
      service: ai-svc-7

  services:
    # ... other teams: do not touch
    ai-svc-7:
      loadBalancer:
        servers:
          - url: "http://127.0.0.1:9007"
```

* Spaces only, no tabs; the same indent as the blocks above yours.
* Never a second `http:`, `routers:` or `services:` key.
* Save in nano: Ctrl+O, Enter, then Ctrl+X. Traefik reads the file again by itself.

4. Test from the server:

```bash
curl http://127.0.0.1:8080/aiinference/7/health
```

5. **Your app on the internet:** `https://www.scs.ubbcluj.ro/aiinference/7/` (with the trailing slash). Anyone can open it, without the VPN.
Check that another team's link still works too.

If something breaks, put your backup back at once:

```bash
cp ~/SYSCONFIG/traefik-reverses.yml.bak-team7 ~/SYSCONFIG/traefik-reverses.yml
```

## 9. Stop the app when you no longer need it

The CPU is shared: do not leave heavy apps running for nothing.

```bash
tmux attach -t team7              # back into your session
# Ctrl+C                          # stops the app
tmux kill-session -t team7        # closes the session (only yours!)
```

Leave your route in Traefik: while the app is stopped, the link only shows an error (Bad Gateway). To start again: steps 4, 5 (only `source .venv/bin/activate`) and 7.
tmux does not survive a server restart: after one, start your app again.

### Common problems

| What you see | Usually |
|---|---|
| `404 Not Found` on your link | the app does not use the `/aiinference/N` prefix, or the trailing `/` is missing |
| `502 Bad Gateway` | the app is not running, or it listens on another port |
| `Address already in use` | the app is already running in your tmux session (`tmux attach -t team7`) |
| `ModuleNotFoundError` | the venv is not active: `source .venv/bin/activate` |
| pip says `externally-managed-environment` or `Permission denied` | you are installing outside the venv: activate it first |

---

# Part B. Ready-to-use model on CPU: gpt-oss-20b

The faculty runs an open language model for your projects: **gpt-oss-20b** (OpenAI, open weights), on this same server.
It is free, it speaks the same protocol as the OpenAI API, and your data stays inside the faculty.
You can use it from home while you develop (with the VPN on, step 1), and from your app on the server.

## 10. Get your team's API key

Each team has **one API key**. One member of the team asks the professor for it in a **private message on MS Teams**, with the team number (e.g. *Echipa 7*).

The key is a password:
* Keep it in an **environment variable** or in a `.env` file listed in `.gitignore`.
* **Never** commit it to git and **never** put it in frontend code (anyone can read it in the browser).
* Do not share it with other teams.
* If it leaks, ask for a new one. The old key is disabled.

## 11. Call the model

| | |
|---|---|
| **Base URL** | `http://172.30.249.193:8080/llm/v1` |
| **Model** | `gpt-oss-20b` |
| **Protocol** | OpenAI Chat Completions (any OpenAI library works) |
| **Authentication** | header `Authorization: Bearer <your team key>` |

### Quick test (terminal)

```bash
curl http://172.30.249.193:8080/llm/v1/chat/completions \
  -H "Authorization: Bearer $LLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-oss-20b", "messages": [{"role": "user", "content": "Say hello in Romanian"}]}'
```

### Python

```bash
pip install openai python-dotenv
```

`.env` (add `.env` to `.gitignore`):

```
LLM_BASE_URL=http://172.30.249.193:8080/llm/v1
LLM_API_KEY=ppi-teamX-...
LLM_MODEL=gpt-oss-20b
```

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI(base_url=os.environ["LLM_BASE_URL"], api_key=os.environ["LLM_API_KEY"])

response = client.chat.completions.create(
    model=os.environ["LLM_MODEL"],
    messages=[
        {"role": "system", "content": "You are a helpful assistant. Answer briefly."},
        {"role": "user", "content": "What is a walking skeleton in software?"},
    ],
    timeout=120,
)
print(response.choices[0].message.content)
```

### JavaScript / TypeScript (Node.js backend)

```bash
npm install openai
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: process.env.LLM_BASE_URL,
  apiKey: process.env.LLM_API_KEY,
});

const response = await client.chat.completions.create({
  model: process.env.LLM_MODEL,
  messages: [{ role: "user", content: "What is a walking skeleton in software?" }],
});
console.log(response.choices[0].message.content);
```

### Streaming (show the answer as it is written)

```python
stream = client.chat.completions.create(
    model=os.environ["LLM_MODEL"],
    messages=[{"role": "user", "content": "Explain RAG in three sentences."}],
    stream=True,
)
for chunk in stream:
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

### JSON answers

Ask for JSON in the prompt and add `response_format={"type": "json_object"}`; then read it with `json.loads(...)`.

### More reasoning

The model thinks briefly before it answers (`reasoning_effort: low` by default, which is faster).
For harder questions, ask for more:

```python
client.chat.completions.create(..., extra_body={"chat_template_kwargs": {"reasoning_effort": "medium"}})
```

Because the code only reads `LLM_BASE_URL`, `LLM_API_KEY` and `LLM_MODEL`, you can switch to another provider (or to a local model with Ollama) by changing the `.env` file, without touching the code.

## 12. What to expect

The model runs on CPUs, shared by all teams.

* **Speed:** about 40 tokens/s when you are alone, about 15 tokens/s each when 4 requests run at the same time.
* **Long prompts are slow:** the server reads about 150–190 tokens/s, so a 3,000-token prompt waits about 20 s before the answer starts. Keep prompts short; for RAG, send a few relevant chunks, not whole documents.
* **4 requests at a time.** Others wait in a queue (they do not fail).
* **Context:** about 16,000 tokens per request (prompt + answer).
* **Text only:** no images or audio.
* **Limit:** about 60 requests per minute from the same IP address.
* Use **streaming** and a **timeout** (e.g. 120 s), and show a waiting and an error state in your UI (Lab 2).

## 13. Rules for the model

* Use it only for your PPI project.
* Use public, synthetic or anonymised data. No real patient data.
* Large batch jobs (thousands of requests) slow down every team: ask the professor first.
* The server may restart now and then. If it does not answer for a long time, tell the professor on MS Teams.
