---
title: Kafka
hide:
  - navigation
  - toc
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

<div class="ap-hero">

<!-- Four terminals start in order: Kafka, Topic, Producer, Consumer. Then messages flow. -->
<svg class="ap-art"
     viewBox="340 6 312 162"
     preserveAspectRatio="xMaxYMid meet"
     xmlns="http://www.w3.org/2000/svg"
     aria-hidden="true"
     focusable="false">
  <g class="ap-cycle">
    <path class="ap-line" d="M490 112 L524 68 M580 68 V102"/>
    <g class="ap-show" style="--s: 3">
      <rect class="ap-box" x="370" y="14" width="120" height="54" rx="6" stroke="var(--ap-c1)"/>
      <circle cx="380" cy="24" r="2.5" fill="var(--ap-c1)"/>
      <circle cx="389" cy="24" r="2.5" fill="#3d4643"/>
      <circle cx="398" cy="24" r="2.5" fill="#3d4643"/>
      <text class="ap-start" x="380" y="52">&gt; Kafka</text>
      <rect class="ap-cursor" x="470" y="41" width="7" height="13" fill="var(--ap-c1)"/>
    </g>
    <g class="ap-show" style="--s: 13">
      <rect class="ap-box" x="520" y="14" width="120" height="54" rx="6" stroke="var(--ap-c2)"/>
      <circle cx="530" cy="24" r="2.5" fill="var(--ap-c2)"/>
      <circle cx="539" cy="24" r="2.5" fill="#3d4643"/>
      <circle cx="548" cy="24" r="2.5" fill="#3d4643"/>
      <text class="ap-start" x="530" y="52">&gt; Topic</text>
      <rect class="ap-cursor" x="620" y="41" width="7" height="13" fill="var(--ap-c2)"/>
    </g>
    <g class="ap-show" style="--s: 23">
      <rect class="ap-box" x="370" y="102" width="120" height="54" rx="6" stroke="var(--ap-c3)"/>
      <circle cx="380" cy="112" r="2.5" fill="var(--ap-c3)"/>
      <circle cx="389" cy="112" r="2.5" fill="#3d4643"/>
      <circle cx="398" cy="112" r="2.5" fill="#3d4643"/>
      <text class="ap-start" x="380" y="140">&gt; Producer</text>
      <rect class="ap-cursor" x="470" y="129" width="7" height="13" fill="var(--ap-c3)"/>
    </g>
    <g class="ap-show" style="--s: 33">
      <rect class="ap-box" x="520" y="102" width="120" height="54" rx="6" stroke="var(--ap-c4)"/>
      <circle cx="530" cy="112" r="2.5" fill="var(--ap-c4)"/>
      <circle cx="539" cy="112" r="2.5" fill="#3d4643"/>
      <circle cx="548" cy="112" r="2.5" fill="#3d4643"/>
      <text class="ap-start" x="530" y="140">&gt; Consumer</text>
      <rect class="ap-cursor" x="620" y="129" width="7" height="13" fill="var(--ap-c4)"/>
    </g>
    <circle class="ap-send" style="--s: 46" r="4.5" fill="var(--ap-c5)"/>
    <circle class="ap-send" style="--s: 55" r="4.5" fill="var(--ap-c5)"/>
    <circle class="ap-send" style="--s: 64" r="4.5" fill="var(--ap-c5)"/>
    <circle class="ap-send" style="--s: 73" r="4.5" fill="var(--ap-c5)"/>
  </g>
</svg>

<div class="ap-hero-text">
  <p class="ap-kicker">Professional Analytics</p>
  <h1>Kafka.</h1>
  <p class="ap-lede">Stream messages.
  Use a four-terminal workflow
  to manage Kafka for each project.</p>
</div>

<button type="button" class="ap-animation-toggle" hidden>Pause animation</button>

</div>

<div class="ap-os-picker"></div>

Apache Kafka is a message broker used in streaming data projects.
It runs as a local service on your machine and must be installed and
running before the Python producers or consumers can work.

Before you start, complete [Set Up Kafka](https://professional-analytics.github.io/kafka-setup/)
once per computer.
If Kafka is already installed and working, continue with the tasks below.

## Kafka Workflows

### Each work session

Start with [Manage Terminals](many-terminals.md).
It takes you through **four terminals**, in this order:

1. **kafka**: [Start Kafka](start-kafka.md) and leave it running.
2. **topics**: [Create a Topic](create-topic.md) for your project, if it doesn't exist yet.
3. **producer**: run the project's producer to send messages.
4. **consumer**: run the project's consumer to receive messages.

When you finish, [Stop Kafka](stop-kafka.md).

### Once per project, or as needed

- [Manage Topics](manage-topics.md): list, describe, and delete topics.

## Working on a Kafka Project

Project instructions are provided with the project.
Use the [EPIC Workflows](https://professional-analytics.github.io/epic/)
to explore, modify, and build on a project.

## After Finishing a Work Session

Follow [Stop Kafka](stop-kafka.md)
to shut down the broker cleanly when you finish a work session.
Streaming analytics can keep running indefinitely,
so do not leave Kafka running by accident.
If a project calls for a longer run, such as once an hour for a day,
decide when it ends, keep the computer awake, and stop Kafka then.
**ALWAYS shut down** when the work is done.

## Troubleshooting

Common Kafka workflow problems include:

- Kafka not found in PATH
- Port 9092 already in use
- Kafka broker not running

For installation problems, see
[Set Up Kafka](https://professional-analytics.github.io/kafka-setup/).

If things don't work, try a web search or an AI assistant.
When asking for help, share your commands, results, and screenshots.
