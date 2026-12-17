# Examples

A small, complete example you can run in a few minutes and copy from. These files may be copied and adapted for your own tests.

| Path | What it is |
|---|---|
| `demo-shop/` | A tiny demo web site (six static pages): login, a to-do list and a product list. It is the site the tests run against. |
| `scripts/demo-shop.json` | The **script**: four tests, with their steps and checks. |
| `environments/local.json` | An **environment**: the address of the site and the user name and password to use. |
| `environments/ci.json` | The same site for a build pipeline. The password comes from a secret instead of being stored in the file. |
| `github-actions.yml` | A GitHub Actions workflow that runs this example on every push. |

## The four tests

| Test | What it shows |
|---|---|
| **Login with valid credentials** | Typing into fields found by their label, clicking a button found by its role, and checking the address and the greeting after login. Uses `${user}` and `${password}` from the environment. |
| **Login with wrong password shows error** | A failed login that must show an error message, and must not leave the login page. |
| **Add todo items** | Several steps in a row, and a check on how many items are in the list. |
| **Clicked product name is shown as the page title** | `capture`: the name of a link is remembered before clicking it, then checked in the page heading, the tab title and the address. |

## Run it

You need the `e2eassure` program (see the [User Manual](../USER_MANUAL.md#1-get-it-and-install-it)) and its browser (`e2eassure install-browsers chromium`, once). Run the commands from the folder that contains `examples/`.

**1. Start the demo site** in one terminal and leave it running. Any static web server works. With Python:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory examples/demo-shop        # macOS / Linux
py -m http.server 8000 --bind 127.0.0.1 --directory examples\demo-shop             # Windows
```

Check that `http://127.0.0.1:8000/login.html` opens in your browser.

**2. Run the tests** in a second terminal:

```bash
e2eassure run examples/scripts/demo-shop.json --env examples/environments/local.json
```

Add `--headed` to watch the browser, or `--test "Add todo items"` to run just one test. All four tests pass, and `results/<run-id>/report.html` has the report.

**3. See a failure.** Open `examples/scripts/demo-shop.json`, find the first test's check with the expected text `Welcome, ${user}!`, change it to `Hello, ${user}!`, and run it again. The test fails, and the report shows what was expected, what the page actually had, and a screenshot.

**4. Try the recorder.** Run `e2eassure record`, choose **Open script…**, pick `examples/scripts/demo-shop.json`, and click through the steps and checks. In **Environments…**, use **Open file…** to add `examples/environments/local.json`.

## Use the environment with a secret (`ci.json`)

`ci.json` does not contain the password. It reads it from an operating-system variable:

```bash
export DEMO_PASSWORD=secret123            # Windows PowerShell:  $env:DEMO_PASSWORD = 'secret123'
e2eassure run examples/scripts/demo-shop.json --env examples/environments/ci.json
```

In GitHub Actions the value comes from a repository secret. `github-actions.yml` shows the whole workflow: download the program, start the demo site, wait for it, run the tests and keep the report.

To use it, copy it to `.github/workflows/` in a repository that also contains the `examples` folder, and add a secret named `DEMO_PASSWORD` with the value `secret123` (the demo site's fixed password).
