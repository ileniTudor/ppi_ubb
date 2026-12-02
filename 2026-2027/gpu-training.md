# Faculty GPU Servers for Training (MLHub)

To **train** or **fine-tune** a model (YOLO, LoRA on a small LLM...), the faculty has GPU machines, reached through **MLHub**.

> **This is not a deploy server.** It cannot be reached from the internet through an API, and you must not run deploy servers (FastAPI, Flask...) on it.
> You train here, then you **take your trained model away** (weights, adapter, results) and run your app on the
> [faculty deploy server (CPU)](./ai-server.md) or on your own machine.

---

## 1. Sign in to MLHub

1. Open [**https://www.cs.ubbcluj.ro/apps/mlhub/hub/home**](https://www.cs.ubbcluj.ro/apps/mlhub/hub/home).
2. Sign in with your **university account**.
3. Choose the **machine** you want to train on.

## 2. Save your SSH credentials

On the machine's page, the **second-to-last box** shows your SSH details: **IP, user and password**.
Save them somewhere safe (a password manager). They are personal: do not share them, do not commit them to git, do not put them in screenshots.

Log in with them, from MobaXterm (**Session → SSH**) or from a terminal:

```bash
ssh <user>@<ip>
```

## 3. Your working folder

Make one folder named after **your user**, in `/dataservers/new_and_reliable`, and keep everything there:

```bash
mkdir -p /dataservers/new_and_reliable/<user>
cd /dataservers/new_and_reliable/<user>
```

Copy your project (code) and your training data into it:

* **Data in the cloud** (a public link, Hugging Face, Kaggle, a Drive link with direct download): download it straight on the server:

```bash
wget -O data.zip "<link>"
unzip data.zip
```

* **Files on your laptop:** drag and drop them in the MLHub platform, in the **file explorer in the left panel**.

## 4. Your venv: `~/venv` (and only there you install)

Everyone already has a venv at **`~/venv`**. Activate it every time you log in, before anything else:

```bash
source ~/venv/bin/activate
which python                      # must print .../venv/bin/python
python -m pip install -r requirements.txt
```

Install Python packages **only in this venv**, and only after you activate it.

## 5. Train

```bash
cd /dataservers/new_and_reliable/<user>/<project>
source ~/venv/bin/activate
python -u train.py 2>&1 | tee -a train.log
```

`tee -a train.log` shows the log on screen and keeps it in `train.log`.

When the training is done, **copy the results to your laptop** (the left panel in MLHub, or MobaXterm's SFTP panel): the weights (e.g. `best.pt`, a LoRA adapter folder), `train.log` and the metrics.

## 6. Rules: this is a shared server

The server is **global**: many students and professors use it at the same time. Be careful:

* **Delete nothing** that is not yours. Work only in `/dataservers/new_and_reliable/<user>`.
* **Install nothing on the system**: no `sudo`, no `apt`, no `pip install` outside `~/venv`, no `pip install --user`, no `conda`, no `npm install -g`.
* Use it **only for training in Python**, with packages from your own venv (`source ~/venv/bin/activate`).
* No deploy servers, no long-running apps: train, take your model, and leave.
* Use public, synthetic or anonymised data. **No real patient data.**
* If something does not work, or you need something on the system, ask the professor on MS Teams.
