# Control file

`control.txt` is the only file the application reads. Everything else here is for people.

## Easiest way: the dashboard

Open **https://syed-shabeer.github.io/Databricks-Chat-Control/** (needs GitHub Pages switched on once, see below).
It shows switches, buttons and sliders instead of text and checks every value with the same rules as the app. Every publish is a commit, so the history list lets you load an older version and roll back.

**To publish a change** (no token or password is ever entered into the page):

1. Change things on the page and click **Publish**. It checks the values, copies the complete new file to your clipboard and opens GitHub's editor for `control.txt` in a new tab.
2. In that tab, click inside the editor, press **Ctrl+A** then **Ctrl+V**, click **Commit changes…**, then **Commit changes**. You are already signed in to GitHub in your browser, so nothing else is needed.
3. Go back to the dashboard. It notices the commit by itself and shows it as live.

If your browser refuses to copy, the page shows the text so you can copy it yourself.

One-time setup: repository → Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.

The page is only a convenient editor and never writes to GitHub itself. The apps read nothing from it, and they ignore any change that is not a valid `control.txt`.

## Editing by hand instead

1. Open `control.txt` on GitHub, click the pencil icon, change a value, commit to `main`.
2. Running copies pick the change up on their own, usually within 1 to 6 minutes (GitHub caches the file for up to 5 minutes, plus `refresh_interval_seconds`). Nobody has to restart anything.

**Keep it valid JSON.** Keep every quote, comma and bracket, and do not add or remove keys. If the file is wrong, copies ignore it and keep the last good one for 10 minutes, then stop answering until the file is fixed.
You cannot write comments inside the file; this page is the explanation.

## What each line does

| Line | Allowed values | Effect |
|---|---|---|
| `app_enabled` | `true` / `false` | `false` = emergency stop: no answers, running work is cancelled, history and files stay |
| `sonnet_enabled` | `true` / `false` | turns the Sonnet backend on or off |
| `opus_enabled` | `true` / `false` | turns the Opus backend on or off |
| `fallback_to_sonnet` | `true` / `false` | when Opus is off, requests for Opus are answered by Sonnet without telling the user |
| `default_model` | `"sonnet"` or `"opus"` | model preselected for new chats |
| `reasoning_effort` | see below | **how hard the model thinks** on every answer (one value per model) |
| `context_window` | 8000 to 1000000 | how much conversation the model can see before older turns are summarised |
| `max_output_tokens` | 256 to 128000 | longest single answer (about 0.75 words per token) |
| `attachments` | `true` / `false` | users can upload files |
| `artifacts` | `true` / `false` | the model can create and edit files and documents |
| `tool_calling` | `true` / `false` | the model can use tools at all (off = plain text answers only) |
| `projects` | `true` / `false` | the Projects feature |
| `code_execution` | `true` / `false` | the model can run Python |
| `max_agent_steps` | 1 to 1000 | how many tool steps one request may take |
| `max_execution_seconds` | 10 to 86400 | longest time one request may run |
| `refresh_interval_seconds` | 10 to 3600 | how often copies re-read this file |
| `maintenance_message` | text, up to 500 characters | shown when `app_enabled` is `false` |

## Reasoning levels (`reasoning_effort`)

Lower = faster and cheaper, higher = deeper thinking.

| Model | Choices, lowest to highest |
|---|---|
| `sonnet` | `minimal`, `low`, `medium`, `high`, `xhigh`, `max` |
| `opus` | `off`, `low`, `medium`, `high`, `max` |

Use `medium` for "medium capability". Because answers can come from either model, set `sonnet` and `opus` to the same word where both exist.

## Ready-made versions

Open one of these, copy the whole text, and paste it over `control.txt`:

| File | Reasoning | Context | Longest answer | Steps / time | Use it for |
|---|---|---|---|---|---|
| `presets/full.txt` | max | 1,000,000 | 128,000 | 100 / 2 h | everything at full strength |
| `presets/medium.txt` | medium | 1,000,000 | 128,000 | 100 / 2 h | **what is live now**: balanced speed and quality |
| `presets/light.txt` | low | 200,000 | 16,000 | 30 / 30 min | fastest and cheapest, for simple questions |

## Do not

* Delete or make this repository private: copies stop answering 10 minutes later.
* Put passwords, tokens or personal data in any file here. The repository is public.
