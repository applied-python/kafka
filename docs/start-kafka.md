---
title: "Start Kafka"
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

# Start Kafka Message Broker Service

> Start **Apache Kafka** locally.

<details markdown>
<summary>Why?</summary>

Apache Kafka must be running before topics, producers, and consumers can
work.

The Kafka broker service manages topics, accepts messages from producers,
and makes messages available to consumers.

**Starting Kafka** at the beginning of each streaming project session is
necessary so the local message broker is available while project messages
are flowing.

**Keeping Kafka running** during the work session is necessary because topics,
producers, and consumers depend on the broker service.

**Restarting Kafka** after closing the VS Code terminal or VS Code is necessary
because closing the terminal automatically stops the local Kafka service.

</details>

## Before You Start

1. Complete [Set Up Kafka](https://professional-analytics.github.io/kafka-setup/) successfully.
2. In the project, copy **.env.example** (committed) to **.env**
   (not committed, possible secrets).

<div class="ap-os" data-os="windows" markdown>

**Windows only:** in **.env** and **.env.example**, uncomment this line
by removing the leading **#**:

```text
KAFKA_BROKER_ADDRESS_FAMILY=v6
```

WHY: On Windows with WSL2, **localhost** resolves to **::1** (IPv6).
The default **any** tries IPv4 first, which fails.
Setting **v6** tells the Kafka client to use IPv6 directly.

Use **WSL** terminals for Kafka and topics.
Use **PowerShell** terminals for the project, producers, and consumers.

</div>

## 1. Open a Terminal

From the VS Code menu, select **Terminal > New Terminal**.
If **Terminal** is not visible, click the three dots (**...**).

<div class="ap-os" data-os="windows" markdown>

Choose **WSL** as the terminal type, or type:

```powershell
wsl
```

Your prompt will change to something like **username@DESKTOP:~$**.

</div>

**Recommended:** rename the terminal to **kafka**.
Right-click the terminal tab, choose **Rename** (or press **F2**),
and type **kafka**.

## 2. Verify Java

Verify Java is available in this terminal.

```shell
echo "$JAVA_HOME"

"$JAVA_HOME/bin/java" --version
```

If you get **java: command not found**,
Java is not installed or not on your PATH.
Work through [Set Up Kafka](https://professional-analytics.github.io/kafka-setup/) and verify each step.
The remaining steps will not work until
**java --version** returns a number.

## 3. Rebuild Cluster ID (As Needed)

You must have Java installed and on the path.
You must be in the **~/kafka** folder for these commands to work.
Run each command by itself by pasting into your terminal
and pressing **Enter** or **Return**. Inspect the output.

```shell
cd ~/kafka

rm -rf /tmp/kraft-combined-logs

KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"

echo "Cluster ID: $KAFKA_CLUSTER_ID"

bin/kafka-storage.sh format --standalone -t "$KAFKA_CLUSTER_ID" -c config/server.properties
```

## 4. Start Kafka Server

```shell
cd ~/kafka

bin/kafka-server-start.sh config/server.properties
```

## Verification

The last line of output should look something like this:

```text
[KafkaRaftServer nodeId=1] Kafka Server started (kafka.server.KafkaRaftServer)
```

- [ ] The output ends with **Kafka Server started**.

!!! warning "Keep this terminal open and the service running"

    **Keep this terminal open** and do **NOT use it for any other commands.**
    It is running the Kafka service.
    If this terminal is closed or you exit VS Code, it will stop the Kafka service.
    The Kafka service must be running when working on a Kafka project.

In VS Code, you'll see a list of active terminals as icons
down the right side of the terminal panel.

For every Kafka project, you will need to start Kafka and
have it running in its own terminal while working on the project.

Open a new terminal in VS Code to work on Python as usual.
See [Manage Terminals](many-terminals.md).

## If Something Goes Wrong

<details markdown>
<summary>Port 9092 already in use</summary>

Another Kafka process may still be running.
Find and stop it:

```shell
sudo lsof -i :9092
sudo kill <PID>
```

</details>

<details markdown>
<summary>Storage already formatted (re-running step 3)</summary>

If you see **Log directory /tmp/kraft-combined-logs is already formatted**,
either delete the directory and reformat, or skip formatting; it is already ready.

```shell
rm -rf /tmp/kraft-combined-logs
# then rerun the format command
```

</details>
