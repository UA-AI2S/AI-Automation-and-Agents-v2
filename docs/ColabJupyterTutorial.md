# Working with Jupyter Notebooks in Google Colab
### Supplementary Tutorial · AI Automation and Agents

**Audience:** graduate students with basic Python knowledge
**Estimated time:** 35–45 minutes
**Where you will use this:** every Lab section in Modules 1–5

---

## Why this tutorial exists

Imagine you are in Module 3 and the Lab asks you to build a small agent that reads paper abstracts and drafts a one-line summary for each. You open the Lab notebook and are immediately asked to: install a package, connect to an LLM service with an **API key**, read a data file, and save your results. None of these steps is difficult, but each one has a classic failure mode (a lost session, a stale variable, a leaked key) that costs students hours.

This tutorial gives you a working mental model of Colab and a set of habits that prevent those failures. We use one running scenario throughout: **a "Literature Triage Helper"** that you will build in miniature in Section 8.

## Learning objectives

By the end of this tutorial you will be able to:

1. **Explain** how a Jupyter notebook, a kernel, and a Colab runtime relate to one another.
2. **Create, organize, run, save, and share** a notebook in Google Colab.
3. **Diagnose** common problems caused by execution order and ephemeral storage.
4. **Install** packages and **persist** files using Google Drive.
5. **Store, retrieve, and protect** API keys with Colab Secrets, and **respond** if a key is exposed.
6. **Apply** reproducibility practices so that a notebook runs top-to-bottom for someone else.

## How to use this notebook

This notebook is interactive. Run each code cell as you reach it (**Shift + Enter**). Cells marked **Try it** ask you to modify code. Cells marked **Checkpoint** ask you to predict an outcome before running.

> **Prerequisites:** a Google account and a modern web browser. No local installation is needed.

---
# 1. Core concepts: notebook, kernel, runtime

Before clicking anything, it helps to separate four ideas that beginners often merge.

| Concept | What it is | Analogy |
|---|---|---|
| **Notebook** (`.ipynb`) | A JSON file containing an ordered list of *cells* (code, text) and the saved *outputs* of those cells. | A lab notebook page. |
| **Kernel** | A running Python process that executes your code and *remembers variables* between cells. | The scientist who performs the experiments and remembers the results. |
| **Colab runtime** | A temporary virtual machine (VM) in Google's cloud that hosts the kernel, a file system, and optionally a GPU/TPU. | The laboratory room, which is cleaned out when you leave. |
| **Google Drive / GitHub** | Persistent storage that survives after the runtime is gone. | The filing cabinet. |

Two consequences follow directly and recur throughout this tutorial:

* **The notebook file is saved; the runtime is not.** When a runtime ends, your variables and any files in the VM disappear. The notebook text and outputs persist.
* **The kernel's memory is what matters, not the visual order of the cells.** The kernel runs cells in the order *you* execute them.

Colab is a hosted Jupyter-style environment: it removes installation and configuration, and it provides optional accelerators, at the cost of non-guaranteed resources (see the FAQ in Section 11).

---
# 2. Creating and opening notebooks

## 2.1 Create a new notebook

1. Go to **colab.research.google.com** and sign in with your Google account.
2. Choose **File → New notebook** (or **New notebook** in the start dialog).
3. Click the title (default `Untitled0.ipynb`) and rename it, for example `week1_colab_practice.ipynb`.

Colab saves automatically to a **Colab Notebooks** folder in your Google Drive.

## 2.2 Open an existing notebook

Use **File → Open notebook**, which offers four sources:

| Source | Typical use in this course |
|---|---|
| **Google Drive** | Notebooks you created or copied. |
| **GitHub** | Lab notebooks distributed through a course repository. |
| **Upload** | A `.ipynb` file downloaded from the LMS. |
| **Recent / Examples** | Quick access to prior work and Google's examples. |

**Important:** opening someone else's notebook does not give you a private editable copy. Use **File → Save a copy in Drive** first, and work in your copy.

## 2.3 The "Open in Colab" link pattern

Any notebook on GitHub can be opened directly by changing the URL:

```
https://colab.research.google.com/github/<user>/<repo>/blob/<branch>/<path>/<notebook>.ipynb
```

Instructors often place an "Open in Colab" badge at the top of a Lab notebook that uses this pattern.

---
# 3. Cells: code, text, and shortcuts

A notebook is built from two main cell types:

* **Code cells** execute Python (and, with a prefix, shell commands).
* **Text cells** use **Markdown** for headings, lists, tables, links, and LaTeX equations such as `$E = mc^2$`.

Add cells with the **+ Code** and **+ Text** buttons, or by hovering between cells.

## 3.1 Keyboard shortcuts worth memorizing

(Use **Cmd** instead of **Ctrl** on macOS.)

| Action | Shortcut |
|---|---|
| Run cell | `Ctrl + Enter` |
| Run cell and move to next | `Shift + Enter` |
| Insert code cell below | `Ctrl + M B` |
| Convert cell to text / code | `Ctrl + M M` / `Ctrl + M Y` |
| Delete cell | `Ctrl + M D` |
| Comment/uncomment lines | `Ctrl + /` |
| Show all shortcuts | `Ctrl + M H` |

(`Ctrl + M X` means: press `Ctrl + M`, release, then press `X`.)

## 3.2 Your first cell

```python
# A code cell: the last expression in a cell is displayed automatically.
course = "AI Automation and Agents"
modules = 5
f"Welcome to {course}: {modules} modules, each with a Colab Lab."
```

**Try it:** change `modules` to a different number and re-run the cell. Notice the execution counter `[n]` to the left of the cell; it records the order in which cells ran.

## 3.3 Magics and shell commands

Colab (through IPython) adds two kinds of special syntax:

* `!command` runs a **shell** command in the VM (e.g., `!ls`, `!pip install ...`).
* `%magic` runs an **IPython magic** (e.g., `%timeit`, `%cd`).

```python
# Shell command: list the working directory of the VM
!pwd
!ls -la
```

```python
# Magic: time a small computation
%timeit sum(i * i for i in range(10_000))
```

---
# 4. Execution order and hidden state

The single most common source of confusing notebook bugs is **hidden state**: the kernel remembers values from cells you ran earlier, edited, or deleted.

## Checkpoint

Predict the output of the final cell *before* you run these three cells in order.

```python
papers_screened = 10
```

```python
papers_screened = papers_screened * 2
papers_screened
```

Now run the **second** cell two more times (without re-running the first). What is the value now? Then re-run the first cell and the second once.

**What happened?** Each run of the second cell used whatever value was in the kernel's memory at that moment. The notebook *looks* the same each time; the kernel state does not. Two practical rules follow:

1. **Before sharing or submitting a Lab, run `Runtime → Restart session and run all`.** If it fails, your notebook depended on hidden state.
2. **Avoid cells that modify a variable in place** unless you intend them to be run exactly once. Prefer creating a new variable (`papers_total = papers_screened * 2`).

---
# 5. Runtimes, hardware, and limits

Open **Runtime → Change runtime type** to choose hardware. The options available to you depend on current availability and your account.

| Hardware | When to use it |
|---|---|
| **CPU** (default) | Data wrangling, API calls, text processing, agent logic. *Most course Labs need only this.* |
| **GPU / TPU** | Training or locally running neural networks. Request only when a Lab asks for it. |

Calls to hosted LLM APIs run on the provider's servers, **not** on your Colab GPU, so an agent that only calls an API does not need a GPU.

## 5.1 Inspect your runtime

```python
import platform, os, shutil

print("Python version :", platform.python_version())
print("CPU cores      :", os.cpu_count())

total, used, free = shutil.disk_usage("/")
print(f"Disk (VM)      : {free/1e9:.1f} GB free of {total/1e9:.1f} GB")

try:
    import psutil
    print(f"RAM            : {psutil.virtual_memory().total/1e9:.1f} GB total")
except ImportError:
    print("RAM            : psutil not available")

# Is a GPU attached? (prints a message instead of failing if not)
!nvidia-smi --query-gpu=name,memory.total --format=csv 2>/dev/null || echo "GPU            : none attached"
```

## 5.2 Limits you should plan for

According to Google's Colab FAQ, resources are **not guaranteed and not unlimited**, and usage limits fluctuate. Concretely:

* Sessions end when idle for a period, and have a **maximum lifetime** (on the free tier, notebooks can run for at most about 12 hours, depending on availability and usage). Google does not publish exact values, and they change.
* GPU availability and type vary over time.
* Heavy, long-running work can trigger usage limits.

**Planning rule:** treat every session as something that can disappear at any time. Save intermediate results to Drive (Section 7) and write notebooks so they can be re-run from the top.

---
# 6. Installing packages

Colab comes with many common libraries preinstalled (NumPy, pandas, matplotlib, scikit-learn, and others). Agent-related Labs typically need extra packages. Install them with `pip`:

```python
# Install (or upgrade) a package into the *current runtime* only.
# "-q" keeps the output short. Replace 'requests' with any package a Lab asks for.
!pip install -q requests
import requests
print("requests version:", requests.__version__)
```

## Good practices for installs

* **Put all installs in the first code cell** of the notebook, with a comment explaining why.
* **Pin versions** when reproducibility matters: `!pip install -q "pandas==2.2.2"`. (Check which versions are available for your runtime.)
* If Python reports `ModuleNotFoundError` immediately after an install, or the installer asks for it, use **Runtime → Restart session**, then re-run the notebook from the top. Package changes affect only the current runtime and **must be repeated in every new session**.

---
# 7. Working with files and persistence

## 7.1 The working directory is temporary

The VM's default working area is `/content`. Anything you write there **is deleted when the runtime ends**.

```python
from pathlib import Path

demo = Path("/content/demo_results.txt")
demo.write_text("This file lives only as long as the runtime does.\n")
print(demo.read_text())
```

## 7.2 Ways to bring data in

| Method | Persistent? | Best for |
|---|---|---|
| **Upload** via the Files pane (folder icon) | No | Small, one-off files |
| `files.upload()` in code | No | Small files, prompted on each run |
| **Mount Google Drive** | Yes (stored in your Drive) | Datasets, results, checkpoints |
| `!wget` / `!curl` / `requests` from a URL | No (re-download each session) | Public datasets |
| `!git clone` from GitHub | No (re-clone each session) | Course repositories |

## 7.3 Mounting Google Drive (persistent storage)

Running the next cell opens a permission dialog. Mounting grants this notebook's session access to your Drive files, so **mount only in notebooks you wrote or trust**. Cancel the dialog if you do not wish to mount.

```python
from google.colab import drive
drive.mount('/content/drive')   # Your Drive appears under /content/drive/MyDrive
```

```python
# Save results to Drive so they survive the end of the session.
from pathlib import Path

out_dir = Path("/content/drive/MyDrive/AI_Automation_Agents/outputs")
out_dir.mkdir(parents=True, exist_ok=True)

(out_dir / "colab_practice.txt").write_text("Saved from Colab.\n")
print("Saved to:", out_dir / "colab_practice.txt")
```

Check your Google Drive in another tab to confirm the folder and file exist.

## 7.4 Saving, versions, and GitHub

* **Autosave:** notebooks opened from or created in Drive autosave. Use **File → Save** to force a save.
* **Version history:** **File → Revision history** lets you restore earlier versions.
* **Save to GitHub:** **File → Save a copy in GitHub** commits the notebook to a repository you choose. Before doing this, **clear outputs and confirm no secrets appear** (see Section 8.5).
* **Download:** **File → Download → .ipynb** (notebook) or **.py** (script).

## 7.5 Sharing

Use the **Share** button (top right). Choose *Viewer*, *Commenter*, or *Editor*. Remember: **sharing a notebook shares its code, text, and saved outputs**, which is precisely why secrets must never live in those places.

---
# 8. Storing and protecting API keys

Most Labs in this course call external AI services. Access to those services is controlled by an **API key**: a long string that identifies *you* and authorizes billable requests under *your* account. Treat it like a password to a credit-card-backed service.

## 8.1 What can go wrong?

| Leak path | How it happens |
|---|---|
| **Hard-coded in a cell** | You paste the key into code, then share or publish the notebook. |
| **Printed in an output** | A debug `print(key)` or an error message echoes the key; outputs are saved in the `.ipynb` file. |
| **Committed to GitHub** | The notebook (with code or output containing the key) is pushed to a public or shared repository. Automated bots scan public repositories for keys. |
| **Screenshots / screen shares** | The key is visible in a recording, slide, or forum post. |
| **Shared or reused sessions** | You run a notebook written by someone else that reads your secrets and sends them elsewhere. |

**Consequences:** unexpected charges, exhausted quotas, misuse under your identity, and possibly access to data associated with your account.

## 8.2 The rule

> **An API key must never appear in the notebook file: not in code, not in text, not in outputs.**

The notebook should contain only the *name* of the secret (for example `"MY_LLM_API_KEY"`), never its *value*.

## 8.3 Colab Secrets (recommended method)

Colab provides a **Secrets** manager. Values are stored with your Google account, **outside** the notebook file, and you decide which notebooks may read each one.

**Set it up (one time per key):**

1. Obtain a key from your AI provider's dashboard (OpenAI, Anthropic, Google, or the provider your Lab names).
2. In Colab, click the **key icon (🔑 Secrets)** in the left sidebar.
3. Click **Add new secret**.
4. **Name:** use a clear, upper-case name such as `LLM_API_KEY` (or the provider's conventional name: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`).
5. **Value:** paste the key.
6. Turn on the **Notebook access** toggle for the notebook you are using. (Access is granted *per notebook*, so a new notebook starts without access.)

**Retrieve it in code:** the cell below defines a small helper that works in three situations: Colab Secrets (preferred), an environment variable (for local use), or a hidden prompt (fallback).

```python
import os
from getpass import getpass

def get_api_key(name: str) -> str:
    """Return the secret called `name` without ever printing it.

    Order of lookup:
      1. Colab Secrets (google.colab.userdata)
      2. An environment variable of the same name (local Jupyter, VS Code, CI)
      3. A hidden prompt (input is not echoed to the screen)
    """
    # 1) Colab Secrets
    try:
        from google.colab import userdata
        try:
            return userdata.get(name)
        except userdata.SecretNotFoundError:
            print(f"[info] No Colab secret named '{name}'. Create it in the 🔑 Secrets pane.")
        except userdata.NotebookAccessError:
            print(f"[info] Secret '{name}' exists, but this notebook has no access. "
                  "Turn on 'Notebook access' in the 🔑 Secrets pane.")
    except ImportError:
        pass  # not running in Colab

    # 2) Environment variable
    value = os.environ.get(name)
    if value:
        return value

    # 3) Hidden prompt (use sparingly; the value exists only in this session's memory)
    return getpass(f"Enter value for {name} (input hidden): ")

def mask(secret: str, visible: int = 4) -> str:
    """Safe-to-print representation of a secret, e.g. 'abcd************'."""
    if not secret:
        return "<empty>"
    return secret[:visible] + "*" * max(len(secret) - visible, 4)
```

**Try it:** create a secret named `LLM_API_KEY` (you may use a harmless dummy value such as `test-key-1234567890` if you have no real key yet), enable notebook access, and run the next cell.

```python
API_KEY = get_api_key("LLM_API_KEY")
print("Key loaded:", mask(API_KEY))   # prints only a masked preview
```

### Many libraries read keys from environment variables

Some SDKs look for a conventional variable (for example `OPENAI_API_KEY`) automatically. You can set it for the current session from the secret, without writing the value anywhere:

```python
import os
os.environ["OPENAI_API_KEY"] = get_api_key("OPENAI_API_KEY")   # name varies by provider
```

Check your provider's documentation for the exact variable name. The environment variable exists only inside the current runtime.

## 8.4 Habits that protect your key

**Do**

* Create a **separate key per project** (and per course) so you can revoke one without breaking others.
* Set **spending limits or quotas** in the provider's dashboard where available, and monitor usage.
* Use the **minimum permissions** the key allows.
* **Rotate** (replace) keys periodically and after any suspected exposure.
* Run **Restart session and run all** with outputs cleared before sharing, then inspect the notebook.

**Do not**

* Paste keys into code, Markdown cells, comments, or file names.
* `print()` a key or log full HTTP request headers.
* Email or message keys, or post them in forums, issues, or screenshots (include masked values only).
* Grant **Notebook access** to a notebook you have not read, since any code in a notebook can read the secrets you enable for it.
* Share one key among classmates; each learner should use their own.

## 8.5 Pre-share checklist (scan your notebook)

Before sharing a notebook, saving it to GitHub, or submitting it, **clear all outputs** (**Edit → Clear all outputs**) and search for key-like strings. The function below flags common key formats in text. It is a *safety net, not a guarantee*; patterns differ by provider.

```python
import re

KEY_PATTERNS = {
    "Generic 'sk-' style key":        r"sk-[A-Za-z0-9_\-]{20,}",
    "Google API key (AIza...)":       r"AIza[0-9A-Za-z_\-]{35}",
    "GitHub token (ghp_/gho_/...)":   r"gh[pousr]_[A-Za-z0-9]{36,}",
    "AWS access key id":              r"AKIA[0-9A-Z]{16}",
    "Assignment of a long literal":   r"""(?i)(api[_-]?key|secret|token|password)\s*[:=]\s*['"][A-Za-z0-9_\-]{16,}['"]""",
}

def scan_for_keys(text: str):
    findings = []
    for label, pattern in KEY_PATTERNS.items():
        for m in re.finditer(pattern, text):
            findings.append((label, mask(m.group(0), visible=6)))
    return findings

# Demonstration on a deliberately FAKE example string:
sample = 'client = Provider(api_key="sk-FAKEFAKEFAKEFAKEFAKEFAKE1234")'
for label, preview in scan_for_keys(sample):
    print(f"⚠️  {label}: {preview}")
```

**Optional exercise:** download your own notebook (**File → Download → .ipynb**), upload it with `from google.colab import files; files.upload()`, read the text, and pass it to `scan_for_keys`.

## 8.6 If a key is exposed: respond immediately

1. **Revoke or delete the key** in the provider's dashboard *first*. Deleting the notebook or repository does **not** make a leaked key safe; assume copies exist.
2. **Create a new key** and store it in Colab Secrets.
3. **Review usage and billing** for unfamiliar activity.
4. **Remove the key from history** if it was committed to GitHub (see the GitHub guidance in Section 12), after revoking it.
5. **Tell your instructor** if the key was issued for the course.

## 8.7 Know the limits of Colab Secrets

Secrets keep keys out of the *file*, but the key still exists in the runtime's memory while your code runs. Any code you execute can read it. Therefore: run only code you trust, avoid installing unknown packages with access to your secrets, and prefer keys with tight limits. For production systems, organizations use dedicated secret managers (for example, a cloud provider's Secret Manager); Colab Secrets is appropriate for learning and prototyping.

---
# 9. Mini-lab: the Literature Triage Helper (putting it together)

Now we combine the habits from this tutorial in a miniature version of what a course Lab might ask. The helper takes paper abstracts, builds a prompt for an LLM, and (optionally) sends it to an API.

To stay **provider-agnostic**, the code below builds a generic HTTP request. Real providers differ in endpoint, header names, and JSON format; your Lab will give the exact values. By default the notebook runs in **dry-run mode**: it prints the request with the key *masked* and makes no network call, so you can practice at no cost.

```python
import json

abstracts = [
    {"id": "P1", "text": "We study retrieval-augmented generation for clinical question answering and report gains in factual accuracy."},
    {"id": "P2", "text": "This paper introduces a benchmark for evaluating tool-using language-model agents on multi-step tasks."},
    {"id": "P3", "text": "We analyze energy use of training large neural networks and propose scheduling strategies to reduce emissions."},
]

def build_prompt(abstract: dict) -> str:
    return (
        "Summarize the following abstract in one sentence and label its main topic.\n\n"
        f"Abstract: {abstract['text']}"
    )

def build_request(prompt: str, api_key: str, url: str, auth_header: str = "Authorization",
                  auth_prefix: str = "Bearer ", model: str = "MODEL_NAME_FROM_YOUR_LAB"):
    """Assemble a generic chat-style request. Adapt field names to your provider."""
    return {
        "url": url,
        "headers": {auth_header: f"{auth_prefix}{api_key}", "Content-Type": "application/json"},
        "json": {"model": model, "messages": [{"role": "user", "content": prompt}]},
    }

def show_safely(req: dict) -> None:
    """Print a request with the credential masked."""
    safe = json.loads(json.dumps(req))  # deep copy
    for k, v in safe["headers"].items():
        if k.lower() in {"authorization", "x-api-key", "api-key"}:
            prefix = "Bearer " if str(v).startswith("Bearer ") else ""
            safe["headers"][k] = prefix + mask(str(v)[len(prefix):])
    print(json.dumps(safe, indent=2))

DRY_RUN = True                                          # keep True until your Lab tells you otherwise
API_URL = "https://api.example.com/v1/chat"             # placeholder: replace with the endpoint from your Lab

req = build_request(build_prompt(abstracts[0]), API_KEY, API_URL)
show_safely(req)
```

Notice that the printed request never reveals the full key. Now the "live" version, guarded by the `DRY_RUN` flag. Only change the flag, URL, and field names when your Lab provides real values.

```python
import requests

def triage(abstracts, api_key, url, dry_run=True, timeout=30):
    results = []
    for a in abstracts:
        req = build_request(build_prompt(a), api_key, url)
        if dry_run:
            results.append({"id": a["id"], "summary": "[dry run: no request sent]"})
            continue
        try:
            resp = requests.post(req["url"], headers=req["headers"], json=req["json"], timeout=timeout)
            resp.raise_for_status()
            results.append({"id": a["id"], "summary": resp.json()})   # parse per your provider's format
        except requests.RequestException as e:
            # Never print the request headers here: they contain the key.
            results.append({"id": a["id"], "summary": f"[error: {type(e).__name__}]"})
    return results

results = triage(abstracts, API_KEY, API_URL, dry_run=DRY_RUN)
results
```

Finally, persist the results (Section 7) so a disconnected session does not erase your work:

```python
import json, os
from pathlib import Path

target = Path("/content/drive/MyDrive/AI_Automation_Agents/outputs") if os.path.exists("/content/drive/MyDrive") else Path("/content")
target.mkdir(parents=True, exist_ok=True)

out_file = target / "triage_results.json"
out_file.write_text(json.dumps(results, indent=2))
print("Results saved to:", out_file)
```

---
# 10. Notebook hygiene and reproducibility checklist

Research on public Jupyter notebooks has repeatedly found that many fail to re-run, largely because of hidden state, missing dependencies, and missing data. Use this checklist for every Lab you submit.

- [ ] A **title cell** states purpose, author, and date.
- [ ] **Installs and imports** are in the first cells; versions are pinned if results depend on them.
- [ ] **Secrets** are loaded by name from Colab Secrets; no key appears anywhere in the file.
- [ ] **File paths** are defined once, near the top, and point to Drive for anything you need later.
- [ ] Random processes set a **seed** (e.g., `random.seed(42)`).
- [ ] The notebook passes **Runtime → Restart session and run all** with no errors.
- [ ] **Outputs are reviewed** (no keys, no private data) before sharing or committing.
- [ ] Text cells explain **what** each major step does and **why**.

## Self-check questions

1. Your teammate says, "It worked yesterday, now I get `NameError`." Name two likely causes related to this tutorial.
2. Why is `print(API_KEY)` a bad idea even if you never share the notebook directly?
3. You trained a model for two hours in `/content/model.pkl` and the session disconnected. What happened, and what should you have done?
4. A classmate asks you to run their notebook, which requests access to your Secrets. What do you do first?

*Suggested answers:* (1) Runtime restarted so variables were lost; cells run out of order; a package was not reinstalled. (2) The output is saved in the notebook file and can be shared, committed, or screenshotted. (3) `/content` is temporary; save checkpoints to mounted Drive. (4) Read the code before enabling any access; do not enable it if unsure.

---
# 11. Frequently asked questions (FAQ)

### General

**Is Colab really free?**
Yes, there is a free tier. Resources are not guaranteed and not unlimited, and limits can change. Paid plans offer more compute and longer runtimes but are also subject to availability. Nothing in this course requires a paid plan.

**Do I need to install Python or Jupyter?**
No. Colab runs in your browser. Python and many data-science libraries are already installed.

**Is Colab the same as Jupyter?**
Both use the `.ipynb` format and similar concepts (cells, kernels). Colab is a hosted service with its own interface, preinstalled libraries, and extras (Secrets, Drive integration, accelerators). Notebooks are largely interchangeable with local Jupyter, VS Code, and other tools.

**Can I use my university Google account?**
Often yes, but institutional (Workspace) administrators can restrict services or sharing. If something is blocked, try a personal Google account or ask your IT support.

### Sessions and storage

**Why did my variables disappear?**
The runtime restarted, disconnected, or was recycled after idling. Re-run the notebook from the top. Save important results to Drive.

**Why did my files disappear?**
Files in `/content` are deleted when the runtime ends. Mount Drive and write there instead.

**How long can a notebook run? What is the idle timeout?**
Google does not publish fixed values. On the free tier, sessions can run for at most about 12 hours depending on availability and usage, and idle sessions are disconnected sooner. Do not depend on a session lasting, and checkpoint your work.

**Can I schedule a notebook or leave it running in the background?**
Not reliably on the free tier. Colab is designed for interactive use. For scheduled or long-running jobs, use a service built for that purpose (your instructor will advise if a Lab needs it).

**My notebook says "Your session crashed after using all available RAM."**
Process less data at a time (chunks, smaller samples), delete large objects you no longer need (`del big_df`), or restart the session. A GPU runtime does not necessarily increase RAM.

### Errors and troubleshooting

**`ModuleNotFoundError: No module named '...'`**
Install the package (`!pip install -q package`), then **Runtime → Restart session** if needed and re-run. Installs must be repeated in every new session.

**`NameError: name '...' is not defined`**
The cell that defines it has not run in this session, or the runtime restarted. Use **Runtime → Run before** (run all cells above) or **Restart session and run all**.

**I cannot get a GPU / "usage limits" message.**
Free GPU access is limited and varies. Try again later, reduce the work, or complete the Lab on CPU if possible. Do not create multiple accounts to circumvent limits; Google's rules prohibit it.

**Drive mounting fails, or I get an `Input/output error` reading Drive files.**
Re-run the mount cell and approve permissions with the correct account. Drive enforces operation and bandwidth quotas; copy large or numerous files to `/content` first (or archive them into one file) and wait if a quota is exhausted.

**`SecretNotFoundError` / `NotebookAccessError` when using `userdata.get`.**
`SecretNotFoundError`: the name does not match exactly (names are case-sensitive); create it in the 🔑 pane. `NotebookAccessError`: turn on **Notebook access** for this notebook.

**My secret works in one notebook but not another.**
Secrets belong to your account, but access is granted per notebook. Enable the toggle in each notebook.

**My API call returns 401/403 (unauthorized) or 429 (rate limited).**
401/403: key is wrong, expired, revoked, or lacks permission. Check the secret value and the provider dashboard. 429: too many requests or quota exhausted; wait, slow down your loop (`time.sleep`), or check your plan. Never paste the failing request headers into a forum post.

### Sharing and collaboration

**I shared my notebook. Can collaborators see my secrets?**
Secrets are stored with your account, not in the notebook file, so they are not exposed by sharing the file. However, outputs *are* shared, so never print a secret. Collaborators who run the notebook need their own secrets.

**How do I open a Lab notebook from GitHub and keep my changes?**
Open it via the Colab GitHub link, then **File → Save a copy in Drive** (or **Save a copy in GitHub** for your own repository).

**Can I download my work as a Python script?**
Yes: **File → Download → .py**. Magics (`%`) and shell commands (`!`) will need adaptation outside notebooks.

### Policy and privacy

**What is not allowed on Colab?**
Google's FAQ lists prohibited uses, including abuse such as denial-of-service attacks, password cracking, using multiple accounts to bypass limits, and creating deepfakes. Free-tier runtimes may also be terminated for compute-intensive activities outside Colab's intended purpose. Read the current FAQ for the complete list.

**Can I upload sensitive or regulated data (student records, patient data)?**
Do not upload data that you are not authorized to store on third-party cloud services. Follow your institution's data-governance policy and use de-identified or synthetic data for learning.

**Should I run Colab or a local environment?**
Colab is ideal for coursework, quick prototypes, and accelerators without setup. Local environments are better for sensitive data, long jobs, and custom tooling.

---
# 12. Further reading and resources

## Colab and Jupyter (official)

* **Colab FAQ** (limits, policies, runtimes): https://research.google.com/colaboratory/faq.html
* **Overview of Colab features** (interactive notebook): https://colab.research.google.com/notebooks/basic_features_overview.ipynb
* **Loading external data: Drive, Sheets, Cloud Storage** (interactive notebook): https://colab.research.google.com/notebooks/io.ipynb
* **Markdown guide for Colab** (interactive notebook): https://colab.research.google.com/notebooks/markdown_guide.ipynb
* **Project Jupyter documentation**: https://docs.jupyter.org/
* **IPython built-in magic commands**: https://ipython.readthedocs.io/en/stable/interactive/magics.html

## API keys and secret management

* **OWASP Secrets Management Cheat Sheet**: https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
* **The Twelve-Factor App: Config** (why configuration and credentials stay out of code): https://12factor.net/config
* **GitHub: About secret scanning**: https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning
* **GitHub: Removing sensitive data from a repository**: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
* **OpenAI: Best practices for API key safety**: https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety
* **Google AI for Developers: Using Gemini API keys**: https://ai.google.dev/gemini-api/docs/api-key
* **Anthropic documentation (API access and keys)**: https://docs.claude.com
* **Python `getpass` module**: https://docs.python.org/3/library/getpass.html

## Notebook quality and reproducibility (scholarly)

* Rule, A., Birmingham, A., Zuniga, C., Altintas, I., Huang, S.-C., Knight, R., Moshiri, N., Nguyen, M. H., Rosenthal, S. B., Pérez, F., Rose, P. W., Ten simple rules for writing and sharing computational analyses in Jupyter Notebooks. *PLOS Computational Biology* 15(7): e1007007 (2019). https://doi.org/10.1371/journal.pcbi.1007007
* Pimentel, J. F., Murta, L., Braganholo, V., Freire, J., A large-scale study about quality and reproducibility of Jupyter notebooks. *Proceedings of the 16th International Conference on Mining Software Repositories (MSR)*, 2019.

> **Note to the reader:** interface labels and limits in hosted tools change over time. When this tutorial and the official documentation disagree, trust the official documentation, and tell your instructor so the tutorial can be updated.

---
*End of tutorial. Return to the course Module page to continue with your Lab.*
