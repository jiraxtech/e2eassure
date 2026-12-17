# E2E Assure

**An automatic tester for websites.** Record how a person uses your web app once. E2E Assure then repeats those steps in a real browser whenever you like, checks that the results are right, and shows you a report with screenshots when something breaks. Run it on your machine or in your build pipeline, for example GitHub Actions, to catch broken logins, pages and forms before your users do.

It is one program, `e2eassure`: `e2eassure record` opens a visual screen for recording tests and adding checks, and `e2eassure run` replays them, for example in your build pipeline.

This repository publishes the **downloadable program**, its documentation and examples. Releases are on the [Releases page](../../releases). Full instructions are in the **[User Manual](USER_MANUAL.md)**. A ready-to-run example (a demo site, a script with four tests, environments and a GitHub Actions workflow) is in **[examples](examples/README.md)**.

## Download

Pick the file for your system from the latest release:

| System | File |
|---|---|
| Windows | `e2eassure-windows-x64.exe` |
| macOS (Apple silicon) | `e2eassure-macos-arm64` |
| Linux (x64) | `e2eassure-linux-x64` |

Each release also contains `SHA256SUMS` (to verify your download), `LICENSE` and `THIRD_PARTY_NOTICES.txt`.

Verify a download:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing      # macOS / Linux
```
```powershell
Get-FileHash .\e2eassure-windows-x64.exe -Algorithm SHA256   # Windows: compare with SHA256SUMS
```

## Install

**macOS**
```bash
chmod +x e2eassure-macos-arm64
xattr -d com.apple.quarantine e2eassure-macos-arm64     # only if macOS blocks it on first run
./e2eassure-macos-arm64 install-browsers chromium       # once
```


**Linux**
```bash
chmod +x e2eassure-linux-x64
./e2eassure-linux-x64 install-browsers --with-deps chromium    # once; --with-deps needs sudo/root
```

**Windows (PowerShell)**
```powershell
.\e2eassure-windows-x64.exe install-browsers chromium   # once
```
Windows SmartScreen may warn on first run: choose *More info → Run anyway*.

The programs are not code-signed yet, so macOS and Windows may show a security warning the first time.

## Use

```bash
./e2eassure-macos-arm64 record                                   # record tests in a visual screen
./e2eassure-macos-arm64 run /path/to/login.json --env /path/to/staging.json   # run a saved test
```

- A **script** (`login.json`) lists the steps and checks. An **environment** file (`staging.json`) says which site to test and holds values such as a user name.
- Results go to `results/<run-id>/report.html`. The exit code is `0` when everything passes and `1` when a check fails, so a pipeline can stop on it.
- `--help` lists all commands, and `run --help` lists the options of `run`, such as `--headed`, `--workers`, `--retries` and `--junit`.

### In GitHub Actions

```yaml
- name: Install E2E Assure
  run: |
    curl -L -o e2eassure https://github.com/jiraxtech/e2eassure/releases/latest/download/e2eassure-linux-x64
    chmod +x e2eassure && ./e2eassure install-browsers --with-deps chromium
- name: Run E2E tests
  run: ./e2eassure run e2e/apps --env ci --junit results/junit.xml
```

## License

Copyright (c) 2026 JIRAX Technologies India LLP. All rights reserved. E2E Assure is **licensed for use only**: you may use it, but you may not redistribute, modify or reverse engineer it. See [LICENSE](LICENSE). Open-source components included in the programs are listed in `THIRD_PARTY_NOTICES.txt`, each under its own licence.

## Support

Questions and bug reports: open an [issue](../../issues).
