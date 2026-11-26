# golang-chat

## Overview

This project is a peer-to-peer chat application built with Go. There is no central server: every peer runs its own WebSocket server (on `/ws`) and connects directly to the other peers. Messages are multicast straight to each member of a group, and each group delivers messages according to its chosen consistency model (FIFO, causal or global ordering).

## Project Structure

- `main.go`: Entry point. Parses the log level flag, initializes the shared `Model`, the `Notifier` and the `Controller`, starts the message retry loop and hands control to the view.
- `pkg/controller/`: Peer, group and message logic.
  - `controller.go`: Connecting to peers, reconnecting after failures, handling disconnections, retrying buffered messages, and creating groups.
  - `handler.go`: One handler per incoming message type (connection init/restore, peer sync, group creation, text messages, acks, disconnections).
  - `consistency.go`: Delivery rules for the FIFO, causal and global consistency models.
  - `network.go`: Sending a message to a single peer or to every member of a group.
  - `webserver.go`: The WebSocket server on `/ws`, outgoing connections, the receive loop that dispatches messages to handlers, and keep-alive pings.
  - `utils.go`: Helpers for building connection messages and generating a unique peer ID.
- `pkg/model/structs.go`: All shared types: the `Model` holding the application state, peers (`Client`), groups, vector clocks, every message type, the consistency model and message type enums, and the default port and connection.
- `pkg/maps/`: Generic helpers (`Store`, `Load`, `Keys`, `Clone`, …) for working with the model's maps.
- `pkg/notify/`: The `Notifier`, which the controller uses to tell the view that a group changed or that a status message should be shown.
- `pkg/utils/`: Logger setup, reading a connections file, and string hashing.
- `pkg/view/`: The interactive terminal UI.
  - `view.go`: Startup prompts, the main menu, and adding connections.
  - `group.go`: Creating, opening and displaying groups, and the chat input loop.
  - `utils.go`: Menu rendering, input reading and terminal helpers.

## Application Flow

1. The server starts and waits for clients to connect.
1. When a client connects, it sends a `ConnectionInitMessage` to a peer.
1. The peer responds with a `ConnectionInitResponseMessage` containing the client's ID.

## How to Run

Requires Go 1.22 or later.

Each peer is a separate instance of the app. Start one with:

```sh
go run . -vvvv
```

The `-v` flag is optional and sets the log level (see [Logs](#logs)). It must be the first argument.

On startup the app asks for:

1. **Port**: the port this peer's WebSocket server listens on. Default `8080`.
2. **External address**: the address other peers use to reach this one. Default `ws://localhost:<port>/ws`. Set it when peers run on different machines.
3. **Username**: a suffix derived from the machine ID is added to it. Every peer on the same machine gets the same suffix, so give local peers different usernames.

The main menu then lets you:

- **Add new connections**: connect to another peer by its address, for example `ws://localhost:8081/ws`. Connect to each peer you want in a group.
- **Create new Group**: choose a name and a consistency model (FIFO, causal or global), then pick the members from the connected peers.
- **Open Group**: open a group's chat. Type a message and press Enter to send it, `/list` to show the members, and `/exit` to go back to the menu.

### Running several peers locally

Open one terminal per peer and give each a different port:

```sh
# terminal 1: enter port 8080
go run .

# terminal 2: enter port 8081, then add the connection ws://localhost:8080/ws
go run .
```

### Environment variables

| Variable | Effect |
| --- | --- |
| `GOLANGCHAT_DEFAULT_EXTERNALIP` | Default value for the external address prompt. |
| `GOLANGCHAT_DEFAULT_INITIALCONNECTION` | Default value for the "Add Connection Manually" prompt (otherwise `ws://localhost:8080/ws`). |

## Logs

You can customize the log level at startup using the `-v` flag. The number of `v` characters indicates the log level, as follows:

- `No flag`: PanicLevel
- `-v`: FatalLevel
- `-vv`: ErrorLevel
- `-vvv`: WarnLevel
- `-vvvv`: InfoLevel
- `-vvvvv`: DebugLevel
- `-vvvvvv`: TraceLevel

![connection protocol](https://www.plantuml.com/plantuml/dpng/ZP8nJyCm48Lt_mgpqI7v0GXG0J6m8Jfag2hasa-9rUHSsPV-Ve8ZYpfr9BhTzRvtvvUt3QmyZqClxhZ30AazLwq7IBpqLaDMp_BL7HzaWsDm-WIMbYmBfTbU5EFtpxyY8c9goSTg0cDvZNQAJEZK2KBCyjDScle46KljMsz17FQJIBs3ly2_apaxItoGJvBz21b_zOt0J3PhQBFx3h6P-7XdUjvYUvIiv-fcVmQchIKaxTMnEMFxpXe3EYHtX47cfLZuhXqHfW577sHP3WX1jOXKPdecidvWCcRrm8GPz63S_yUNJGai-r96ClLaSvg8pQKFNmXdHm4bFmg9pACYowyh1cTJIbkKk8AMoLpzqFbLMv0PX_u7)


## Reconnection

### After crash

```text
A -> B
A -> C
gruppo A,C,B = Ciao
A crasha
B -> A ConnectionInitMessage Reconnect = true
A -> B ConnectionInitResponseMessage Refused = true
A -> B ConnectionInitMessage Reconnect = false
B -> A ConnectionInitResponseMessage
A: B=true
B -> A ConnectionRestoreMessage (gruppo Ciao, clients: A,B,C)
A: Gestisco ConnectionRestoreMessage da B, A -> C {ConnectionInitMessage Reconnect = false}
A -> C ConnectionInitMessage
// =>
  C -> A ConnectionInitResponseMessage
  C -> A ConnectionRestoreMessage (gruppo Ciao, clients: A,B,C)
-----
A: Gestisco ConnectionRestoreMessage da C ad A
// <=
A: Gestisco ConnectionRestoreMessage da C
```

### After partition

```text
A -> B
A -> C
gruppo A,C,B = Ciao
A partitioned

A controller.StartRetryConnections => 
  A -> B ConnectionInitMessage Reconnect = true
  B -> A ConnectionInitResponseMessage
----
A,B StartRetryMessages => 
  A, B: Stale messages found - retry send MessageExitBuffer

A,B MessageExitBuffer cleared - resync completed
```

### Test cases

Legend:

- Connection: `<=>`
- Message: `->`

Initial topology: `{A <=> B} <=> {C <=> D}`. Partition: `{A, B} =/= {C, D}`.

**After partition**

```text
A <=> B
  A -> B
  A -> C: Not received
  A -> D: Not received
  B -> A
  B -> C: Not received
  B -> D: Not received

C <=> D
  C -> D
  C -> A: Not received
  C -> B: Not received
  D -> C
  D -> A: Not received
  D -> B: Not received
```

**Partition restored**

```text
A -> C
A -> D
B -> C
B -> D
C -> A
C -> B
D -> A
D -> B
A -> B
A -> C
A -> D
```
