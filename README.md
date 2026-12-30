# TCPMultiHandler

A C++ command-line listener that manages multiple client connections over TCP,
using ZeroMQ for transport and libsodium for message encryption. Each client
prints the messages it receives and echoes them back.

> **Learning project:** the key exchange is not secure. Don't use it to protect
> real data. See [Security](#security).

## Features

- Open connections on different ports and switch between them
- Diffie-Hellman-style key exchange for each connection
- Messages encrypted with XChaCha20-Poly1305

## Requirements

- A C++17 compiler
- [ZeroMQ](https://zeromq.org/) and [cppzmq](https://github.com/zeromq/cppzmq)
- [libsodium](https://libsodium.org/)

On Debian or Ubuntu:

```bash
sudo apt install g++ libzmq3-dev cppzmq-dev libsodium-dev
```

## Build

```bash
g++ -std=c++17 Listener.cpp -lzmq -lsodium -o listener
g++ -std=c++17 Client.cpp -lzmq -lsodium -o client
```

## Usage

1. Run `./listener`, then bind to the client's default port:

   ```text
   $ bind 5555
   ```

   The listener waits here until a client connects.

2. In another terminal, run `./client`.

3. Type messages in the listener. Enter `leave` to return to the `$` prompt
   without closing the connection.

### Commands

Commands are case-sensitive. Connection IDs start at 1.

| Command | Action |
| --- | --- |
| `bind <port>` | Wait for a client on a port, then open a session |
| `list` | List connections |
| `interact <id>` | Return to a connection |
| `terminate <id>` | Tell the client to stop, and close the connection |
| `clear` | Clear the screen |
| `help` | List the commands |
| `exit` | Quit the listener |

### Multiple clients

Each connection needs its own port, but the client always uses `5555`. For each
extra client, change the port in `Client.cpp`, rebuild it, and `bind` that port:

```cpp
socket.connect("tcp://127.0.0.1:5555");
```

## How it works

1. The client connects and sends the handshake string `zerodium`.
2. The listener sends the public values `G+P`, and the two sides swap public keys.
3. Both sides derive the same secret and use it to fill the key and nonce.
4. The listener sends encrypted messages, and the client echoes each one back.

Connections use ZeroMQ `PAIR` sockets, so both ends must speak ZeroMQ. A plain
TCP tool such as `netcat` won't work.

## Security

- Key exchange values are only 0-100, so the secret is easy to brute-force.
- The key and nonce are one repeated byte, and the nonce is reused for every message.
- Neither side verifies the other's identity.

## Known limitations

- Both programs only use `127.0.0.1`.
- `bind` and message replies block the listener.
- `list` can show empty entries, such as ID 0. Interacting with one crashes the listener.
- Missing or invalid command arguments can crash the listener.
- Sending `terminate` as a chat message hangs the listener. Use `leave`, then
  `terminate <id>`.
- `exit` does not notify connected clients.
- After a failed handshake, restart the listener before binding again.
