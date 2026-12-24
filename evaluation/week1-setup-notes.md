# Week 1 — Environment Setup and First Run

**Project:** AI Ops Assistant  
**Date:** 24 December 2026  
**Working branch:** `internship`  
**Project directory:** `D:\Internship China Unicom\intnship2026`

## 1. Objective and outcome

The Week 1 objective was to prepare the local Python and Ollama environment, run the Streamlit application, ask the sample incident question, inspect the tool calls, and generate a failure report.

The application now runs at **http://localhost:8501**. It answered the sample question using the diagnostic tools and successfully saved a report to `output/report.md`.

**One-sentence explanation:** The application sends my question to a local LLM through a LangChain agent, which calls diagnostic tools, reads their observations, and returns a structured incident analysis that can be exported as Markdown.

## 2. Environment and verified versions

These versions were checked in the working environment after setup.

| Component | Version / setting |
|---|---|
| Operating system | Windows, 64-bit; version 25H2; build 26200.6584 |
| Terminal | PowerShell |
| Git | `2.53.0.windows.2` |
| Python used by the project | `3.12.10`, 64-bit |
| Virtual environment | `.venv312` |
| pip inside the environment | `25.0.1` |
| Ollama server | `0.40.25` |
| Local model | `qwen3.5:0.8b` |
| Streamlit | `1.69.0` |
| LangChain | `0.3.30` |
| langchain-core | `0.3.86` |
| langchain-openai | `0.2.14` |
| OpenAI Python client | `1.109.1` |
| Pydantic | `2.14.4` |
| PyYAML | `6.0.5` |

The LLM settings in `config/llm.yaml` are:

```yaml
llm:
  provider: "ollama"
  base_url: "http://localhost:11434/v1"
  api_key: ""
  model: "qwen3.5:0.8b"
  temperature: 0.6
```

The model runs locally through Ollama. An external API key was not needed for this setup.

## 3. Setup commands and reproducible workflow

The repository had already been cloned when this setup session started. The commands below record the working setup procedure from its project directory. The personal fork and the initial Week 1 push were subsequently verified, as recorded in Section 8.

### 3.1 Install the recommended Python runtime

Python `3.14.4` was initially available. Python 3.12 was selected because the project README recommends it and the project uses the LangChain 0.3 dependency series.

```powershell
cd "D:\Internship China Unicom\intnship2026"
py install 3.12
py -3.12 --version
```

The installed Python 3.12 runtime is `3.12.10`.

### 3.2 Create the virtual environment and install dependencies

```powershell
py -3.12 -m venv .venv312
.\.venv312\Scripts\python.exe -m pip install -r requirements.txt
```

The dependency installation completed with `Successfully installed ...`.

The environment can be activated in PowerShell with:

```powershell
.\.venv312\Scripts\Activate.ps1
```

Using the full `.venv312\Scripts\python.exe` path also works without activation and ensures that commands use the project's Python interpreter.

### 3.3 Update Ollama and download the configured model

The initially installed Ollama version was `0.23.2`. The model download required a newer version, so Ollama was updated using Windows Package Manager:

```powershell
winget upgrade --id Ollama.Ollama --exact --source winget --accept-source-agreements --accept-package-agreements --silent --disable-interactivity
```

The update installed Ollama `0.40.25`. Then the configured model was downloaded successfully:

```powershell
ollama --version
ollama pull qwen3.5:0.8b
ollama list
```

Ollama was running in the background. Its local version endpoint also confirmed the updated server version:

```powershell
Invoke-RestMethod -Uri "http://localhost:11434/api/version"
```

### 3.4 Switch to the internship branch

The initial checkout was on `main`. The internship instructions and English version of the application are available on `internship`.

A first switch was blocked by local tracked-file changes, including Python-generated `.pyc` cache files. There was no work to retain at this point, so the following commands were used:

```powershell
git restore .
git switch internship
git branch --show-current
```

The final command returned `internship`.

`git restore .` discards unstaged changes in tracked files. This was a setup cleanup step, not a command to repeat after starting work on deliverables.

### 3.5 Bypass the proxy for local addresses and start Streamlit

The working launch sequence was:

```powershell
$env:NO_PROXY="localhost,127.0.0.1,::1"
.\.venv312\Scripts\python.exe -m streamlit run app.py
```

Then open **http://localhost:8501** in the browser.

`NO_PROXY` tells HTTP clients to connect directly to these local addresses instead of routing those requests through an environment proxy. This resolved the observed `503` error when the application called Ollama.

This PowerShell environment setting applies to the current terminal session and processes started from it. In a new terminal, set it again before starting Streamlit. Keep the Streamlit terminal open while using the application; stop the server with `Ctrl+C`.

### 3.6 Connect the personal fork and submit Week 1

The personal fork is `https://github.com/bichou01/intnship2026`. The existing local checkout was reused by renaming the original remote to `upstream` and adding the personal fork as `origin`:

```powershell
git remote rename origin upstream
git remote add origin https://github.com/bichou01/intnship2026.git
git remote -v
```

The remote check showed:

- `origin`: `https://github.com/bichou01/intnship2026.git`
- `upstream`: `https://github.com/rollinrock/intnship2026.git`

Only the two Week 1 deliverables were staged and submitted:

```powershell
git add evaluation/week1-setup-notes.md evaluation/week1-app-screenshot.png
git diff --cached --stat
git commit -m "Document week 1 setup and successful app run"
git push -u origin internship
```

The staged summary listed exactly two files. Commit `f7c0d6c` was created and pushed successfully, and the local `internship` branch was set to track `origin/internship`. Git's LF-to-CRLF warning concerned Windows line-ending conversion; it did not prevent the commit or push.

## 4. Problems encountered and solutions

| Problem / observation | Explanation and resolution |
|---|---|
| `No runtime installed that matches 3.12` | Having Python 3.14 installed did not provide a Python 3.12 runtime. Installed it with `py install 3.12`, then verified it with `py -3.12 --version`. |
| `.venv312\Scripts\python.exe` was not recognized | The environment creation command had failed because Python 3.12 was missing. After installing that runtime, recreated `.venv312` before installing dependencies or launching the app. |
| Dependency installation produced a long download/install log | Waited for `Successfully installed ...` and the PowerShell prompt to return. The installation succeeded. The pip upgrade notice was informational; an upgrade was not required to run the application. |
| `pull model manifest: 412` / model requires a newer Ollama version | Ollama `0.23.2` could not download the configured model. Updated to `0.40.25`, then reran `ollama pull qwen3.5:0.8b`. |
| Ollama update and model downloads took time | Waited for the installer and model download to complete. The update reported successful installation, and the model pull ended with `success`. |
| Application opened but returned `Error code: 503` after submitting a question | Ollama was reachable in direct checks, but the application request failed. Setting `$env:NO_PROXY="localhost,127.0.0.1,::1"` in the launch terminal and starting Streamlit from that terminal resolved the issue. |
| Initial interface and responses were in Chinese | The initial `main` checkout contained Chinese interface text and prompt instructions. This was the application's language, not a failed installation. The `internship` branch provides the English interface and internship README. |
| `git switch internship` refused to overwrite local changes | Running Python had modified tracked cache files. During setup, discarded the unneeded tracked-file changes with `git restore .`, then switched branches successfully. |
| Connectivity output differed between successful runs | An earlier trace passed only `10.10.1.21`, which checked the host and returned `port_status: none`. The run saved in the final report passed `10.10.1.21:18080`, which checked the service port and returned `port_closed`. Including the port matters when interpreting a service outage. |

## 5. First successful incident investigation

### Question

```text
payment-api is down, please analyze the cause.
```

The application displayed a structured response with a failure summary, tools used, key evidence, likely root cause, recommended actions, and follow-up checks.

### Tool calls and their order

The following is the actual order recorded in the generated `output/report.md`, dated **2026-12-24 16:10:21**:

| Order | Tool | Input | Main observation |
|---|---|---|---|
| 1 | `check_service` | `service_name="payment-api"` | Service down at `10.10.1.21:18080`; last error `database connection timeout`. |
| 2 | `search_log` | `keyword="timeout"` | Repeated database connection timeouts after 30 seconds, retries, and upstream failures. |
| 3 | `query_metrics` | `service_name="payment-api"` | CPU `91.2%`, memory `83.5%`, high latency, and a full service connection pool. |
| 4 | `query_alarm` | `service_name="payment-api"` | P1 alarm `payment-api unavailable`, status `firing`. |
| 5 | `check_connectivity` | `target="10.10.1.21:18080"` | Ping successful; port `18080` closed; conclusion `port_closed`. |

Other runs used a different order and sometimes repeated a tool. The table above describes the saved report's run, rather than assuming that every run produces the same trace.

### Interpretation

The evidence identifies an unavailable payment service with repeated database connection timeouts and a closed application port. The agent suggested connection-pool/resource exhaustion as the likely cause and recommended checking pool usage, database configuration, and service health.

The files in `data/` are **mock data**. The service addresses, incident timestamps, metrics, and connectivity results describe the supplied scenario; they are not measurements of live Docker containers during Week 1. No service remediation was performed in this demonstration.

One detail to distinguish when reading the answer: the `50/50` connection-pool figures belong to `payment-api` in `data/metrics.json`; the separate MySQL entry has `200/200`. The model's suggestions about traffic spikes or misconfiguration are hypotheses to investigate, not additional observations established by the tool trace.

## 6. Failure report generation

After the answer appeared, clicked **Generate Failure Report**. The application displayed:

```text
Report saved to output/report.md
```

The file was opened and checked. It contains:

- Failure summary and the original user question.
- Tool names, inputs, and result previews.
- Key evidence and the agent's root-cause analysis.
- Recommended actions and follow-up checks.
- Report generation timestamp: `2026-12-24 16:10:21`.

The report remains in `output/report.md`, as required for runtime outputs. The README requires a separate report copy under `evaluation/` for Week 8, not for the Week 1 submission.

## 7. What I learned

- A Python launcher can exist while a requested Python runtime is still missing; the virtual environment must be created successfully before its interpreter can be used.
- A virtual environment keeps this project's dependencies separate from the other installed Python versions.
- The installed Ollama version and the running server version must support the selected model.
- A Streamlit page loading successfully does not yet prove that its backend LLM requests work.
- Local requests can be affected by proxy settings; the terminal environment used to launch the application matters.
- LangChain runs the tool calls requested by the model and feeds their results back into the agent loop.
- Tool inputs and observations must be inspected when assessing the final answer, especially host-only versus host-and-port connectivity checks.
- The generated report preserves the investigation evidence for review.

## 8. Week 1 submission checklist

- [x] Python 3.12 environment created and project dependencies installed.
- [x] Ollama updated and the configured model downloaded.
- [x] Application runs locally and answers the sample payment-api question.
- [x] Tool calls inspected, including their order in the saved report.
- [x] Failure report generated and opened at `output/report.md`.
- [x] Setup commands, versions, problems, and solutions documented in this file.
- [x] Save the app screenshot as **`evaluation/week1-app-screenshot.png`**.
- [x] Verify that the submission remote is the intended personal fork.
- [x] Review and commit the Week 1 notes and screenshot, then push the commit to the fork.

The saved [app screenshot](week1-app-screenshot.png) shows the application's recommendations, follow-up checks, and the confirmation that `output/report.md` was saved. An additional screenshot showing the sample question and expanded tool-call trace would provide more context.

The initial submission was verified on GitHub at [commit f7c0d6c](https://github.com/bichou01/intnship2026/commit/f7c0d6c578e69cc9717a34e140d8fd84075c57d6). It contains both Week 1 files in the personal repository `bichou01/intnship2026`. These checklist confirmations document that successful initial submission.
