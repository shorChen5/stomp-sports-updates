# ⚽ STOMP Sports Updates

> **Real-time match reporting with a Java server, a C++ client and a Python database service**

---

## 🧭 Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [How to Run](#how-to-run)
- [Example Match](#example-match)
- [Client Commands](#client-commands)
- [Server Architecture](#server-architecture)
- [Contributors](#contributors)

---

<a name="introduction"></a>

## 📘 Introduction

**STOMP Sports Updates** lets users follow a match, publish play-by-play updates and save a summary from a specific reporter. Each match has its own channel, so two people can cover the same game and subscribers can read their accounts separately.

We built this project as our third assignment in the **SPL** course at **Ben-Gurion University of the Negev**. The same client works with both server implementations, so you can compare how they handle concurrent connections.

---

<a name="features"></a>

## ✨ Features

- 📡 **Live subscriptions** – Join multiple match channels and receive updates as other users publish them.
- 📝 **Match reporting** – Load a JSON file and publish each event as a separate STOMP message.
- 📊 **Game summaries** – Export event times, names and descriptions for one match and one reporter.
- 🧵 **Two server modes** – Run the same messaging protocol with Thread Per Client or Reactor.
- 🗃 **Server reports** – View registrations, login history and reported filenames from the server console.

---

<a name="technology-stack"></a>

## 🛠 Technology Stack

| Component | Built with |
|---|---|
| [Messaging server](server/src/main/java/bgu/spl/net/impl/stomp) | Java, Maven, TCP sockets and Java NIO |
| [Command-line client](client/src) | C++17, Boost.Asio, `std::thread` and nlohmann/json |
| [Database service](data/sql_server.py) | Python 3, `socket`, `threading` and SQLite |
| Communication | STOMP 1.2 frames over TCP |

---

<a name="installation"></a>

## 💾 Installation

These commands use a Linux shell. On Windows, run them inside WSL. The repository also includes a [VS Code Dev Container](.devcontainer/devcontainer.json).

You'll need a JDK with Java 8 support, Maven, Python 3, Make, `g++` with C++17 support, and the Boost.Asio headers and Boost.System library. The [JSON header](client/include/json.hpp) is included.

```bash
git clone https://github.com/shorChen5/stomp-sports-updates.git
cd stomp-sports-updates
mvn -f server/pom.xml compile
mkdir -p client/bin
make -C client -B StompWCIClient
```

The repository includes compiled client files. The `-B` flag rebuilds them for your machine.

---

<a name="how-to-run"></a>

## 🚀 How to Run

Start each terminal in the repository root. Keep both services running while you use the clients.

### Terminal 1 – Database service

```bash
cd data
python3 sql_server.py
```

The service listens on `127.0.0.1:7778` and creates `data/stomp_server.db` on the first run. The Java server expects this port.

### Terminal 2 – STOMP server

```bash
java -cp server/target/classes bgu.spl.net.impl.stomp.StompServer 7777 reactor
```

Wait for `Server started`. To try Thread Per Client instead, replace `reactor` with `tpc`.

### Terminals 3 and 4 – Clients

Run the following in **both** terminals to start two independent clients.

```bash
cd client
./bin/StompWCIClient
```

> Use throwaway passwords for local testing. The server logs incoming frames and the database stores passwords in plain text.

---

<a name="example-match"></a>

## 🏟 Example Match

In the [Germany vs Japan sample](client/data/events1.json), Germany appears to score a second goal. A minute of match time later, VAR rules it out. Here's how to follow both updates from another client.

### 1. Subscribe as Idan in Terminal 3

```text
login 127.0.0.1:7777 idan demo123
join Germany_Japan
```

Wait for `Login successful` before joining, then wait for the subscription receipt. The server forwards new events to current subscribers, so **join before the report is sent**.

### 2. Report the match as Chen in Terminal 4

```text
login 127.0.0.1:7777 chen demo123
join Germany_Japan
report data/events1.json
```

Wait for the login confirmation and the subscription receipt before running `report`. The client reads the team names from the JSON file and sends all eight events to `/Germany_Japan`.

### 3. Export Chen's updates in Terminal 3

After Terminal 4 prints `Report finished.`, enter the following in Idan's client.

```text
summary Germany_Japan chen match.txt
```

The client stores incoming events without printing them. Open `client/match.txt` to read the summary. Look for these two entries, with times in seconds.

```text
2940 - Another goal!!!!:
3000 - No goal:
```

The username in `summary` is the **reporter**. Using `idan` here would look for events published by Idan.

For a shorter demo, use [events1_partial.json](client/data/events1_partial.json) in place of the full file. It contains the kickoff and the first goal.

---

<a name="client-commands"></a>

## ⌨ Client Commands

| Command | Action |
|---|---|
| `login <ip>:<port> <username> <password>` | Connect to the server. A new username is registered on first login. |
| `join <teamA_teamB>` | Subscribe to a match. Use the exact team names and order from the JSON file. |
| `report <file.json>` | Publish the events in a local file. |
| `summary <game> <reporter> <output.txt>` | Write the selected reporter's received events to a local file. |
| `exit <game>` | Unsubscribe from one match and stay connected. |
| `logout` | Disconnect from the server. The client stays open for another login. |

Use a numeric IP address such as `127.0.0.1`. Relative paths start in the directory where you launched the client. Use filenames without spaces.

---

<a name="server-architecture"></a>

## 🏗 Server Architecture

Both modes use the same [STOMP protocol implementation](server/src/main/java/bgu/spl/net/impl/stomp/StompMessagingProtocolImpl.java) and [subscription manager](server/src/main/java/bgu/spl/net/srv/ConnectionsImpl.java).

| Mode | How it handles clients |
|---|---|
| [Thread Per Client](server/src/main/java/bgu/spl/net/srv/Server.java) (`tpc`) | Each connection gets a dedicated thread that waits for data on a blocking socket. |
| [Reactor](server/src/main/java/bgu/spl/net/srv/Reactor.java) (`reactor`) | A Java NIO selector watches multiple sockets. A worker pool processes messages in order for each connection. |

The client turns each event into a `SEND` frame. The server delivers a `MESSAGE` frame to each subscriber using that client's subscription ID. The receiving client keeps the event in memory, indexed by match and reporter.

Type `report` in the **Java server terminal** to inspect the records in SQLite. The database tracks users, sessions and file submissions. Match summaries come from events held by the running client.

---

<a name="contributors"></a>

## 👥 Contributors

- [Chen Shor](https://github.com/shorChen5)
- [Idan Yacoby](https://github.com/Idan211)
