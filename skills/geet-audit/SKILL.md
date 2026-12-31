---
name: geet-audit
description: "Deep audit of usability, transparency, privacy, and security for a GitHub project or website, complete with cross-platform self-verification instructions (Windows PowerShell v5.1 not 7, Windows CMD, Linux, macOS), a scoring matrix, and an audit summary."
---

# Skill: `geet-audit` (Deep Usability & Security Project Audit)

## Objective

Conduct an in-depth technical audit of the usability (*fitness-for-purpose*) and security (*security/privacy/trust*) of a GitHub project or website, complete with:

1. **Self-verification instructions** (*reproducible verification*) in every chapter so the user can independently verify each finding.
2. **Natively compatible cross-OS commands**:
   * **Windows PowerShell v5.1** (*Desktop Edition*, **not** PowerShell 7 / `pwsh`). Avoid PS7-exclusive operators such as `&&`, `||`, `?:`, `??`, `-AsHashtable`, etc.
   * **Windows CMD** (`cmd.exe`).
   * **Linux** (`bash` / `sh`).
   * **macOS** (`zsh` / `bash`).
3. **A scoring matrix and audit summary** based solely on the audit findings, covering the main risks and any items that could not be verified.

---

## Execution Rules (Mandatory)

1. **Do not assume without evidence**: Clearly separate *Verified Facts*, *Risk Indicators*, and *Unverifiable Items*.
2. **Verification Safety**: All self-verification instructions must be *read-only* or isolated (*sandbox*). Never instruct the user to run installation scripts directly from the internet (such as `curl | sh` or `iwr | iex`) without prior manual inspection.
3. **Mandatory 8-Chapter Structure**: Every audit must follow the chapter sequence below.

---

## Audit Report Structure

### Chapter 1: Reconnaissance & Project Identity

Inspect basic metadata, maintainer legitimacy, development activity, license, and community reputation.

* **What to audit**: Account/organization age, commit frequency, open vs. closed issue ratio, `LICENSE` clarity, and any signs of suspicious *forks* or *typosquatting*.
* **Self-Verification**:
  * **PowerShell v5.1**:

    ```powershell
    Invoke-RestMethod -Uri "https://api.github.com/repos/OWNER/REPO" | Select-Object full_name, description, stargazers_count, forks_count, open_issues_count, pushed_at, @{Name="license";Expression={$_.license.spdx_id}}
    ```
  * **CMD**:

    ```cmd
    curl -s https://api.github.com/repos/OWNER/REPO | findstr /I "full_name description stargazers_count forks_count open_issues_count pushed_at spdx_id"
    ```
  * **Linux / macOS**:

    ```bash
    curl -s https://api.github.com/repos/OWNER/REPO | grep -E '"full_name"|"description"|"stargazers_count"|"forks_count"|"open_issues_count"|"pushed_at"|"spdx_id"'
    ```

### Chapter 2: Safe Acquisition & Supply Chain

Inspect how to obtain the source code safely as well as supply chain risks (*dependency risk*).

* **What to audit**: Dependency files (`package.json`, `requirements.txt`, `Cargo.toml`, `go.mod`), *lockfiles*, version *pinning*, and unrecognized packages.
* **Self-Verification**:
  * **PowerShell v5.1**:

    ```powershell
    git clone --depth 1 https://github.com/OWNER/REPO.git audit_target
    Set-Location audit_target
    Get-ChildItem -File | Where-Object { $_.Name -match 'package|requirements|Cargo|go\.mod|Gemfile|pyproject|lock' } | Select-Object Name, Length
    ```
  * **CMD**:

    ```cmd
    git clone --depth 1 https://github.com/OWNER/REPO.git audit_target
    cd audit_target
    dir /b | findstr /I "package requirements Cargo go.mod Gemfile pyproject lock"
    ```
  * **Linux / macOS**:

    ```bash
    git clone --depth 1 https://github.com/OWNER/REPO.git audit_target && cd audit_target
    ls -la | grep -iE "package|requirements|Cargo|go\.mod|Gemfile|pyproject|lock"
    ```

### Chapter 3: Static Code Scan (Dangerous Patterns & Obfuscation)

Search for high-risk code patterns such as dynamic execution, *obfuscation*, credential access, or suspicious post-install scripts.

* **What to audit**: `eval`, `exec`, `child_process`, `subprocess`, `Invoke-Expression`, `base64`, *hardcoded tokens/webhooks*, `postinstall`, and compressed/minified files without *source maps*.
* **Self-Verification**:
  * **PowerShell v5.1**:

    ```powershell
    Get-ChildItem -Recurse -File -Exclude *.png,*.jpg,*.gif,*.ico,*.woff*,*.zip | Select-String -Pattern "eval\(|exec\(|Invoke-Expression|IEX |base64|webhook|discord\.com/api/webhooks|subprocess\.Popen|child_process" -CaseSensitive:$false | Select-Object -First 40 Path, LineNumber, Line
    ```
  * **CMD**:

    ```cmd
    findstr /S /I /N /C:"eval(" /C:"exec(" /C:"Invoke-Expression" /C:"base64" /C:"webhooks" /C:"subprocess" /C:"child_process" *.*
    ```
  * **Linux / macOS**:

    ```bash
    grep -rnI -iE "eval\(|exec\(|Invoke-Expression|IEX |base64|webhooks|subprocess\.Popen|child_process" . --exclude-dir=.git | head -n 40
    ```

### Chapter 4: Release Integrity, Binaries & Checksums

Ensure release *artifacts* (installers/binaries/zips) match official *checksums* and contain no suspicious modifications.

* **What to audit**: Availability of `SHA256SUMS`, *reproducible builds*, GitHub Actions workflows (`.github/workflows/`), and digital signatures (*code signing*).
* **Self-Verification**:
  * **PowerShell v5.1**:

    ```powershell
    Get-FileHash -Path ".\release_file.zip" -Algorithm SHA256
    ```
  * **CMD**:

    ```cmd
    certutil -hashfile "release_file.zip" SHA256
    ```
  * **Linux**:

    ```bash
    sha256sum release_file.zip
    ```
  * **macOS**:

    ```bash
    shasum -a 256 release_file.zip
    ```

### Chapter 5: Network, Telemetry & Website Surface

Audit domains, redirects, TLS certificates, *tracking scripts*, aggressive ads, *pop-ups*, and outbound connections.

* **What to audit**: HTTP security headers (`CSP`, `HSTS`, `X-Frame-Options`), third-party domains, *analytics/telemetry*, and potential *phishing/crypto-drainers*.
* **Self-Verification**:
  * **PowerShell v5.1**:

    ```powershell
    $r = Invoke-WebRequest -Uri "https://example.com" -Method Head -UseBasicParsing
    $r.Headers
    ```
  * **CMD**:

    ```cmd
    curl -I -L https://example.com
    ```
  * **Linux / macOS**:

    ```bash
    curl -I -L -s https://example.com
    ```

### Chapter 6: Usability & Value

Assess whether the project actually functions well as claimed.

* **What to audit**:
  * Documentation clarity (`README.md`, installation guides, *troubleshooting*).
  * Ease of use for both non-technical and technical users.
  * Cross-OS compatibility.
  * Value comparison against existing alternatives.
  * Hidden *freemium* limits, *paywalls*, or *rate limits*.
* **Self-Verification**:
  * Review `README.md`, recent *Issues*, and recent *Releases* directly in the repository, or run a version/help check (`--help`) in an isolated environment.

### Chapter 7: Safe Dynamic Testing (*Sandbox*)

Verify runtime behavior without endangering the host system.

* **What to audit**: Files created/modified, active network connections during execution, and resource consumption.
* **Recommended Environments**: Windows Sandbox, VM (VirtualBox/UTM/QEMU), non-root Docker container, or a separate browser profile.
* **Self-Verification (Monitor Network Connections During Testing)**:
  * **PowerShell v5.1**:

    ```powershell
    Get-NetTCPConnection -State Established | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess
    ```
  * **CMD**:

    ```cmd
    netstat -ano | findstr ESTABLISHED
    ```
  * **Linux**:

    ```bash
    ss -tunap
    ```
  * **macOS**:

    ```bash
    lsof -i -n -P
    ```

### Chapter 8: Scoring Matrix & Audit Summary

Provide a measurable score (scale 1–5 for each aspect), based only on the evidence gathered in Chapters 1–7:

| Audit Aspect | Score (1–5) | Findings Summary |
| :--- | :---: | :--- |
| Transparency & Open Source | \- | \- |
| Code Security & Supply Chain | \- | \- |
| Privacy & Minimal Telemetry | \- | \- |
| Release / Website Integrity | \- | \- |
| Usability & Added Value | \- | \- |

Conclude the report with:

1. **Key Findings** for each audit aspect, tied to the evidence behind them.
2. **Main Risks & Unverifiable Items**, clearly separated from verified facts.
3. **Additional Notes for Users** before using the project.
