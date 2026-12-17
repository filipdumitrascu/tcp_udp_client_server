# tcp_udp_client_server

A publish-subscribe message broker in C++: **UDP clients** publish values on topics, and
**TCP clients** subscribe to topics, wildcards included, and receive every matching message.
One server handles all of them at once with **epoll**.

> The UDP publisher (`udp_client/`, Python) and its sample payloads were provided; the server, the
> TCP client and the protocol between them are my implementation.

```
UDP publishers ──(topic, type, value)──▶ server ──(framed messages over TCP)──▶ TCP subscribers
                                          │
                                  epoll over stdin, the UDP socket,
                                  the listening socket and every client
```

## Features

- **One event loop:** the server multiplexes stdin, the UDP socket, the listening TCP socket and
  every connected client with `epoll`, so any number of clients is served by a single thread.
- **Topics with wildcards:** topics have levels (`city/sensors/100/temperature`); `+` matches exactly
  one level and `*` matches any number of levels, e.g. `city/+/100/*`.
- **Typed payloads:** UDP messages carry an `INT`, `SHORT_REAL`, `FLOAT` or `STRING`, decoded by
  the server from their binary layout before being forwarded.
- **Message framing over TCP:** TCP is a byte stream, so messages are sent and received whole
  with `send_all` / `recv_all`, and Nagle's algorithm is disabled (`TCP_NODELAY`) for low latency.
- **Client identity:** every TCP client connects with an ID; a second client with an ID already in
  use is refused.
- **Commands:** clients type `subscribe <topic>`, `unsubscribe <topic>` and `exit`; `exit` on the
  server's stdin closes every client and the server.

## Build and run

```bash
make
./server <port>
./subscriber <id> <server_ip> <port>
python3 udp_client/udp_client.py <server_ip> <port>
```
