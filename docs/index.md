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

<svg class="ap-network"
     viewBox="0 0 1200 220"
     preserveAspectRatio="xMaxYMid slice"
     xmlns="http://www.w3.org/2000/svg"
     aria-hidden="true"
     focusable="false">
<defs>
<filter id="ap-glow" x="-50%" y="-50%" width="200%" height="200%">
<feGaussianBlur stdDeviation="3" result="blur"/>
<feMerge>
<feMergeNode in="blur"/>
<feMergeNode in="blur"/>
<feMergeNode in="SourceGraphic"/>
</feMerge>
</filter>
</defs>

  <g class="ap-links">
    <path d="M440 130 L560 40 L720 60 L860 90 L1060 80 L1200 110"/>
    <path d="M500 220 L600 200 L640 120 L800 160 L980 150 L1120 180 L1200 160"/>
    <path d="M560 40 L640 120 L700 190"/>
    <path d="M720 60 L800 160 L900 210"/>
    <path d="M860 90 L940 30 L1020 20 L1160 40 L1200 20"/>
    <path d="M940 30 L980 150 L1060 80 L1160 40"/>
    <path d="M800 160 L860 90"/>
    <path d="M1060 80 L1120 180"/>
    <path d="M700 190 L800 160"/>
    <path d="M640 120 L720 60"/>
  </g>

  <g class="ap-pulses" filter="url(#ap-glow)">
    <path pathLength="100" style="--d: 7s; --t: 0s"
          d="M440 130 L560 40 L720 60 L860 90 L1060 80 L1200 110"/>
    <path pathLength="100" style="--d: 9s; --t: -3s"
          d="M500 220 L600 200 L640 120 L800 160 L980 150 L1120 180 L1200 160"/>
    <path pathLength="100" style="--d: 6s; --t: -1.5s"
          d="M860 90 L940 30 L1020 20 L1160 40 L1200 20"/>
    <path pathLength="100" style="--d: 5s; --t: -4s"
          d="M940 30 L980 150 L1060 80 L1160 40"/>
    <path pathLength="100" style="--d: 4s; --t: -2s"
          d="M720 60 L800 160 L900 210"/>
  </g>

  <g class="ap-nodes">
    <circle cx="560" cy="40" r="2.5"/>
    <circle cx="640" cy="120" r="2.5"/>
    <circle cx="720" cy="60" r="2.5"/>
    <circle cx="800" cy="160" r="2.5"/>
    <circle cx="860" cy="90" r="2.5"/>
    <circle cx="940" cy="30" r="2.5"/>
    <circle cx="980" cy="150" r="2.5"/>
    <circle cx="1060" cy="80" r="2.5"/>
    <circle cx="1120" cy="180" r="2.5"/>
    <circle cx="1160" cy="40" r="2.5"/>
    <circle cx="700" cy="190" r="2.5"/>
    <circle cx="600" cy="200" r="2.5"/>
    <circle cx="1020" cy="20" r="2.5"/>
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

Before working with Kafka, complete
[Set Up Kafka](https://professional-analytics.github.io/kafka-setup/).

By the end of preparing a Kafka project you will have:

- The Kafka broker running as a local service
- A topic created for your project (used to broker messages)
- **Four terminals** open and ready:
  1. Kafka broker running (tab name: **kafka**)
  2. Kafka topic management (tab name: **topics**)
  3. Producer ready to send messages (tab name: **producer**)
  4. Consumer ready to receive messages (tab name: **consumer**)

## Tasks

### Each work session

- [Start Kafka](start-kafka.md): start the broker in its own terminal.
- [Manage Terminals](many-terminals.md): open terminals
  for the broker, topics, producer, and consumer.
- [Stop Kafka](stop-kafka.md): shut down the broker cleanly when you finish.

### Once per project, or as needed

- [Create a Topic](create-topic.md): create the project's topic.
- [Manage Topics](manage-topics.md): list, describe, and delete topics.

## Working on a Kafka Project

Project instructions are provided with the project.
Use the [EPIC Workflows](https://professional-analytics.github.io/epic/)
to explore, modify, and build on a project.

## After Finishing a Work Session

Follow [Stop Kafka](stop-kafka.md)
to shut down the broker cleanly when you finish a work session.
Do not leave Kafka running.
Streaming analytics can keep running indefinitely.
**ALWAYS shut down** at the end of a work session.

## Troubleshooting

Common Kafka workflow problems include:

- Kafka not found in PATH
- Port 9092 already in use
- Kafka broker not running

For installation problems, see
[Set Up Kafka](https://professional-analytics.github.io/kafka-setup/).

If things don't work, try a web search or an AI assistant.
When asking for help, share your commands, results, and screenshots.
