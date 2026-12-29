---
title: "Manage Terminals"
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

<p class="ap-step">Each work session</p>

# Managing Many Terminals in VS Code

Streaming projects require multiple terminals running at the same time.
Each terminal has a specific job.
This guide explains what each one is for and how to set them up.

## Why Multiple Terminals?

In a streaming system, different processes run independently and simultaneously.
Your laptop simulates this with separate terminals:

| Terminal                 | Job                            | After startup            |
| ------------------------ | ------------------------------ | ------------------------ |
| **Terminal 1: Kafka**    | Keeps the Kafka broker running | Minimize and leave alone |
| **Terminal 2: Topics**   | Create, inspect, delete topics | Close when done          |
| **Terminal 3: Producer** | Sends messages to the topic    | Watch while running      |
| **Terminal 4: Consumer** | Reads messages from the topic  | Watch while running      |

Terminals 1 and 2 are infrastructure setup.
Terminals 3 and 4 display live action to monitor.

<div class="ap-os" data-os="windows" markdown>

**Windows:** Terminals 1 and 2 are **WSL** terminals.
Terminals 3 and 4 are **PowerShell** terminals.

</div>

## 1. Open Terminal 1 to Start Kafka

If you already have a **kafka** terminal, use it.
Otherwise:

1. From the VS Code menu, select **Terminal > New Terminal**.
   If **Terminal** is not visible, click the three dots (**...**).
   Or press **Ctrl** + **Shift** + **backtick (`)**.
2. Right-click the new terminal tab and choose **Rename**.
3. Name it **kafka**.

Each terminal appears as a tab at the bottom of the screen.
Click the tab name to switch between terminals.

If Kafka is not already running, follow [Start Kafka](start-kafka.md).

Once Kafka is running, you do not need to watch this terminal.
Leave it open in the background. **Do not close it.**
Closing the terminal stops the Kafka service.

## 2. Open Terminal 2 to Create a Topic

1. Open a second terminal (**Terminal > New Terminal**).
2. Right-click the new terminal tab and choose **Rename**.
3. Name it **topics**.

Use this terminal to create, inspect, and delete a topic.
See [Create a Topic](create-topic.md) for the exact commands.

Once your topic exists, you can close this terminal or leave it in the background.

## 3. Open Terminal 3 to Run the Producer

1. Open a third terminal (**Terminal > New Terminal**).
2. Right-click the new terminal tab and choose **Rename**.
3. Name it **producer**.

--8<-- "windows-sac-guard.md"

This is where you will run the project's producer, for example:

```shell
uv run python -m streaming.kafka_producer_case
```

## 4. Open Terminal 4 to Run the Consumer

1. Open a fourth terminal (**Terminal > New Terminal**).
2. Right-click the new terminal tab and choose **Rename**.
3. Name it **consumer**.

--8<-- "windows-sac-guard.md"

This is where you will run the project's consumer, for example:

```shell
uv run python -m streaming.kafka_consumer_case
```

## Viewing the Producer and Consumer Side by Side

Once Kafka is running and your topic exists,
you want to watch the producer and consumer at the same time.
Here are two ways to do that.

<details markdown>
<summary>Show the two ways</summary>

### Option A. Split the Terminal Panel (Simpler)

This keeps the terminal at the bottom and splits it into two side-by-side panes.

1. Close the file explorer to gain width: **View > Explorer** or **Ctrl** + **B**
2. Click on the producer terminal tab to make it active
3. Click the **split terminal** button in the top-right corner of the terminal panel
   (it looks like a rectangle split by a vertical line)
   or right-click the tab and choose **Split Terminal**
4. In the new right-hand pane, click the consumer terminal tab to bring it forward

You now have the producer on the left and the consumer on the right,
both visible at the same time at the bottom of the screen.

```text
┌─────────────────────────────────────────────┐
│                                             │
│           VS Code Editor Area               │
│         (file open here or empty)           │
│                                             │
├────────────────────┬────────────────────────┤
│  Terminal 3        │  Terminal 4            │
│  Producer          │  Consumer              │
│                    │                        │
│  > uv run python   │  > uv run python       │
│    -m streaming.   │    -m streaming.       │
│    producer_case   │    consumer_case       │
└────────────────────┴────────────────────────┘
```

### Option B. Full-Width Terminals Replacing the Editor (More Space)

This moves your terminals into the editor area for maximum visibility.
Use this when you want to focus entirely on watching messages flow.

1. Close the file explorer: **Ctrl** + **B**
2. Right-click the **producer terminal tab** and choose **Move Terminal into Editor Area**.
   The terminal now fills the editor space.
3. Right-click the **consumer terminal tab** and choose **Move Terminal into Editor Area**.
4. Drag one terminal tab to the right half of the screen to split them side by side.

```text
┌────────────────────┬────────────────────────┐
│  Terminal 3        │  Terminal 4            │
│  Producer          │  Consumer              │
│                    │                        │
│  Sending message   │  Consumed message      │
│  key=US-MO ...     │  key=US-MO ...         │
│  Sending message   │  Consumed message      │
│  key=US-CA ...     │  key=US-CA ...         │
│                    │                        │
└────────────────────┴────────────────────────┘
```

To go back to editing files, drag the terminal tabs back down to the terminal panel
or open a file normally. VS Code will restore the editor area.

</details>

## Recommendations

<details markdown>
<summary>Show tips</summary>

- **Rename your terminals** so you know which is which.
  Right-click a terminal tab and choose **Rename**.
  Suggested names: **kafka**, **topics**, **producer**, **consumer**.
- **Do not close Terminal 1 (Kafka)** until you are completely done for the session.
  If Kafka stops, the producer and consumer will both fail.
- **Small laptop screen?**
  Drop the terminal font size to make more text visible:
  open Settings (**Ctrl** + **,**), search **terminal font size**, and set it to 12 or 11.
- **Lost track of which terminal is which?**
  Click each tab and look at what command was last run.
  The terminal history stays visible until you close it.

</details>
