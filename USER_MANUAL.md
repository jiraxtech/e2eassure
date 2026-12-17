# E2E Assure — User Manual

E2E Assure is an automatic tester for websites. You describe what a person does in your web app (open a page, type, click) and what must be true afterwards (a message, a title, a count). E2E Assure repeats those steps in a real browser whenever you run it and reports what passed and what failed, with screenshots of failures.

It is **one program, `e2eassure`**, with two main jobs:

| Job | Command | What it is for | Who uses it |
|---|---|---|---|
| **Record** | `e2eassure record` | A visual screen where you record a flow in a real browser, add checks, edit the steps and save them as a script. | The people who write tests |
| **Run** | `e2eassure run` | Runs saved scripts and writes a report, with no screen. Made for build pipelines such as GitHub Actions. | Developers and CI |

Typical use: testers record and save scripts; the scripts are kept with your web app's code; the same program runs them on every pull request.

**Contents**
1. [Get it and install it](#1-get-it-and-install-it): Windows, macOS, Linux
2. [Recording tests](#2-recording-tests)
3. [Your first run](#3-your-first-run)
4. [Running tests](#4-running-tests)
5. [Writing a script by hand](#5-writing-a-script-by-hand)
6. [Environments and secrets](#6-environments-and-secrets)
7. [Using it in GitHub Actions](#7-using-it-in-github-actions)
8. [Troubleshooting](#8-troubleshooting)
9. [License and support](#9-license-and-support)

---

## 1. Get it and install it

Download the file for your system from the [latest release](https://github.com/jiraxtech/e2eassure/releases/latest):

| System | File |
|---|---|
| Windows 64-bit | `e2eassure-windows-x64.exe` |
| macOS, Apple silicon (M1 or later) | `e2eassure-macos-arm64` |
| Linux 64-bit | `e2eassure-linux-x64` |

It is the same program on every machine: the one you use to record on your laptop is the one your build server runs.

Each release also has `SHA256SUMS` so you can check the download is intact, plus `LICENSE` and `THIRD_PARTY_NOTICES.txt`. The program is not code-signed yet, so Windows and macOS may warn you the first time you run it.

It is a single file. Nothing else needs to be installed except a test browser, which the program downloads for you in one command (below). The browser is stored in your user profile, so you download it only once per machine.

Follow only the section for your system.

### 1.1 Windows

Open PowerShell in the folder that has the download.

```powershell
# optional: check the download. Compare the output with its line in SHA256SUMS
Get-FileHash .\e2eassure-windows-x64.exe -Algorithm SHA256

# rename it to something shorter
Rename-Item .\e2eassure-windows-x64.exe e2eassure.exe

# download the browser (once), then check it works
.\e2eassure.exe install-browsers chromium
.\e2eassure.exe --help
```

- If SmartScreen blocks the file, choose **More info → Run anyway**.
- To run it from any folder, move `e2eassure.exe` to a folder that is on your `PATH`, or add its folder to `PATH`.

### 1.2 macOS

Open Terminal in the folder that has the download.

```bash
# optional: check the download
shasum -a 256 -c SHA256SUMS --ignore-missing

# make it runnable and give it a shorter name
chmod +x e2eassure-macos-arm64
mv e2eassure-macos-arm64 e2eassure

# if macOS says it can't be opened because it is from an unidentified developer
xattr -d com.apple.quarantine e2eassure

# download the browser (once), then check it works
./e2eassure install-browsers chromium
./e2eassure --help
```

- To run it from any folder, move it somewhere on your `PATH`, for example `sudo mv e2eassure /usr/local/bin/`.
- This build is for Apple silicon Macs. Intel Macs are not covered by the current release.

### 1.3 Linux

Open a terminal in the folder that has the download.

```bash
# optional: check the download
sha256sum -c SHA256SUMS --ignore-missing

# make it runnable and give it a shorter name
chmod +x e2eassure-linux-x64
mv e2eassure-linux-x64 e2eassure

# download the browser (once). --with-deps also installs system libraries and needs sudo or root
./e2eassure install-browsers --with-deps chromium
./e2eassure --help
```

- **Recording shows a browser window**, so `e2eassure record` needs a desktop session. On a server without a screen, record on a desktop machine and run the scripts on the server with `e2eassure run`.
- On a desktop where the browser's libraries are already present, `install-browsers chromium` without `--with-deps` is enough.
- To run it from any folder, move it somewhere on your `PATH`, for example `sudo mv e2eassure /usr/local/bin/`.

### 1.4 In the rest of this manual

Commands are written as `e2eassure ...`. Use the form that fits how you installed it: `.\e2eassure.exe ...` on Windows, `./e2eassure ...` on macOS and Linux if the file is in the current folder.

`e2eassure --help` lists every command: `record`, `init`, `run`, `validate`, `envs`, `install-browsers` and `schema`. `e2eassure run --help` lists the options of one command.

---

## 2. Recording tests

The recorder is a web page that `e2eassure record` serves on your own computer. Nothing is sent anywhere.

### 2.1 Start it

```bash
e2eassure record
```

Your browser opens at `http://127.0.0.1:8765` (the recorder's own screen). Keep the terminal window open while you work, and press Ctrl+C in it to quit. Useful options: `--port 8800` if the port is taken, `--no-open` to not open a browser tab, `--apps-dir` and `--env-dir` to choose where scripts and environments are kept (defaults: `apps` and `environments` in the current folder).

The first start takes a few seconds because the program unpacks itself.

### 2.2 The screen

![The recorder: explorer on the left, a test case with its steps on the right](docs/images/recorder-editor.png)

- **Top bar.** **New app** creates a script. **Open script…** opens a script file from any folder. The **environment** drop-down and **Environments…** choose and manage the target site (section 2.5). **Undo**, **Redo** and **Revert** step back through your edits. **Save as…** and **Save** (⌘S on a Mac, Ctrl+S on Windows and Linux) write the file.
- **Explorer (left).** The script, its test cases and the steps of the selected test case. **+ Test case** adds one.
- **Test case.** Its name, an **Enabled** switch, **Run test**, a description, tags, what to do **on failure** (stop, or continue with the remaining steps), and variables for this test case.
- **Record bar.** The address of your site and the **Record** button.
- **Steps.** Every step with its type, target and the number of checks attached (the green shield). Each step can be switched off, copied, moved up or down, or deleted, and you can add one by hand with **Add step**.

### 2.3 Record a test

1. Click **New app**, enter a name and the address of the site to test (for example `https://staging.shop.example.com`), click **Next: choose location**, and choose where to save the script file. Or use **Open script…** to continue an existing script.
2. Click **+ Test case** and name it, for example `Login works`.
3. Check the address in the record bar and click **Record**. A browser window opens at your site.
4. **Use the site as a user would**: type, click, choose, press keys. Each action appears as a step in the recorder.
5. **Add checks as you go** (section 2.4). Without checks the script only repeats the actions and cannot tell whether the result was right.
6. Click **Stop & add N steps** in the recorder (the button shows how many steps were captured), then **Save**.

![While recording: the red recording panel with the verify buttons and the steps captured so far](docs/images/recorder-recording.png)

### 2.4 Add checks while recording

While the recording panel is open, three buttons add a check (a *verifier*):

- **Pick element to verify.** Click the button, then click the element on your site in the recording window. Choose what to check (its text, that it is visible, how many there are, ...), enter the expected value, and add it.
- **URL verifier** and **Title verifier.** Check that the current page address or title contains the text you enter.
- **Remember its value** (after picking an element). Saves the element's text, a field's value, an attribute, a count, or the page address or title under a name. Use it later as `${name}`: for example remember a product's name, click it, then check that the next page's heading equals `${name}`.

A check attaches to the last recorded step, which means it runs right after that step. Recording a page change also adds a "URL contains ..." check for you.

### 2.5 Edit, add environments, run

Click any step to open it. You can change how the element is found, the value, the timeout and the checks.

![An opened step showing the element it targets and its two checks, with their expected values](docs/images/recorder-step-checks.png)

**Environments** keep the address and values (user name, password, ...) of one target, so a script runs against local, staging or anything else. Click **Environments…**:

![The Environments window with Open file and New buttons and the list of environments for this script](docs/images/recorder-environments.png)

- **New…** creates an environment file anywhere you choose, **Open file…** adds an existing one, and **Add globals for this app** creates values shared by all environments.
- Mark a variable **secret** to hide it in reports. Its value is saved in a separate `.local.json` file next to the environment, and a value such as `${env:SHOP_PASSWORD}` reads it from the computer instead. Do not share or commit `.local.json` files.
- Choose the environment you want in the top bar. It is the one used when you run.

Click **Run test** to run the selected test case now. Tick **Show the browser when running tests** to watch it. When the run ends, the recorder shows the run output with an **Open HTML report** link (section 4.3 explains how to read the report).

### 2.6 Where the files go

The recorder saves ordinary files: the script (`login.json`) and environments (`staging.json`). They can be anywhere, so keep them with your web app's code. The runner (section 4) and your GitHub Actions workflow (section 7) use the same files.

---

## 3. Your first run

> **Want something that runs right away?** The [examples](examples/README.md) folder has a demo site, a script with four tests and two environments, with step-by-step instructions. The rest of this section builds a small script of your own.

You need two small files: a **script** (what to do and check) and an **environment** (which site to test, and any values such as a user name). Section 5 and section 6 explain them in detail. Here is a complete pair you can adapt.

**`login.json`**

```json
{
  "schema_version": "1.0",
  "name": "My Shop",
  "base_url": "https://shop.example.com",
  "default_timeout_ms": 10000,
  "test_cases": [
    {
      "name": "Login works",
      "tags": ["smoke"],
      "actions": [
        { "name": "Open the login page", "type": "navigate", "value": "/login",
          "verifiers": [ { "name": "Page title", "type": "title_contains", "expected": "Login" } ] },
        { "name": "Enter user name", "type": "fill",
          "target": { "strategy": "label", "value": "Username" }, "value": "${user}" },
        { "name": "Enter password", "type": "fill",
          "target": { "strategy": "label", "value": "Password" }, "value": "${password}" },
        { "name": "Click Sign in", "type": "click",
          "target": { "strategy": "role", "value": "button", "name": "Sign in" },
          "verifiers": [
            { "name": "On the welcome page", "type": "url_contains", "expected": "/welcome" },
            { "name": "Greeting shown", "type": "text_contains",
              "target": { "strategy": "css", "value": "h1" }, "expected": "Welcome" }
          ] }
      ]
    }
  ]
}
```

**`staging.json`**

```json
{
  "name": "staging",
  "base_url": "https://staging.shop.example.com",
  "variables": {
    "user":     { "value": "demo-user", "secret": false },
    "password": { "value": "${env:SHOP_PASSWORD}", "secret": true }
  }
}
```

Change the address, field names and expected text to match your own site, then:

```bash
export SHOP_PASSWORD='your-password'            # Windows PowerShell: $env:SHOP_PASSWORD = 'your-password'
e2eassure validate login.json                    # checks the script is well formed; no browser needed
e2eassure run login.json --env staging.json --headed
```

`--headed` shows the browser so you can watch. Leave it out for a normal run. When it finishes, open `results/<run-id>/report.html`.

When the run ends, the terminal prints a summary like this:

```text
  = PASSED in 879 ms

========================================================================
RESULT: PASSED   app=My Shop   env=staging   browser=chromium   2.2s
------------------------------------------------------------------------
  PASS         Login works  (879 ms)
------------------------------------------------------------------------
  tests:     1 passed, 0 failed, 0 skipped
  actions:   4 passed, 0 failed, 0 skipped
  verifiers: 3 passed, 0 failed, 0 skipped
  report:    results/<run-id>/report.html
========================================================================
```

Open `report.html` in any browser. A passing run looks like this (click a test case to expand its steps):

![Report of a passing run: summary cards, then the test case with every step and check marked PASSED](docs/images/report-passed.png)

- The **cards** at the top give the overall result, how many test cases, actions and checks passed, and how many failed, were skipped or were flaky.
- The **filter buttons** show only failed, passed or skipped test cases.
- Each **step** shows what was done, how the element was found, and how long it took. Each **check** (indented under its step) shows what was expected and what the page actually had.

---

## 4. Running tests

```bash
e2eassure run [SCRIPT ...] [options]
```

`SCRIPT` is one or more script files, or a folder (every script in it runs). Files can be in any folder.

### 4.1 Options

| Option | Meaning |
|---|---|
| `--env X` | The environment: a path to an environment `.json` file, from any folder. |
| `--globals FILE` | Values shared by every environment. Default: `globals.json` next to the environment file. |
| `--var key=value` | Override a variable for this run. Repeat for several. It wins over every other source. |
| `--test ID_OR_NAME` | Run only this test case. Repeat for several. |
| `--tag TAG` | Run only test cases with this tag, such as `smoke`. Repeat for several. |
| `--browser` | `chromium` (default), `firefox` or `webkit`. Install the one you choose with `install-browsers`. |
| `--headed` | Show the browser window. |
| `--slow-mo MS` | Pause between operations, in milliseconds, so you can follow along. |
| `--workers N` | Run test cases in parallel. Default 1. |
| `--retries N` | Retry a failed test case up to N times. Default 0. A test that passes on a retry is marked flaky. |
| `--screenshots` | `on-failure` (default) or `every-step`. |
| `--trace` | `off` (default), `on-failure` or `on`. A trace is a replayable recording for debugging. |
| `--junit FILE` | Also write a JUnit XML report, for CI systems. |
| `--out DIR` | Where results are written. Default: a `results` folder in the current directory. |

### 4.2 Other commands

```bash
e2eassure validate login.json                 # check scripts without running them (exit code 2 on errors)
e2eassure install-browsers chromium           # download a browser (also firefox, webkit)
e2eassure schema --out script.schema.json     # write a JSON schema; editors can use it for autocomplete
e2eassure --help
```

### 4.3 Results and exit codes

Each run writes a folder `results/<run-id>/`:

- `report.html`: open this first. It has a summary, every test case, every step and check, the reason for each failure, and screenshots.
- `summary.json` and `results.json`: the same results for other tools.
- `screenshots/` and, if requested, `traces/`.

`results/latest` always points to the newest run.

| Exit code | Meaning |
|---|---|
| `0` | Every selected test case passed. |
| `1` | At least one test case failed. |
| `2` | Bad usage, an invalid script or environment, or nothing to run. |

CI systems stop on a non-zero exit code, so a failing check fails the build.

### 4.4 Reading a failure

A failed test case opens by itself. At the top it says **why it failed** in one sentence, with the page address and title at that moment, then shows a small screenshot of the page (click it for full size) and the full list of steps.

![Report of a failed run: a red box explains the failed check, a screenshot of the page, and the failing check marked FAILED in the steps table](docs/images/report-failed.png)

In this example the script expected the greeting to contain `Welcome back, demo` but the page said `Welcome, demo!`. The screenshot and the red line under the failed check show both the expected and the actual text, so it is clear whether the script or the application needs to change. Steps after a failure are marked **skipped** (when `on_failure` is `stop`), and passed steps above it stay green.

If the page has console errors, uncaught errors or failed network requests during a failed test, they are listed under **Diagnostics** below the steps.

### 4.5 How waiting works

Checks and element lookups keep retrying until they pass or until the timeout (`default_timeout_ms` in the script, or `timeout_ms` on a single step). You do not need to add fixed delays for pages that load slowly.

---

## 5. Writing a script

A script is a JSON file with test cases. Each test case is a list of **actions** (things to do). An action can carry **verifiers** (things that must be true right after it).

### 5.1 Structure

| Level | Fields |
|---|---|
| Script | `schema_version` (use `"1.0"`), `name`, `base_url`, `variables`, `default_timeout_ms`, `browser`, `test_cases` |
| `browser` | `type` (`chromium`, `firefox`, `webkit`), `headless` (true or false), `viewport` (`width`, `height`), `slow_mo_ms` |
| Test case | `name`, `id`, `description`, `tags`, `enabled`, `on_failure` (`stop` or `continue`), `variables`, `actions` |
| Action | `name`, `type`, `target`, `value`, `options`, `timeout_ms`, `enabled`, `verifiers` |
| Verifier | `name`, `type`, `target`, `expected`, `attribute`, `timeout_ms`, `enabled` |

`on_failure: "stop"` skips the rest of a test case after the first failure. With `"continue"` the remaining steps still run. Set `enabled` to `false` on a test case, action or verifier to turn it off without deleting it.

Run `e2eassure validate yourscript.json` often. It reports exactly which field is wrong.

### 5.2 Actions

| `type` | What it does | `value` | `target` |
|---|---|---|---|
| `navigate` | Open a page | Address, relative to `base_url` (such as `/login`) or a full URL | none |
| `click`, `dblclick`, `hover` | Click, double-click, hover | none | required |
| `fill` | Replace the contents of a field | The text | required |
| `type` | Type text key by key | The text | required |
| `press` | Press a key | Key name, such as `Enter` | optional |
| `select_option` | Choose from a drop-down | Option value or label | required |
| `check`, `uncheck` | Tick or untick a box | none | required |
| `upload` | Attach a file | File path | required |
| `wait` | Pause | Milliseconds, when there is no target | optional |
| `scroll_into_view` | Scroll to an element | none | required |
| `go_back`, `go_forward`, `reload` | Browser navigation | none | none |
| `screenshot` | Save a screenshot | File name | none |
| `capture` | Remember a value from the page for later (see 4.6) | Variable name | depends on the source |

### 5.3 Verifiers

| `type` | Passes when | Needs |
|---|---|---|
| `url_equals`, `url_contains`, `url_matches` | The page address equals, contains or matches (regular expression) `expected` | `expected` |
| `title_equals`, `title_contains` | The page title equals or contains `expected` | `expected` |
| `element_exists` | The element is in the page | `target` |
| `element_visible`, `element_hidden` | The element is shown, or hidden | `target` |
| `text_equals`, `text_contains`, `text_matches` | The element's text equals, contains or matches `expected` | `target`, `expected` |
| `value_equals` | A form field's value equals `expected` | `target`, `expected` |
| `attribute_equals` | An attribute (such as `href`) equals `expected` | `target`, `attribute`, `expected` |
| `element_count` | The target matches exactly `expected` elements | `target`, `expected` (a number) |
| `element_enabled`, `element_disabled` | The element can, or cannot, be used | `target` |
| `element_checked`, `element_unchecked` | A checkbox is ticked, or not | `target` |

A verifier belongs to the action it is attached to and runs right after that action. Add as many as you need.

### 5.4 Finding elements (`target`)

```json
{ "strategy": "label", "value": "Username" }
```

| `strategy` | Finds the element by | Example `value` |
|---|---|---|
| `css` | CSS selector | `#login-button`, `.card h2` |
| `xpath` | XPath | `//button[@type='submit']` |
| `id` | The `id` attribute | `email` |
| `testid` | The `data-testid` attribute | `submit` |
| `role` | Accessible role, plus `name` for its label | `button` with `"name": "Sign in"` |
| `text` | Visible text | `Add to cart` |
| `label` | The label of a form field | `Password` |
| `placeholder` | A field's placeholder text | `Search` |

Extra target fields:
- `exact: true` matches text exactly instead of as a substring.
- `nth` picks the Nth match (counting from 0) when several elements match.
- `alternates` is a list of other targets to try if the first one is not found. Use it to make a step tolerate small page changes.

Prefer `label`, `role` and `testid`. They survive redesigns better than long CSS selectors.

### 5.5 Variables

Write `${name}` in a `value`, `expected`, `target.value` or address to insert a variable.

| Source | Example |
|---|---|
| Script `variables`, test-case `variables` | `"variables": { "city": "Pune" }` |
| Environment file | See section 6 |
| Command line | `--var city=Mumbai` |
| Operating-system variable | `${env:SHOP_PASSWORD}` |
| Built in | `${timestamp}`, `${uuid}`, `${random}` (new for every run, handy for unique user names) |

Lowest to highest priority: global values, script variables, the environment, test-case variables, then `--var`. A variable whose name contains `password`, `secret`, `token` or `key` is masked in reports and logs, and so is anything read from `${env:...}`.

### 5.6 Remember a value and check it later (`capture`)

Use `capture` when something the page shows must appear again later. Here the name of the link you click must become the title of the next page:

```json
{ "type": "capture", "value": "product_name",
  "target": { "strategy": "css", "value": "#products li:nth-child(2) a" } },
{ "type": "click",
  "target": { "strategy": "css", "value": "#products li:nth-child(2) a" },
  "verifiers": [
    { "type": "text_equals",
      "target": { "strategy": "css", "value": "#product-title" },
      "expected": "${product_name}" } ] }
```

`options.source` chooses what is read: `text` (default), `value` (a field's contents), `attribute` (also give `options.attribute`, such as `href`), `count` (how many elements match), `url`, or `title`. Add `options.regex` to keep only the first group of a pattern, and `options.secret: true` to mask it.

---

## 6. Environments and secrets

An environment file says which site to test and holds values for variables, so one script can run against local, staging and other targets.

```json
{
  "name": "staging",
  "description": "Staging server",
  "base_url": "https://staging.shop.example.com",
  "variables": {
    "user":     { "value": "demo-user",            "secret": false, "enabled": true },
    "password": { "value": "${env:SHOP_PASSWORD}", "secret": true,  "enabled": true }
  }
}
```

- `base_url` replaces the script's `base_url` for this run.
- `secret: true` hides the value in reports and logs.
- Do not write real passwords into files you share or commit. Read them from the machine with `${env:NAME}`, as above. In CI, supply them as secrets (section 7).
- Pass the file with `--env path/to/staging.json`. Keep one file per target, such as `local.json`, `staging.json` and `ci.json`.
- Shared values for every environment can go in a `globals.json` in the same folder as the environment file, or in the file named by `--globals`.

---

## 7. Using it in GitHub Actions

The runner is a single file, so a CI job only has to download it, fetch the browser, and run. Keep your scripts and environment files in your web app's repository, for example in `e2e/`.

```yaml
name: e2e
on:
  pull_request:
  push:
    branches: [main]

jobs:
  e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4

      - name: Install E2E Assure
        run: |
          curl -fL -o e2eassure https://github.com/jiraxtech/e2eassure/releases/latest/download/e2eassure-linux-x64
          chmod +x e2eassure
          ./e2eassure install-browsers --with-deps chromium

      - name: Check the scripts
        run: ./e2eassure validate e2e/apps

      # Start your web app here and wait until it answers, for example:
      - name: Start the app
        run: |
          npm ci && npm run build
          (npm start &)
          npx --yes wait-on http://localhost:3000 --timeout 120000

      - name: Run the tests
        run: ./e2eassure run e2e/apps --env e2e/environments/ci.json --workers 2 --retries 1 --trace on-failure --junit results/junit.xml
        env:
          SHOP_PASSWORD: ${{ secrets.SHOP_PASSWORD }}

      - name: Keep the report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: e2e-report
          path: results/
          retention-days: 14
```

Tips:
- **Pin a version** for repeatable builds. Replace `latest/download` with `download/v1.2.4` (use the version you tested).
- **Start the app first, then wait for it.** The runner does not start your app. You can also point the `ci.json` environment at an already deployed preview or staging address and skip the start step.
- **Secrets** go in *Settings → Secrets and variables → Actions*. Pass them to the step with `env:` and read them in the environment file as `${env:NAME}`.
- **Quick checks on pull requests.** Add `--tag smoke` to run only the fast tests, and run the whole suite on `main` or on a schedule.
- **Make it required.** In *Settings → Branches*, require the `e2e` job to pass before merging.
- **Where to look.** A failed check turns the job red. The `e2e-report` artifact contains `report.html`, screenshots and traces. `--junit` produces XML that test-report actions can read.
- **macOS or Windows runners** work the same way, with the matching file from section 1.

---

## 8. Troubleshooting

| Problem | What to do |
|---|---|
| "Executable doesn't exist" or the browser fails to start | Run `e2eassure install-browsers chromium`. On Linux CI add `--with-deps`. |
| macOS or Windows refuses to open the file | See the notes in sections 1.1 and 1.2. The programs are not code-signed yet. |
| `no scripts found` or `script file not found` | Check the path. Put quotes around paths that contain spaces. |
| `environment variable 'X' is not set` | Set `X` in your shell or CI secrets, or put the value directly in the environment file. |
| Exit code 2 | Run `e2eassure validate yourscript.json`. It names the field that is wrong. |
| A step fails: element not found, or timeout | Open `report.html`. Read the message and look at the screenshot. Check the target, add an `alternates` entry, or raise `timeout_ms`. |
| A test passes but checks nothing | The script has no verifiers. Add some (section 5.3). |
| Tests pass locally and fail in CI | The CI browser is headless and the machine slower. Use `--trace on-failure`, check that the app is really up before the tests start, and look at the screenshot. |
| It is slow | Use `--workers 2` or more, and `--tag smoke` for quick runs. |

---

## 9. License and support

E2E Assure is © 2026 JIRAX Technologies India LLP and is licensed for use only. You may use it, but you may not redistribute, modify or reverse engineer it. See [LICENSE](LICENSE). The open-source components it includes are listed in `THIRD_PARTY_NOTICES.txt` with their own licenses.

Questions and bug reports: open an [issue](https://github.com/jiraxtech/e2eassure/issues).
