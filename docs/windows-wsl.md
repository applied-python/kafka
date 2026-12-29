---
title: "Windows: WSL"
---

<!-- Authoring and maintenance guidelines:
- On a page that could be read aloud,
  use two asterisks instead of backticks for code.
- Keep instructions general and reusable across projects.
- Avoid course-specific references.
- Preserve instructional details, e.g., change directory (cd).
- Group numbered instructions together, followed by commands.
- Instruct users to run one command at a time.
- Separate individual commands with a blank line.
- Keep multiline commands together without blank lines.
- Explain command chaining when introduced.
- Prefer standard, portable syntax.
- Minimize OS-specific branches and user decisions.
- Avoid brittle duplication of command arguments in prose.
- Keep version numbers consistent for global find and replace.
- Prefer safe, reliable, idempotent operations.
- Protect existing installations, configurations, and data.
- Preserve tested commands unless a change is necessary.
- Make minimal edits. Avoid unnecessary prose.
- Do not assume prior page.
- Make opening assumptions / instructions safe to repeat.
- Preserve terminal names across pages:
  kafka, topic, producer, consumer.
-->

<p class="ap-step">Windows only · once per computer</p>

# Windows and WSL

> Windows users need WSL before installing Kafka.
> Complete this page before following the Kafka setup steps.

<div class="ap-os" data-os="mac linux" markdown>

!!! note "Not needed on macOS or Linux"

    Kafka runs directly on macOS and Linux.
    Continue with [Set Up Kafka](https://professional-analytics.github.io/kafka-setup/).

</div>

<div class="ap-os" data-os="win" markdown>

## What is WSL?

**WSL** (Windows Subsystem for Linux) lets you run a Linux terminal
directly on Windows.
Kafka runs natively on Linux and macOS.
On Windows, it runs inside WSL.

## 1. Check Whether WSL Is Installed

Open PowerShell and run:

```powershell
wsl --list --verbose
```

If Ubuntu or Debian is the default distribution (marked with *)
and its VERSION is 2, skip to
[3. Verify WSL Works](#3-verify-wsl-works).

If no distribution is installed, continue with the installation steps.

If you have another WSL configuration,
see the [Microsoft WSL installation guide](https://learn.microsoft.com/windows/wsl/install).

## 2. Install WSL

In PowerShell (run as Administrator):

```powershell
wsl --install
```

Restart your machine when prompted.

## 3. Verify WSL Works

Open PowerShell and start a WSL session:

```powershell
wsl
```

Your prompt should change to show a Linux shell
(something like **username@machine:~$**).
Type **exit** to return to PowerShell.

- [ ] **wsl** opens a Linux prompt.

## Two Terminal Types in VS Code

Once your project is open in VS Code, you will use two types of terminals:

| Terminal       | Used for                                                   |
| -------------- | ---------------------------------------------------------- |
| **PowerShell** | Running Python (**uv run ...**), Git, all project commands |
| **WSL (bash)** | Starting and stopping Kafka, managing topics               |

## Open a WSL Terminal in VS Code

To open a WSL terminal in VS Code, either:

- Click the **+** arrow in the terminal panel
  and select **WSL** from the dropdown, or
- Open a PowerShell terminal and run:

```powershell
wsl
```

## Next

Continue with [Set Up Kafka](https://professional-analytics.github.io/kafka-setup/).

</div>
