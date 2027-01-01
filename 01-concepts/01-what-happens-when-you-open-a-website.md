# Session 1: What happens when you open a website

Every system design is built on this flow. It is also a common interview question: **"What happens when you type a URL and press Enter?"**

**Example:** you open `https://youtube.com/videos/42` (a simplified URL).

## The full picture

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (client)
    participant D as DNS
    participant S as App server
    participant DB as Database

    B->>D: What is the IP of youtube.com?
    D-->>B: 142.250.x.x
    B->>S: TCP handshake (connect)
    B->>S: TLS handshake (make it secure)
    B->>S: GET /videos/42
    S->>S: Logged in? Allowed?
    S->>DB: Find video 42
    DB-->>S: Cat video
    S-->>B: 200 OK + data
    B->>B: Show the page
```

### The story, arrow by arrow

Solid arrows are questions or actions. Dotted arrows are replies. The numbers match the diagram.

1. You type `youtube.com/videos/42` and press Enter. The browser knows the name but not the address, so it asks **DNS**: "What is the IP of youtube.com?"
2. DNS replies with the IP, `142.250.x.x`. Its job is done. It never sees your video request.
3. The browser now knows where to go. It opens a **TCP** connection to the server, like dialling a number and waiting for "hello".
4. Before saying anything private, both sides set up **TLS**. The browser checks that this is really YouTube, and from here everything is encrypted.
5. Only now does the browser ask for what you wanted: `GET /videos/42`, meaning "give me video 42".
6. The server doesn't answer straight away. It first checks who you are and whether you may see this video. If not, it stops here and returns an error such as 401 or 403.
7. You're allowed, so the server asks the **database** for video 42. The server itself usually doesn't store this data.
8. The database finds it and returns "Cat video" to the server, not to you.
9. The server puts the data in an HTTP response and sends it back with `200 OK`, meaning "it worked".
10. The browser reads the response and shows the page.

**Notice:** the browser never talks to the database. Everything goes through the server.

A page then makes many more requests for images, scripts and so on.

| Word | Meaning |
|---|---|
| **Client** | Whoever asks, such as a browser or mobile app |
| **Server** | A program that waits for requests and answers them |
| **IP address** | A computer's address on the network |
| **Port** | Which program on that computer. HTTP uses 80 and HTTPS uses 443 by default |
| **Database** | Where data is stored permanently |
| **Cache** | A copy kept nearby, so the next time is faster |

---

## 1. DNS: find the address

Computers find each other by IP address, but people remember names. **DNS (Domain Name System)** converts a name to an IP.

No single computer stores every name, so the lookup goes step by step:

```mermaid
flowchart LR
    B[Browser and OS cache] -->|not found| R[Resolver]
    R -->|1. who handles .org?| Root[Root server]
    R -->|2. who handles wikipedia.org?| TLD[.org server]
    R -->|3. what is the IP?| Auth[Wikipedia's DNS server]
    Auth -->|103.102.166.224| R
    R -->|IP, saved in cache| B
```

**The story:** you want `www.wikipedia.org`.

1. The browser and OS check their own cache first. If the IP is there, the lookup ends here.
2. It's not there, so they ask the **resolver**. It also has a cache. If that's empty too, it starts asking around.
3. It asks a **root server**: "Who handles `.org`?" The root doesn't know Wikipedia's IP, but it knows where the `.org` servers are.
4. It asks the **.org server**: "Who handles `wikipedia.org`?" It gets the location of Wikipedia's own DNS server.
5. It asks **Wikipedia's DNS server**, which has the real answer: `103.102.166.224`.
6. The resolver gives you the IP, and everyone on the way back saves a copy until the TTL ends.

It's like finding a person in a big company: the main gate sends you to a building, the building sends you to a floor, and the floor tells you the desk.

- **Resolver:** does the searching for you. Usually run by your internet provider, or Google (`8.8.8.8`).
- **TTL (time to live):** how many seconds the answer can be cached.
- **Records:** `A` = name to IPv4, `AAAA` = name to IPv6, `CNAME` = name to another name.

A real lookup:

```
www.wikipedia.org.    7074  CNAME  dyna.wikimedia.org.
dyna.wikimedia.org.    102  A      103.102.166.224
                       ^ TTL: can be cached for 102 more seconds
```

**Trade-off:** a long TTL means fewer lookups. But if you move to a new server, some users keep going to the old IP until it expires.

---

## 2. TCP: connect

Data travels in small **packets**, which can get lost or arrive out of order. **TCP (Transmission Control Protocol)** numbers them, resends lost ones and puts them in order.

It starts with a **3-way handshake**:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (can we talk?)
    S->>C: SYN-ACK (yes, can you hear me?)
    C->>S: ACK (yes)
    Note over C,S: Connected. Cost: one round trip
```

**The story:** it works like the start of a phone call.

1. **SYN:** the client says "Can we talk?"
2. **SYN-ACK:** the server says "Yes, I hear you. Can you hear me?"
3. **ACK:** the client says "Yes, I hear you."

**Why three messages and not two?** After two, the server still doesn't know if its reply arrived. The third message confirms that both directions work.

A **round trip** is the time to go there and come back.

**UDP** skips the handshake, ordering and resending. It suits live calls, where a late packet is useless.

---

## 3. TLS: make it secure

Plain HTTP is like a postcard: anyone carrying it can read or change it. **TLS (Transport Layer Security)** is the sealed envelope.

**HTTPS = HTTP inside TLS**

| TLS gives | Meaning |
|---|---|
| **Encryption** | Others can't read it |
| **Integrity** | Changes get detected |
| **Authentication** | It really is youtube.com |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Hello + my half of the key
    S->>C: My half + certificate + signature
    C->>C: Check the certificate
    Note over C,S: Both work out the same secret key
    C->>S: Encrypted request
    S->>C: Encrypted response
```

**The story:**

1. The client says hello and sends its half of the key. This half is safe for anyone to see.
2. The server sends its own half, its **certificate** (ID card) and a **signature**. The signature proves it really owns that certificate and didn't just copy it.
3. The client checks the ID card: is it signed by a CA I trust, is it for youtube.com, and has it expired? If any check fails, you see the "Your connection is not private" warning.
4. Each side combines its own private part with the other's public half, and both get the **same secret key**. The secret itself is never sent, so someone listening can't get it.
5. From here, the request and the response are encrypted with that key.

- **Certificate:** the site's ID card, signed by a trusted **Certificate Authority (CA)**. Browsers and operating systems keep a list of CAs they trust.
- **Asymmetric keys** (a public and private pair) prove identity and help agree on a secret.
- **Symmetric key** (one shared key) encrypts the actual data, because it is much faster.

---

## 4. HTTP: talk

TCP only moves bytes. **HTTP (HyperText Transfer Protocol)** is the agreed format of the message.

```
REQUEST                             RESPONSE
GET /videos/42 HTTP/1.1             HTTP/1.1 200 OK
Host: youtube.com                   Content-Type: application/json
Authorization: Bearer <token>       Content-Length: 31
(empty line)                        (empty line)
(body, used in POST)                {"id":"42","title":"Cat video"}
```

- **First line:** what you want, or what happened
- **Headers:** extra information, such as who you are or the data type
- **Body:** the actual data

**HTTP is stateless:** each request stands alone, and the server doesn't automatically remember the last one. So the client sends a **cookie or token** every time to show who it is.

### API

An **API** is the list of requests a server accepts. You write one in every HLD interview.

| Request | Meaning | Success code |
|---|---|---|
| `GET /videos/42` | Read | 200 OK |
| `POST /videos` | Create | 201 Created |
| `PATCH /videos/42` | Change part of it | 200 OK |
| `DELETE /videos/42` | Remove | 204 No Content |

| Error | Meaning |
|---|---|
| **400** | Bad input |
| **401** | Not logged in |
| **403** | Logged in, but not allowed |
| **404** | Not found |
| **429** | Too many requests |
| **500** | Server error |

### HTTP versions

| Version | Main idea |
|---|---|
| **1.1** | In practice, one request at a time per connection |
| **2** | Many requests together on one connection |
| **3** | Runs over **QUIC**, built on UDP. One lost packet doesn't hold up the other requests |

---

## 5. Where does the time go?

One measured request from India to Wikipedia:

| Step | Time |
|---|---|
| DNS | 10 ms |
| TCP | 84 ms |
| TLS | 91 ms |
| Request to first byte | 123 ms |
| **Total to first byte** | **308 ms** |

About 60% was setup. That is why browsers **cache DNS** and keep connections open to reuse them (**keep-alive**).

---

## 6. What a server really does

A server is a loop: **wait, read, look up, reply.**

`server` is the reception desk, and `client` is the private phone line to one person.

```cpp
// A tiny HTTP server, to see what a server really does.
//
// Build:  g++ -std=c++17 tiny_server.cpp -o tiny_server
// Run:    ./tiny_server            one client at a time
//         ./tiny_server threads    one thread per client
// Try:    curl -i http://127.0.0.1:8080/videos/42

#include <algorithm>
#include <iostream>
#include <netinet/in.h>
#include <string>
#include <sys/socket.h>
#include <thread>
#include <unistd.h>
#include <unordered_map>
using namespace std;

using Database = unordered_map<string, string>;  // pretend database: id -> title

void handleClient(int client, const Database& db) {
    // buf (buffer) = empty memory where the OS puts the bytes we receive.
    char buf[4096];

    // Wait for data and copy it into buf.
    // n = number of bytes received. 0 = client closed, -1 = error.
    // Simplified: a real server keeps reading until it has the full request.
    int n = read(client, buf, sizeof(buf));
    if (n <= 0) { close(client); return; }

    // Use only the n bytes received. The rest of buf is garbage.
    string req(buf, n);  // "GET /videos/42 HTTP/1.1..."

    string prefix = "GET /videos/";
    string status = "404 Not Found";
    string body = "{\"error\":\"not found\"}";

    if (req.rfind(prefix, 0) == 0) {  // does the request start with the prefix?
        // The id is the text between the prefix and the next space.
        size_t end = req.find(' ', prefix.size());
        string id = req.substr(prefix.size(), end - prefix.size());

        auto it = db.find(id);  // ask the "database"
        if (it != db.end()) {
            status = "200 OK";
            body = "{\"id\":\"" + id + "\",\"title\":\"" + it->second + "\"}";
        }
    }

    // Status line, headers, an empty line, then the body.
    string res = "HTTP/1.1 " + status + "\r\n"
                 "Content-Type: application/json\r\n"
                 "Content-Length: " + to_string(body.size()) + "\r\n"
                 "Connection: close\r\n\r\n" + body;

    write(client, res.c_str(), res.size());  // send the reply
    close(client);  // hang up. Forget this and the server runs out of sockets
}

int main(int argc, char** argv) {
    bool useThreads = argc > 1 && string(argv[1]) == "threads";
    Database db = {{"42", "Cat video"}};

    // A socket is one end of a network connection. The OS gives us an int for it.
    // AF_INET = IPv4, SOCK_STREAM = TCP.
    int server = socket(AF_INET, SOCK_STREAM, 0);

    // Let us restart quickly on the same port.
    int yes = 1;
    setsockopt(server, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes));

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(8080);                    // port 8080
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);  // only this computer can connect

    // Attach the socket to the port. "::" avoids a clash with std::bind.
    if (::bind(server, (sockaddr*)&addr, sizeof(addr)) < 0) {
        cerr << "Port 8080 is busy\n";
        return 1;
    }
    listen(server, 10);  // about 10 connections may wait in line

    while (true) {
        // accept() sleeps until a client connects, then returns a NEW socket
        // for that client only. nullptr = we don't need the client's address.
        int client = accept(server, nullptr, nullptr);
        if (client < 0) continue;

        if (useThreads) {
            // A thread runs alongside the main program.
            // detach() lets it run alone, so the loop can accept the next client.
            thread(handleClient, client, cref(db)).detach();
        } else {
            handleClient(client, db);  // everyone else waits until this finishes
        }
    }
}
```

Output:

```
/videos/42  ->  200 OK         {"id":"42","title":"Cat video"}
/videos/99  ->  404 Not Found  {"error":"not found"}
```

---

## 7. What if 1,000 people come together?

The server above handles **one client at a time**. If each request takes 50 ms:

> 1,000 × 50 ms = **the last person waits 50 seconds**

Its waiting line is also only about 10 long, so many would time out or fail to connect.

**Tested:** one client connects and stays silent for 4 seconds while another sends a normal request.

| Server | The normal request took |
|---|---|
| One at a time | **3.48 seconds** |
| One thread per client | **0.0006 seconds** |

A **thread** is a worker running alongside the main program:

```cpp
// detach() lets the thread run alone, so the loop can accept the next client
thread(handleClient, client, cref(db)).detach();
```

How the fix grows:

```mermaid
flowchart LR
    A[One at a time] --> B[Thread per client]
    B --> C[Thread pool or event loop]
    C --> D[Many servers + load balancer]
```

**The story:** think of a small food shop.

1. **One at a time:** one worker serves one customer from start to finish. Everyone else waits.
2. **Thread per client:** you hire a new worker for every customer. It's fast, until 1,000 workers are crowding the kitchen.
3. **Thread pool or event loop:** you keep a fixed team that takes the next order when free (pool). Or one quick worker takes an order, moves on while it cooks, and comes back when it's ready (event loop).
4. **Many servers + load balancer:** one shop is not enough, so you open more, and someone at the entrance sends each customer to a free one.

| Option | Idea | Problem |
|---|---|---|
| **Thread per client** | A new worker for each client | Thousands of threads use a lot of memory and switching time |
| **Thread pool** | A fixed set, say 100, taking requests from a queue | If all are busy, requests wait |
| **Event loop** | A few threads watch thousands of connections and act only on ready ones (Nginx, Node.js) | One heavy calculation blocks the others on that thread |
| **More servers** | A **load balancer** shares requests between them | More to manage, and the database is often the next bottleneck |

---

## Interview answer

> "The browser first gets the IP through DNS, unless it's cached. It opens a TCP connection and does a TLS handshake, which checks the certificate and sets up encryption. Then it sends an HTTP request. The server checks who I am and what I'm allowed to do, reads from the database, and returns a response. The browser renders it and requests the remaining files. DNS results, connections and static files are reused or cached, so many of these steps are skipped next time."

## Cross-questions

**"HTTP vs HTTPS?"**
HTTPS is HTTP inside TLS. It adds encryption, integrity and proof of identity.

**"Can someone on the same Wi-Fi see what you do on HTTPS?"**
Not the page or your password. They can see the IP, and usually the site name.

**"DNS is down. What happens?"**
Users with a cached IP may still get in. New users can't find you, even though your servers are healthy.

**"Does DNS use TCP or UDP?"**
Mostly UDP, because it is one small question and answer. It uses TCP for large answers.

**"Why can't the browser talk to the database directly?"**
Database credentials would be exposed to every user, and anyone could read or change any data. The server checks who you are and what you're allowed to do.

**"Who stops a user from deleting someone else's video?"**
The server, with a 403. Hiding the button in the browser is not security, because anyone can send the request without the browser.

**"The page is slow. Where do you look?"**
Follow the flow: DNS, connection, server, database, response size. Measure each one before fixing anything.

## Remember
1. **DNS finds it, TCP connects it, TLS protects it, HTTP talks.**
2. Setup costs round trips, so **cache and reuse connections**.
3. One at a time → threads → pool or event loop → more servers.
