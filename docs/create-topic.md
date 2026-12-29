---
title: "Create a Topic"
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

<p class="ap-step">Once per project</p>

# Create a Kafka Topic

> Create a topic for the project.

<details markdown>
<summary>Why?</summary>

A Kafka topic gives the project a named place to send specific streaming messages.

Creating a project topic keeps those messages separate from
other projects, examples, and tests.

A producer must know the topic name and ensure the topic exists
**before** sending messages to that topic.

A topic must exist **before** a consumer can begin
consuming messages from that topic.

</details>

## 1. Open a New Terminal in VS Code

If you already have a terminal named **topics**, use it.
Otherwise, select **Terminal > New Terminal** from the VS Code menu.
If **Terminal** is not visible, click the three dots (**...**).

<div class="ap-os" data-os="windows" markdown>

Open a **WSL** terminal (see [Windows and WSL](windows-wsl.md)).
Your prompt will change to something like **username@DESKTOP:~$**.

**IMPORTANT:** Do all steps below in this WSL terminal.

</div>

## 2. Rename Your Terminal Tab to topics

Right-click on your terminal tab name (e.g. **wsl**, **bash**, or **zsh**).
Select **Rename** (or press **F2**) and change the name to **topics**.

## 3. Create a Topic (Change Name as Needed)

Each project provides a recommended name for the topic.
The following commands create an example topic: **streaming-02-kafka-case**.

```shell
cd ~/kafka

bin/kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1 \
  --topic streaming-02-kafka-case
```

## 4. Verify

Use the **--list** flag to see existing topics.

```shell
cd ~/kafka

bin/kafka-topics.sh --list \
  --bootstrap-server localhost:9092
```

- [ ] Your topic name shows up in the list.

If it does, you have successfully created a Kafka topic.
We can now broker messages between analytics applications.

If not, retrace your steps.
Verify each step as you go and use the course discussions to get help.

## More About Topics

A Kafka topic is a named **stream of messages** stored on the Kafka broker.

- **Producers write messages into** the topic.
- **Consumers read messages from** the topic.

### Topic Messages

Messages are stored in the topic
in the order they arrive and stored until explicitly deleted.

A consumer can always go back and read the topic from the beginning.

### Distributed and Decoupled

We run a producer and a consumer together for convenience.
But in reality, the producer may be running on a website in Utah.
The consumer may be running in a commercial cloud.

Using topics means producers and consumers
don't need to know about each other.
The system is **distributed**, with analytics running far
from where messages are created.

To communicate, they just need the location and name of the topic.

Our Kafka broker is hosted on our machine with the same address for all projects.

Each project uses a unique topic name for messages.
See your project README.md for the suggested topic name.

### Reliable and Scalable

Streaming systems must be reliable; they cannot lose messages.
Streaming systems must be scalable; sometimes one machine is enough,
and sometimes a massive cluster (group) of many machines is required.

Each topic has a name,
one or more partitions (a way of dividing messages for processing),
and a **replication factor** (how many times the topic is duplicated for reliability).

For local development we use **one partition and one replica**.

## Next

See [Manage Topics](manage-topics.md) for
how to create more topics,
how to delete them and start fresh,
how to list all topics,
and how to get more information about a topic
(including how many messages are on the topic).
