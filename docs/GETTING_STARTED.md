# Getting started with jobscout

jobscout finds hiring posts on Telegram and LinkedIn that include a recruiter's email or phone number, collects
those contacts for you, and helps you email each recruiter from your own Gmail.

It runs **on your own computer**: there is no website to sign up on. This guide gets you from nothing to your first
list of recruiter contacts.

**Watch first:** [how to set it up and run it](https://pranoww.github.io/jobscout/#setup) (2 minutes) ·
[full walkthrough: setup, searching and emails](https://pranoww.github.io/jobscout/#walkthrough) (5 minutes) ·
[30-second overview](https://pranoww.github.io/jobscout/#overview)

Pick your path:

- **[I'm not a programmer](#path-a-step-by-step-no-coding-needed)**: every click explained. Takes about 30 minutes
  the first time, mostly waiting for installs.
- **[I'm a developer](#path-b-quick-start-for-developers)**: the commands, on one screen.

Then read **[Using jobscout](#using-jobscout)**, which is the same for everyone.

---

## Path A: step by step (no coding needed)

You'll type a few commands into a **terminal**: a window where you type instructions instead of clicking. Copy each
command from this page, paste it, and press **Enter**. Wait for it to finish (the cursor comes back) before the next
one.

- **Windows:** press the Windows key, type `PowerShell`, and open **Windows PowerShell**. To paste, right-click.
- **Mac:** press `Cmd + Space`, type `Terminal`, and press Enter. To paste, press `Cmd + V`.

### A1. Install 4 free programs (one time only)

| Program | Download | What to choose while installing |
|---|---|---|
| **Python** (3.11 or newer) | [python.org/downloads](https://www.python.org/downloads/) | Windows: tick **"Add python.exe to PATH"** on the first screen |
| **Node.js** (20.9 or newer) | [nodejs.org](https://nodejs.org/) | Pick the **LTS** version; keep all defaults |
| **PostgreSQL** (14 or newer) | [postgresql.org/download](https://www.postgresql.org/download/) | Choose a password and **write it down**. Keep port `5432`. You can skip "Stack Builder" at the end |
| **Git** | [git-scm.com/downloads](https://git-scm.com/downloads) | Keep all defaults |

After installing, **close and reopen** your terminal so it finds the new programs. To check, type these one by
one; each should print a version number:

```
python --version
node --version
git --version
```

On a Mac, if `python --version` says *command not found*, use `python3` instead of `python` everywhere below.

### A2. Download jobscout

```
git clone https://github.com/pranoww/jobscout.git
cd jobscout
```

This creates a `jobscout` folder in your home folder (Windows: `C:\Users\<you>\jobscout`).

### A3. Install the backend (terminal 1)

The backend is the part that searches and saves contacts. Paste these lines one at a time.

**Windows**

```
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
playwright install chromium
copy .env.example .env
```

If the third line says *running scripts is disabled on this system*, run
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer `Y`, and run the third line again.

**Mac**

```
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
playwright install chromium
cp .env.example .env
```

The `pip install` line takes a few minutes. When it's done, the start of your terminal line shows `(.venv)`. That
means jobscout's commands work in this window.

### A4. Fill in the settings file

The file `backend/.env` holds your settings. Open it:

- **Windows:** `notepad .env`
- **Mac:** `open -e .env`

You need to change **3 lines**. Leave everything else as it is.

1. **`DATABASE_URL`**: replace `your_password` with the PostgreSQL password you wrote down in A1.
   ```
   DATABASE_URL=postgresql+psycopg://postgres:MyPassword@localhost:5432/jobscout
   ```
   If your password contains `@`, `#`, `/` or `:`, write them as `%40`, `%23`, `%2F` and `%3A`.
2. **`FERNET_KEY`**: this key protects the passwords jobscout saves. In the terminal, run:
   ```
   jobscout keygen
   ```
   It prints a line starting with `FERNET_KEY=`. Copy that whole line and paste it over the empty `FERNET_KEY=`
   line in the file. Keep it: if it changes, you'll have to type your saved passwords in again.
3. **`INTERNAL_API_KEY`**: a secret the two halves of jobscout use to recognise each other. Run:
   ```
   python -c "import secrets; print(secrets.token_urlsafe(48))"
   ```
   Paste the result after `INTERNAL_API_KEY=`. **Also copy it into a note**: you need it again in A6.

Save the file and close the editor.

### A5. Create the database and start the backend

```
jobscout db create
jobscout serve
```

The first line ends with *Tables are up to date*. The second prints `API on http://127.0.0.1:8000`.
**Leave this window open** for as long as you use jobscout. Closing it stops jobscout.

### A6. Start the website (terminal 2)

Open a **second** terminal window (same way as before) and paste:

**Windows**

```
cd jobscout\frontend
npm install
copy .env.example .env.local
notepad .env.local
```

**Mac**

```
cd jobscout/frontend
npm install
cp .env.example .env.local
open -e .env.local
```

In the file that opens, paste the **same** `INTERNAL_API_KEY` from A4 after `INTERNAL_API_KEY=`. Save and close.
Then start the website:

```
npm run dev
```

Wait for `Ready`, then open **http://localhost:3000** in your browser. Leave this window open too.

You're set up. Continue with [Using jobscout](#using-jobscout).

### Starting jobscout again later

You only do A1 to A6 once. Next time, open two terminals:

| Terminal 1 (backend) | Terminal 2 (website) |
|---|---|
| Windows: `cd jobscout\backend` then `.venv\Scripts\Activate.ps1` | `cd jobscout/frontend` |
| Mac: `cd jobscout/backend` then `source .venv/bin/activate` | |
| `jobscout serve` | `npm run dev` |

Then open http://localhost:3000. To stop jobscout, press `Ctrl + C` in each window, or close them.

---

## Path B: quick start for developers

Requirements: Python 3.11+, Node.js 20.9+, PostgreSQL 14+ running, and a role that may create databases.

```bash
git clone https://github.com/pranoww/jobscout.git && cd jobscout

# terminal 1: API on :8000
cd backend
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\Activate.ps1
pip install -e ".[dev]" && playwright install chromium  # Linux: playwright install --with-deps chromium
cp .env.example .env
#   DATABASE_URL      -> your Postgres DSN (db is created for you)
#   FERNET_KEY        -> output of `jobscout keygen`
#   INTERNAL_API_KEY  -> python -c "import secrets; print(secrets.token_urlsafe(48))"
jobscout db create        # creates the database and runs Alembic migrations
jobscout serve            # --port to change; set BACKEND_URL in the frontend to match

# terminal 2: web on :3000
cd frontend
npm install
cp .env.example .env.local   # INTERNAL_API_KEY must equal the backend's
npm run dev
```

Useful next:

- `jobscout user set-plan you@example.com paid` unlocks the Emails feature for your account.
- AI-written drafts need a provider key in `backend/.env` (`GEMINI_API_KEY`, `OPENAI_API_KEY`, ...) and optionally
  `LLM_MODELS` for the fallback order. Without one, drafts use a plain template.
- Everything in the UI is also in the CLI (`jobscout scrape`, `jobscout email draft/send`, ...): see
  [the user guide](GUIDE.md#command-line-interface).
- Architecture, configuration and tests: [README](../README.md). Checks CI runs: `pytest -q` in `backend/`;
  `npm run lint`, `npm run typecheck` and `npm run build` in `frontend/`.

---

## Using jobscout

### 1. Create your account

On http://localhost:3000, click **Create an account**. Use any email and a password of at least 8 characters.
The account lives only in your own database. **Home** then shows a checklist of what to do next.

### 2. Find recruiters on Telegram (easiest, no account needed)

1. Click **Find leads**. **Telegram** is already selected.
2. **Keywords (optional):** type a skill and press Enter, or click a suggestion such as `react` or `python`. A post
   must mention at least one. Leave it empty to collect every job post that has a contact.
3. **Channels:** two public job channels are added for you. Add more in **Settings → Telegram channels** (any public
   channel name or `t.me` link). jobscout shows what share of each channel's posts include a contact, so you can
   tell which ones are worth it.
4. **Posted when?** Choose how recent the posts should be, for example *Last 7 days*.
5. **How many contacts?** The search stops once it finds this many new ones (up to 100).
6. Press **Start search**. Each post with a recruiter's email or phone appears on the right as it's found.

jobscout skips posts without an email or phone, the same job posted in several channels, the channels' own promo
addresses, and posts asking you to pay a fee (likely scams). The summary says why each post was skipped.

### 3. Find recruiters on LinkedIn (optional)

1. **Settings → LinkedIn accounts:** enter a LinkedIn email and password and press **Connect and log in**. A browser
   window opens on your computer: finish any code or "I'm not a robot" check there. You only do this once.
   A second LinkedIn account is safer, since LinkedIn can restrict accounts that search automatically.
2. **Find leads → LinkedIn:** add role hashtags such as `#reactjs` or `#pythondeveloper` (`#hiring` is added for
   you), pick dates and a number, and press **Start search**.

### 4. Your contacts

**Contacts** lists every recruiter you've found, once per email or phone number. The **Posts** tab keeps the
original job post, and **Past searches** shows each search. **Download Excel** or **CSV** to use the list anywhere.
Searching and downloading are free.

### 5. Email recruiters (optional)

Emails are switched off for new accounts. Turn them on for yourself with this command in a terminal where the
backend's `.venv` is active (in `jobscout/backend`):

```
jobscout user set-plan you@example.com paid
```

Then:

1. **Settings → Gmail sender:** your Gmail address and a Gmail **App Password**, not your normal password. Turn on
   2-Step Verification for your Google account, create one at
   [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords), and paste it. Press
   **Save and check login**.
2. **Settings → Resume and notes:** upload your resume (PDF or Word) and add a few lines about the roles you want.
   Your resume is attached to every email.
3. **For AI-written emails** (recommended): get a free key at
   [aistudio.google.com/apikey](https://aistudio.google.com/apikey), add `GEMINI_API_KEY=your-key` to
   `backend/.env`, and restart `jobscout serve`. Without a key, every email uses the same plain template.
4. **Emails → Write drafts.** Open each draft to read or change it, or mark it *Don't send*.
5. **Send.** Emails go out from your Gmail 30 to 90 seconds apart, never more than your daily limit. Replies come
   straight to your inbox.

---

## If something goes wrong

| What you see | What to do |
|---|---|
| `jobscout` is *not recognized* / *command not found* | This terminal doesn't have `(.venv)`: run the activate line from A3 (from `jobscout/backend`) |
| `python` is *not recognized* (Windows) | Reinstall Python and tick "Add python.exe to PATH", then open a new terminal |
| `password authentication failed` | The password in `DATABASE_URL` is wrong. Fix it in `backend/.env` |
| `connection refused` on port 5432 | PostgreSQL isn't running. Windows: open *Services* and start `postgresql`. Mac: start it from the app you installed |
| `FERNET_KEY is not set` | Do A4 step 2 again |
| The website says *Can't reach the backend* | Terminal 1 is closed or stopped: run `jobscout serve` again |
| Sign-up fails with *Not found* | `INTERNAL_API_KEY` is different in the two files. Make them the same, then restart both terminals |
| `address already in use` | jobscout is already running in another window. Close the old one |
| *Email outreach is available on the paid plan* | Run the `set-plan` command from step 5 |
| Gmail login fails | Use an App Password, not your normal password, from the same Google account |

More fixes: [README → Setup troubleshooting](../README.md#setup-troubleshooting) and
[user guide → Troubleshooting](GUIDE.md#troubleshooting).

Music in the overview video: Sascha Ende, [ende.app](https://ende.app/en) (CC BY 4.0).

**Please use it responsibly:** search at a polite pace, and email recruiters only about jobs they posted.
