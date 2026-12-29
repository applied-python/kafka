---
title: "Install Kafka"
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
-->

<p class="ap-step">Once per computer · about 30 minutes</p>

!!! important "Already have Kafka installed?"

    If you already have a working Kafka installation with data
    or configurations you need to preserve, skip these installation
    instructions and use your existing environment.

    These instructions are intended for setting up a new,
    local Kafka environment.

# Install Kafka Message Broker

> Set up **Apache Kafka** locally.

This may be challenging, but it is a one-time process.
Once installed, it works for many projects.

<details markdown>
<summary>Why?</summary>

Apache Kafka provides a local message broker for practicing streaming data
workflows.

Running Kafka locally gives a project a controlled place to create, send,
receive, and inspect streaming messages without using cloud services,
credit cards, or external accounts.

In many organizations, managing Apache Kafka is typically more data
engineering or platform engineering work.

Local Kafka setup supports streaming analytics experimentation, technical
practice, and skill development.

</details>

## 1. Open a New Terminal in VS Code

From the VS Code menu, select **Terminal > New Terminal**.
If **Terminal** is not visible, click the three dots (**...**).

<div class="ap-os" data-os="windows" markdown>

Read [Windows and WSL](windows-wsl.md) first.
Then start WSL in the new terminal:

```powershell
wsl
```

Your prompt will change to something like **username@DESKTOP:~$**.

<mark>**IMPORTANT:** Do all steps below in this WSL terminal.</mark>

</div>

## 2. Rename Your Terminal Tab to kafka

Right-click on your terminal tab name (e.g. **wsl**, **bash**, or **zsh**).
Select **Rename** (or press **F2**) and change the name to **kafka**.

## 3. Install Java

Install **OpenJDK 25**, the Java Development Kit (JDK)
we will use to run Kafka.

<div class="ap-os" data-os="windows linux" markdown>

**Ubuntu / Debian (including Windows WSL):**

```shell
sudo apt update

sudo apt install -y openjdk-25-jdk curl
```

</div>

<div class="ap-os" data-os="mac" markdown>

```shell
brew install openjdk@25
```

</div>

<div class="ap-os" data-os="linux" markdown>

**Red Hat / Fedora:**

```shell
sudo dnf install -y java-25-openjdk-devel curl
```

</div>

Expected output: **openjdk 25.x.x**.

## 4. Set JAVA_HOME

Kafka uses **JAVA_HOME** to locate Java.
Set it once so future terminals can find Java reliably.

Run the following commands (one at a time) to:

1. Set **JAVA_HOME**.
2. Update **PATH** to include Java.
3. Apply the changes to your current terminal session.

The **grep** (search) command searches for an existing configuration line.
The **||** operator runs the next command if the search fails.

<div class="ap-os" data-os="windows linux" markdown>

**Ubuntu / Debian (including Windows WSL):**

```shell
grep -qxF "export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-$(dpkg --print-architecture)" ~/.bashrc || echo "export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-$(dpkg --print-architecture)" >> ~/.bashrc

grep -qxF 'export PATH="$JAVA_HOME/bin:$PATH"' ~/.bashrc || echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.bashrc

source ~/.bashrc
```

</div>

<div class="ap-os" data-os="mac" markdown>

```shell
touch ~/.zshrc

grep -qxF "export JAVA_HOME=$(brew --prefix openjdk@25)/libexec/openjdk.jdk/Contents/Home" ~/.zshrc || echo "export JAVA_HOME=$(brew --prefix openjdk@25)/libexec/openjdk.jdk/Contents/Home" >> ~/.zshrc

grep -qxF 'export PATH="$JAVA_HOME/bin:$PATH"' ~/.zshrc || echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.zshrc

source ~/.zshrc
```

</div>

<div class="ap-os" data-os="linux" markdown>

**Red Hat / Fedora:**

```shell
grep -qxF 'export JAVA_HOME=/usr/lib/jvm/java-25-openjdk' ~/.bashrc || echo 'export JAVA_HOME=/usr/lib/jvm/java-25-openjdk' >> ~/.bashrc

grep -qxF 'export PATH="$JAVA_HOME/bin:$PATH"' ~/.bashrc || echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.bashrc

source ~/.bashrc
```

</div>

## 5. Verify JAVA_HOME and PATH

Run the following commands (one at a time) to:

1. Display **JAVA_HOME**.
2. Verify the Java version using **JAVA_HOME**.
3. Verify the Java version using **PATH**.

```shell
echo "$JAVA_HOME"

"$JAVA_HOME/bin/java" --version

java --version
```

- [ ] **JAVA_HOME** displays a directory path.
- [ ] Both version commands show **OpenJDK 25**.

**IMPORTANT:** Resolve any errors before continuing.

## 6. Download Kafka

Run the following commands (one at a time) to:

1. Change directory (cd) to your home directory (**~**).
2. Download (curl) the compressed Kafka archive (**.tgz**).
3. List (ls) the downloaded file name and size.

The two **curl** lines form one command.
The **||** operator tries the second download location if the first fails.

```shell
cd ~

curl -fLO https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz ||
curl -fLO https://archive.apache.org/dist/kafka/4.4.0/kafka_2.13-4.4.0.tgz

ls -lh kafka_2.13-4.4.0.tgz
```

- [ ] The downloaded file is named **kafka_2.13-4.4.0.tgz**.
- [ ] The file size is greater than 100 MB.

## 7. Extract and Set Up Kafka

**IMPORTANT:** These commands replace any existing **~/kafka**
directory.
If you need to preserve anything in this directory,
back it up before continuing.

Run the following command to:

1. Change directory (cd) to your home directory (**~**).
2. Extract (tar) the compressed Kafka archive.
3. Remove (rm) any existing **kafka** directory.
4. Rename (mv) the extracted directory to **kafka**.
5. Change directory (cd) to the **kafka** directory.
6. Change mode / permissions (chmod) to allow execution of shell scripts (**.sh**).
7. List (ls) the first (head) n entries in the **bin** directory.

The following is one command written across multiple lines.
The **&&** operator runs each subsequent step
only if the previous step succeeds.

```shell
cd ~ &&
tar -xzf kafka_2.13-4.4.0.tgz &&
rm -rf ~/kafka &&
mv kafka_2.13-4.4.0 ~/kafka &&
cd ~/kafka &&
chmod +x bin/*.sh &&
ls bin/ | head -n 40
```

Expected output:
file list including
**kafka-server-start.sh**,
**kafka-server-stop.sh**,
**kafka-topics.sh**, etc.

## 8. Initialize Kafka Storage

Run the following commands (one at a time) to:

1. Change directory (cd) to the **kafka** directory.
2. Generate a unique cluster ID.
3. Display (echo) the cluster ID.
4. Format Kafka storage using the standalone configuration.

```shell
cd ~/kafka

KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"

echo "Cluster ID: $KAFKA_CLUSTER_ID"

bin/kafka-storage.sh format --standalone -t "$KAFKA_CLUSTER_ID" -c config/server.properties
```

<!-- Preserve the distinction between listeners and advertised.listeners.
Binding to localhost has previously caused WSL connectivity issues.
Test Windows-to-WSL connectivity before changing either setting.
-->

## 9. One-Time Edit to server.properties

## 9. One-Time Edit to server.properties

Run the following commands (one at a time) to:

1. Change directory (cd) to the **kafka** directory.
2. Update (sed) **listeners** in **server.properties**.
3. Find (grep) and update (sed) **advertised.listeners**, or add it if missing.
4. Display (cat) the Kafka configuration file.
5. Display (cat) the Kafka storage metadata file.

The **grep** (search) command spans three lines.
A backslash (**\\**) continues a command on the next line.

```shell
cd ~/kafka

sed -i.bak 's|^listeners=PLAINTEXT://.*|listeners=PLAINTEXT://0.0.0.0:9092,CONTROLLER://localhost:9093|' ~/kafka/config/server.properties

grep -q '^advertised\.listeners=' ~/kafka/config/server.properties \
  && sed -i.bak 's|^advertised\.listeners=.*|advertised.listeners=PLAINTEXT://localhost:9092|' ~/kafka/config/server.properties \
  || echo "advertised.listeners=PLAINTEXT://localhost:9092" >> ~/kafka/config/server.properties

cat ~/kafka/config/server.properties

cat /tmp/kraft-combined-logs/meta.properties
```

<details markdown>
<summary>Kafka Listener Settings and Values</summary>

| Setting                    | Value                           |
| -------------------------- | ------------------------------- |
| **listeners** (broker)     | **PLAINTEXT://0.0.0.0:9092**    |
| **listeners** (controller) | **CONTROLLER://localhost:9093** |
| **advertised.listeners**   | **PLAINTEXT://localhost:9092**  |

- **listeners** specifies where Kafka accepts connections.
- **advertised.listeners** specifies where clients connect.
- **0.0.0.0** allows connections on all network interfaces.
- **localhost** refers to the local machine.

This distinction is important for Windows-to-WSL connectivity.

</details>

## Verification

Celebrate if you see lines like these at the end.
The two ID values will be different.

```text
cluster.id=SJN2qQhNQo21qqiuTF08aa
directory.id=_rPb2joAQ3O1PoGy3mPqHH
node.id=1
version=1
```

- [ ] A Cluster ID was printed.
- [ ] The last command shows a **cluster.id** line.

If things don't work, try a web search or an AI assistant.
When asking for help, share your commands, results, and screenshots.
