---
title: "Stop Kafka"
---

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

<p class="ap-step">End of each work session</p>

# Stop Kafka Service

> Stop Apache Kafka when you are done working.

<details markdown>
<summary>Why?</summary>

Apache Kafka should be stopped when the streaming work session is finished.

Stopping Kafka gracefully gives the local broker service time to shut down
cleanly instead of being interrupted suddenly.

A clean shutdown helps avoid leftover terminal processes, locked files, or
confusing errors the next time Kafka is started.

Even though Kafka usually stops when the VS Code terminal is closed,
stopping it intentionally is a good professional habit
when working with local services.

</details>

## When

Whenever you are done working on a project that uses
the Kafka message broker service.

## Stop Kafka With Ctrl + C

Kafka runs in the foreground in the terminal where you started it.
Go to the terminal where Kafka is running
<span class="ap-os" data-os="windows">(the **WSL** terminal)</span>.

Press the **Ctrl** key and **C** key together (**Ctrl** + **C**).

Wait for the command prompt to return.

- [ ] The command prompt is back in the **kafka** terminal.

## Next Work Session

The next time you work on this project:

1. Follow [Start Kafka](start-kafka.md).
2. Leave the Kafka terminal open.
3. Run the Python producer and consumer from Python.

## Important

You only need to run [Install Kafka](install-kafka.md) once per machine.

Use [Start Kafka](start-kafka.md) each time you begin working.

Use [Stop Kafka](stop-kafka.md) when you finish a work session.
