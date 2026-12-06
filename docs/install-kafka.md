---
title: "Install Kafka"
---

<!-- On a page that could be read aloud,
use two asterisks instead of backticks
for code. -->

<p class="ap-step">Once per computer · about 30 minutes</p>

# Install Kafka Message Broker

> Set up **Apache Kafka** locally.

This may be challenging, but it is a one-time process.
Once we get it set up successfully, we use it throughout the course.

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

**IMPORTANT:** Do all steps below in this WSL terminal.

</div>

## 2. Rename Your Terminal Tab to kafka

Right-click on your terminal tab name (e.g. **wsl**, **bash**, or **zsh**).
Select **Rename** (or press **F2**) and change the name to **kafka**.

## 3. Install Java 17+

Kafka 4.2 supports Java 17, 21, and 25.
We recommend Java 17 because it is likely the most stable baseline required
for Kafka 4.x and is widely available across machines.

<div class="ap-os" data-os="windows linux" markdown>

**Windows WSL / Ubuntu / Debian:**

```shell
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-17-jdk curl wget
java --version
```

</div>

<div class="ap-os" data-os="mac" markdown>

```shell
brew install openjdk@17
java --version
```

</div>

<div class="ap-os" data-os="linux" markdown>

**Red Hat / Fedora:**

```shell
sudo dnf install -y java-17-openjdk java-17-openjdk-devel curl wget
java --version
```

</div>

Expected output: **openjdk 17.x.x** or higher.

## 4. Set JAVA_HOME

Kafka scripts may use **JAVA_HOME**.
Set it once so future terminals can find Java reliably.

**IMPORTANT:** If your Java installs to a different location,
you must use that path instead.

<div class="ap-os" data-os="windows" markdown>

Most Windows computers (AMD/Intel):

```shell
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
```

Windows on ARM:

```shell
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-arm64' >> ~/.bashrc
```

Then:

```shell
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

</div>

<div class="ap-os" data-os="mac" markdown>

Apple Silicon:

```shell
echo 'export JAVA_HOME=/opt/homebrew/opt/openjdk@17' >> ~/.zshrc
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Intel:

```shell
echo 'export JAVA_HOME=/usr/local/opt/openjdk@17' >> ~/.zshrc
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

</div>

<div class="ap-os" data-os="linux" markdown>

Ubuntu / Debian:

```shell
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Red Hat / Fedora:

```shell
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk' >> ~/.bashrc
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

</div>

## 5. Verify JAVA_HOME and Path

Verify JAVA_HOME, Path, and version:

```shell
echo "$JAVA_HOME"
"$JAVA_HOME/bin/java" --version
java --version
```

- [ ] **JAVA_HOME** prints a path.
- [ ] Both version commands show **17** or higher.

## 6. Download Kafka

Use the commands below to:

1. change directory (cd) to home directory (~)
2. download the tar gzip (.tgz) file
3. list the properties for the file to verify

```shell
cd ~

curl -O https://downloads.apache.org/kafka/4.2.0/kafka_2.13-4.2.0.tgz

ls -la kafka_2.13-4.2.0.tgz
```

Expected output: File listed at approximately 136 MB.

**If the download fails**, try the mirror:

```shell
curl -O https://archive.apache.org/dist/kafka/4.2.0/kafka_2.13-4.2.0.tgz
```

## 7. Extract and Set Up Kafka

Run the commands below one at a time to:

1. extract the file contents
2. remove (rm) the kafka folder
3. rename (mv) the versioned folder to just **kafka**
4. cd into the new kafka directory
5. change permissions to allow execute of the script files (.sh)
6. verify by listing contents of bin dir (first 10 lines)

```shell
tar -xzf kafka_2.13-4.2.0.tgz

rm -rf kafka

mv kafka_2.13-4.2.0 kafka

cd ~/kafka

chmod +x bin/*.sh

ls bin/ | head -10
```

Expected output:
script files including **kafka-server-start.sh**, **kafka-topics.sh**, etc.

## 8. Configure Kafka

```shell
echo "$JAVA_HOME"

"$JAVA_HOME/bin/java" --version
```

Generate a unique cluster ID.
**IMPORTANT:** verify you get an actual value for the Cluster ID.
Then, format storage using the standalone config.

```shell
cd ~/kafka

KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"

echo "Cluster ID: $KAFKA_CLUSTER_ID"

bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties
```

## 9. One-Time Edit to server.properties

Use the following commands to edit the
Kafka **server.properties** file and:

1. Find the listeners line and update it
2. Find the advertised.listeners line and update it (or add if missing)

```shell
cd ~/kafka

sed -i 's|^listeners=PLAINTEXT://.*|listeners=PLAINTEXT://0.0.0.0:9092,CONTROLLER://localhost:9093|' ~/kafka/config/server.properties

grep -q "^advertised.listeners" ~/kafka/config/server.properties \
  && sed -i 's|^advertised.listeners=.*|advertised.listeners=PLAINTEXT://localhost:9092|' ~/kafka/config/server.properties \
  || echo "advertised.listeners=PLAINTEXT://localhost:9092" >> ~/kafka/config/server.properties

clear

cat ~/kafka/config/server.properties
```

## Verification

Celebrate if you see the expected output:
a UUID printed, then **Formatting /tmp/kraft-combined-logs** like this:

```text
Bootstrap metadata: BootstrapMetadata(records=[ApiMessageAndVersion(FeatureLevelRecord(name='metadata.version', featureLevel=29) at version 0), ApiMessageAndVersion(FeatureLevelRecord(name='eligible.leader.replicas.version', featureLevel=1) at version 0), ApiMessageAndVersion(FeatureLevelRecord(name='group.version', featureLevel=1) at version 0), ApiMessageAndVersion(FeatureLevelRecord(name='share.version', featureLevel=1) at version 0), ApiMessageAndVersion(FeatureLevelRecord(name='streams.version', featureLevel=1) at version 0), ApiMessageAndVersion(FeatureLevelRecord(name='transaction.version', featureLevel=2) at version 0)], metadataVersionLevel=29, source=format command)
Formatting dynamic metadata voter directory /tmp/kraft-combined-logs with metadata.version 4.2-IV1.
```

- [ ] A Cluster ID was printed.
- [ ] Formatting reported **/tmp/kraft-combined-logs**.
- [ ] **server.properties** shows the updated **listeners** and **advertised.listeners** lines.

If things don't work, try a web search or LLM AI.
Share your commands, results, and screenshots in the course discussions
and we can help.
