---
title: "Manage Topics"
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

<p class="ap-step">As needed</p>

# Manage Kafka Topics

Kafka topics are **infrastructure**.
They exist independently of any code.
They are created once, producers fill them, consumers read them.

<details markdown>
<summary>Why?</summary>

Kafka topics are part of the streaming data infrastructure.

Creating, listing, describing, and deleting topics are useful skills for
working with streaming data systems.

Topic management helps confirm that the correct topic exists, inspect topic
details, and remove old project or test topics.

These checks help verify the streaming environment before producer or
consumer code is run.

</details>

## Before You Start

Kafka must be running before any of these commands will work.
See [Set Up Kafka](https://professional-analytics.github.io/kafka-setup/) if you have not set up Kafka yet.
See [Start Kafka](start-kafka.md) if you have not started Kafka yet.

## Open a Terminal

From the VS Code menu, select **Terminal > New Terminal**.
If **Terminal** is not visible, click the three dots (**...**).

<div class="ap-os" data-os="windows" markdown>

Run commands for Kafka and topics in **WSL**, not PowerShell.
The Kafka CLI scripts are **.sh** files and require a Linux shell.

```powershell
wsl
```

Your prompt will change to something like **username@DESKTOP:~$**.
Do all steps in this WSL terminal.

</div>

**Recommended:** rename the terminal to **topics**.
Right-click the terminal tab, choose **Rename** (or press **F2**),
and type **topics**.

## Kafka Topics Shell Script (Provided)

**kafka-topics.sh** is a shell script.
A shell script runs in a terminal.
The shell script manages topics directly in the running Kafka service.

The script is provided in **~/kafka/bin**.
Running **cd ~/kafka** first ensures you are always in the right place.

## Topic Commands

Every kafka-topics command follows the same pattern:

```shell
kafka-topics.sh  --flag  --argument value  --argument value ...
```

- **--flag** tells the script the action to take
- **--argument value** provides details for that action
- **--bootstrap-server** tells how to find the Kafka service

| Argument                 | Required                 | Description                                                          |
| ------------------------ | ------------------------ | -------------------------------------------------------------------- |
| **--bootstrap-server**   | Always                   | Address of the Kafka broker. Use **localhost:9092** for local Kafka. |
| **--topic**              | create, describe, delete | The name of the topic to act on.                                     |
| **--partitions**         | create only              | Count of partitions to create. Use **1** for local development.      |
| **--replication-factor** | create only              | Count of message copies to keep. Use **1** for local development.    |

The **\\** at the end of a line means the command continues on the next line.

## Create a Topic (Change Name as Needed)

Run this once before running a producer
that will send messages to this topic for the first time.

This is just an example.
**Change the name of the topic as needed.**

```shell
cd ~/kafka

bin/kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1 \
  --topic streaming-02-kafka-case
```

## List Topics

The **--list** flag lists existing topics.

```shell
cd ~/kafka

bin/kafka-topics.sh --list \
  --bootstrap-server localhost:9092
```

## Describe a Topic

The **--describe** flag describes a topic.
It shows partition count, replication, leader, and current offsets.
Run this after a producer to see how many messages are stored.

```shell
cd ~/kafka

bin/kafka-topics.sh --describe \
  --bootstrap-server localhost:9092 \
  --topic streaming-02-kafka-case
```

## Delete a Topic (Change Name as Needed)

Deleting a topic removes all its messages permanently.
Use this to start completely fresh.

After deleting, recreate the topic before running a producer
that produces messages to this topic again.

This is just an example.
**Change the name of the topic as needed.**

```shell
cd ~/kafka

bin/kafka-topics.sh --delete \
  --bootstrap-server localhost:9092 \
  --topic streaming-02-kafka-case
```

## Quick Reference

**Change the name of the topic as needed.**

```shell
cd ~/kafka

bin/kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1 \
  --topic streaming-02-kafka-case

bin/kafka-topics.sh --list \
  --bootstrap-server localhost:9092

bin/kafka-topics.sh --describe \
  --bootstrap-server localhost:9092 \
  --topic streaming-02-kafka-case

bin/kafka-topics.sh --delete \
  --bootstrap-server localhost:9092 \
  --topic streaming-02-kafka-case
```
