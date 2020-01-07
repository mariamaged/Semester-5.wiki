# Networks - Chapter 2
> At the core of network application development is writing programs that run on different end systems and communicate with each other over the network.

> In the Web application there are two distinct programs that communicate with each other: the `browser program` running in the `user’s host` (desktop, laptop, tablet, smartphone, and so on); and the `Web server program` running in the `Web server host`.

## 2.1.1 Network Application Architectures
 - The **application architecture** is designed by the `application developer` and dictates how the application is `structured over the various end systems`.

#### Client-server Architecture
![enter image description here](https://lh3.googleusercontent.com/C9V8LnFjOb-arLjrXwc18LjIsW-f2Js24V56UZ9kvblA8FWuA6_uYxKNh-blf1G-LbDjwsmySs5I)
1. There is an `always-on` `host`, called the `server`, which `services requests` from many `other hosts`, called `clients`.
2. The server has a fixed, well-known address, called an IP address.

#### P2P architecture

![enter image description here](https://lh3.googleusercontent.com/fs-JKqim7JRINZiLwlKr7bz1R8JwdviNP284O-gpf80EO1smUoaoYRTX1z61DUVjRsnbLxPMhxmk)\
&nbsp;
 - The application exploits direct communication between pairs of `intermittently connected hosts`, called `peers`.
 - These applications include:
     - `File sharing (e.g., BitTorrent)`.
     - `Peer-assisted download acceleration (e.g., Xunlei)`.
     - `Internet Telephony (e.g., Skype)`.
     - `IPTV (e.g., Kankan and PPstream)`.\
&nbsp;
 - *Compelling features of P2P architectures:*
1. **Self-scalability**
 - For example, in a P2P file-sharing application, although each peer `generates workload` by `requesting files`, each peer also `adds service capacity to the system` by `distributing files` to other peers.\
&nbsp;
2.  **Cost-efficiency** 
- Since they normally don’t require significant `server infrastructure` and `server bandwidth`.
\
&nbsp;
\
&nbsp;
 - *Major challenges:*
1. **ISP Friendly**
 - Most residential ISPs (including DSL and cable ISPs) have been dimensioned for “asymmetrical” bandwidth usage, that is, for much more downstream than upstream traffic.
 - But P2P video streaming and file distribution applications shift upstream traffic from servers to residential ISPs, thereby putting significant stress on the ISPs.

2. **Security**
 - Because of their highly distributed and open nature, P2P applications can be a challenge to secure.

3. **Incentives**
 - The success of future P2P applications also depends on convincing users to volunteer bandwidth, storage, and computation resources to the applications, which is the challenge of incentive design.

## 2.1.2 Processes Communicating
 - A process can be thought of as a program that is running within an end system.
 - When processes are running on the same end system, they can communicate with each other with `interprocess communication`, using `rules` that are governed by the `end system’s operating system`.
 - We are interested in how processes running on different hosts (with potentially different operating systems) communicate.
 - Processes on two different end systems communicate with each other by **exchanging messages** across the computer network.
 - We define the client and server processes as follows:
> In the context of a communication session between a pair of processes, the process that initiates the communication (that is, initially contacts the other process at the beginning of the session) is labeled as the client. The process that waits to be contacted to begin the session is the server.

### The Interface Between the Process and the Computer Network

![enter image description here](https://lh3.googleusercontent.com/oJZSQ6WE0fn0aAx1pV8ljrLREu2edmErbs6FEXdrWhsN0wkCAIVBdqk38oVjlUe4785wa0ypfpwJ)
 - A process sends messages into, and receives messages from, the network through a `software interface` called a **socket**.
 - A socket is the interface between the `application layer` and the `transport layer` within a host.
 - It is also referred to as the **Application Programming Interface (API)** between the application and the network.\
 &nbsp;
 - The application developer has control of `everything` on the `application-layer side` of the socket.
 - But has `little control` of the `transport-layer side` of the socket.
   1. The choice of transport protocol.
   2. The ability to fix a few transport-layer parameters such as maximum buffer and maximum segment sizes (to be covered in Chapter 3).

## 2.1.3 Transport Services Available to Applications

### Reliable Data Transfer
 - Packets can get lost within a computer network. For example, a packet can `overflow a buffer in a router`, or can be `discarded by a host or router after having some of its bits corrupted`.
 - One important service that a transport-layer protocol can potentially provide to an application is process-to-process reliable data transfer.
 - **Loss-tolerant applications**, most notably multimedia applications such as conversational audio/video that can tolerate some amount of data loss.

### Throughput
 - The rate at which the sending process can deliver bits to the receiving process.
 - These observations lead to another natural service that a transport-layer protocol could provide --> `guaranteed available throughput at some specified rate`. With such a service, the application could request a guaranteed throughput of r bits/sec, and the transport protocol would then ensure that the available throughput is always at least r bits/sec.
 - **Elastic applications** can make use of as much, or as little, throughput as happens to be available.

### Timing
- Timing guarantees can come in many shapes and forms.
- An example guarantee might be that every bit that the sender pumps into the socket arrives at the receiver’s socket `no more than 100 msec later`.
- Such a service would be appealing to `interactive real-time applications`, such as `Internet telephony`, `virtual environments`, `teleconferencing`, and `multiplayer games`, all of which require tight timing constraints on data delivery in order to be effective.

### Security
 - In the sending host, a transport protocol can `encrypt all data` transmitted by the sending process.
 - In the receiving host, the transport-layer protocol can `decrypt the data` before delivering the data to the receiving process.
 - Such a service would provide `confidentiality` between the two processes, even if the `data is somehow observed` between sending and receiving processes.
 - Additional security services include: `data integrity` and `end-point authentication`.

## 2.1.4 Transport Services Provided by the Internet
![enter image description here](https://lh3.googleusercontent.com/q83ikRjbuCEEu7rttzuhJTV5SpbTm9IxK5U_ZdoiRQX43nhgsVJ3DOx0-OF43_GzcjL4uPtx3_Ii)
\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/6rLEFfhzFgrokWKGdJxPcwGBYV6VgtnOJm3-IBYc7-eW3soI3rPbfTs-CEaDtL0T8iUCj_mUOhbl)
### TCP Services
 - ***Securing TCP*** -->
    - Neither TCP nor UDP provide any encryption.
    - Because privacy and other security issues have become critical for many applications, the Internet community has developed  **Secure Sockets Layer (SSL)**.
    - SSL is an enhancement of TCP, with the enhancements being implemented in the `application layer`.
    - SSL has its own socket API that is similar to the traditional TCP socket API.
    - If an application wants to use the services of SSL, it needs to include SSL code (existing, highly optimized libraries and classes) in both the client and server sides of the application.
    - When an application uses SSL, the sending process passes cleartext data to the SSL socket; SSL in the sending host then encrypts the data and passes the encrypted data to the TCP socket.    
 - ***Connection-oriented service*** --> 
    - TCP has the client and server exchange `transport-layer control information` with each other *before* the application-level messages begin to flow.
    - After the handshaking phase, a `TCP connection` is said to exist between the sockets of the two processes.
    - The connection is a `full-duplex connection` in that the two processes can send messages to each other over the connection `at the same time`.
    - When the application finishes sending messages, it must tear down the connection.
 - ***Reliable data transfer service***.
 - ***Congestion-control mechanism*** --> the TCP congestion-control mechanism throttles a sending process (client or server) when the network is congested between sender and receiver.

## 2.1.5 Application-Layer Protocols
 - In particular, an application-layer protocol defines:
   - The `types` of messages exchanged, for example, `request messages` and `response messages`.
   - The `syntax` of the `various message types`, such as the fields in the message and how the fields are delineated.
   - The `semantics` of the `fields`, that is, the meaning of the information in the fields.
   - `Rules` for determining `when` and `how` a process sends messages and responds to messages.
 - ***public domain*** --> application-layer protocols that are specified in RFCs; for example, the Web’s application-layer protocol, HTTP (the HyperText Transfer Protocol).
 - ***propriety*** --> For example, Skype uses proprietary application-layer protocols.

## 2.2 The Web and HTTP
### 2.2.1 Overview of HTTP
 - HTTP is implemented in two programs: a client program and a server program.
 - The client program and server program, executing on different end systems, talk to each other by exchanging HTTP messages.
 - **WEB TERMINOLOGY** -->
     - A *`Web page`* (also called a `document`) consists of `objects`.
     - An *`object`* is simply a `file`—such as an `HTML file`, a `JPEG image`, a `Java applet`, or a `video clip`—that is `addressable by a single URL`.
     - Most Web pages consist of a **base HTML file** and several referenced objects.
     - Each URL has two components: the `hostname` of the server that houses the object and the `object’s path name`.
5. **Web Browser program** such as `Internet Explorer` and `Mozilla Firefox` implement the client side of HTTP.
     6. **Web Server program** such as `Apache` and `Microsoft Internet Information Center` implement the server side of HTTP.
- HTTP uses TCP as its underlying transport layer protocol.
-  It is important to note that the server sends requested files to clients without storing any state information about the client.
- Because an HTTP server maintains no information about the clients, HTTP is said to be a **stateless protocol**.

### 2.2.2 Non-Persistent and Persistent Connections
#### HTTP with Non-Persistent Connections
 - Let’s suppose the page consists of a base HTML file and 10 JPEG images, and that all 11 of these objects reside on the same server.
   1. The HTTP client process `initiates a TCP connection` to the server www.someSchool.edu on `port number 80`, which is the `default port number for HTTP`.
   2. The HTTP client sends an `HTTP request message` to the server `via its socket`. The request message includes the `path name /someDepartment/home.index`. 
   3. The HTTP server process `receives the request message` `via its socket`, retrieves the object `/someDepartment/home.index` from its `storage (RAM or disk)`, encapsulates the object in an `HTTP response message`, and sends the response message to the client `via its socket`.
   4. The HTTP server process tells TCP to close the TCP connection. (But TCP doesn’t actually terminate the connection until it knows for sure that the client has received the response message intact.)
   5. The HTTP client `receives the response message`. The `TCP connection terminates`. The message indicates that the encapsulated object is an HTML file. The client extracts the file from the response message, examines the HTML file, and finds references to the 10 JPEG objects.
   6. The first four steps are then repeated for each of the referenced JPEG objects.
   7. Users can configure modern browsers to control the degree of parallelism. In their default modes, most browsers open 5 to 10 parallel TCP connections, and each of these connections handles one request-response transaction.

![enter image description here](https://lh3.googleusercontent.com/rj0rmOrxg024w33AfAiDqkysPTT6Qj229p5J58Lq8Piwd96WKQMPDKiGRzUUIAKtpH9hIaSSYhGK)\
&nbsp;
 - **Round-trip time (RTT)** --> the `time` it takes for a `small packet` to travel `from client to server` and then `back to the client`.
 - The RTT includes `packet-propagation delays`, `packet queuing delays` in intermediate routers and switches, and `packet-processing delays`.
 - The total response time is `two RTTs plus the transmission time` at the server of the HTML file.

### HTTP with Persistent Connections
 - Non-persistent connections have some shortcomings: 
     - A brand-new connection must be established and maintained for each requested object.
     - For each of these connections, `TCP buffers must be allocated` and `TCP variables` must be `kept in both the client and server`.
     - This can place a significant burden on the Web server, which may be serving requests from hundreds of different clients simultaneously.

## 2.2.3 HTTP Message Format
### HTTP Request Message
![enter image description here](https://lh3.googleusercontent.com/pBmH__FcExWidyjH3dtXgbTVd_B1HQFikvhE-AqLtf_4cAJXJ5T8M92sUTzlNfwwL7PJDykeGUCM)
![enter image description here](https://lh3.googleusercontent.com/zEN0tEZ-vFQX83WAWoOGIlw_6LZ5gZHTg-0fct7mz0-xFhNtGnU_F_dOT-i7gFkT9oMutysuenlB)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/V_vZMUjttwU994t1rCNFR5BIdN92zhm5tk6tDx_zCVz3kRG5-cCzRcT2Jylx7DxLppnBbPk4z8KJ)\
&nbsp;

 - The message is written in ordinary `ASCII text`.
 - The message consists of `five lines`, each followed by a `carriage return` and a `line feed`.
 - The last line is followed by an `additional` carriage return and line feed.
 - A request message can have many more lines or as few as one line.\
 &nbsp;
 - **First line** --> request line: has three fields: the `method field (GET, POST, HEAD, PUT, and DELETE)`, the `URL field`, and the `HTTP version field`.\
 &nbsp;
 - **Subsequent lines** --> header lines.
 - The header line `Host: www.someschool.edu` specifies the host on which the object resides.
   - This is required by Web proxy caches.
 - By including the `Connection: close` header line, the browser is telling the server that it `doesn’t want to bother with persistent connections`; it wants the server to close the connection after sending the requested object.
 - The `User-agent: header line` specifies the user agent, that is, the browser type that is making the request to the server.
     - The server can actually send different versions of the same object to different types of user agents.
- The `Accept-language: header` is just one of many content negotiation headers available in HTTP.\
&nbsp;
 - **POST** --> 
   - When the user fills out a form—for example, when a user provides search words to a search engine, it enters the entity body.
   - HTML forms often use the GET method and include the inputted data (in the form fields) in the requested URL (www.somesite.com/animalsearch?monkeys&bananas). 
 - **HEAD** -->
   - Server responds with an HTTP message but it leaves out the requested object.
   - Application developers often use the HEAD method for `debugging`.
 - **PUT** -->
    - Often used in conjunction with `Web publishing tools`.
    - It allows a user to `upload an object to a specific path` (directory) on a specific Web server.
 - **DELETE** -->
   - Allows a user, or an application, to delete an object on a Web server.


### HTTP Response Message
![enter image description here](https://lh3.googleusercontent.com/HLmkwvs31-aj7M7WJVT-8oiJhY4_GL6tez0FQ-txa2pRuu9d-TtPMumAKd-Jlf9hSR0vlsJYLO2M)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/e9iwshJYXi6IyEAzdCdcLvuDJau47sACO2rBiKJy9ACo_dCeIynyPWBldGGdkwvFzCQL3UTZ2t1q)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/jSu5be9A6f5oDTfydYh5HCqdOb0mcYYa3ozwzPgFasvKKDlu11hlGqWqKnYbg6yRPzkMyFVJMLI0)\
&nbsp;
 - **Status line** --> has three fields: the `protocol version field`, a `status code`, and a corresponding `status message`.
 - **Header lines** -->
    - The server uses the `Connection: close` header line to tell the client that it is going to close the TCP connection after sending the message.
    - The `Date: header line` indicates the time and date when the HTTP response was created and sent by the server.
    - The `Server: header` line indicates that the message was generated by an Apache Web server; it is analogous to the User-agent: header line in the HTTP request message.
    - The `Last-Modified: header line` indicates the time and date when the object was created or last modified.
    - The `Content-Length: header line` indicates the number of `bytes` in the object being sent.
    - The `Content-Type: header line` indicates that the object in the entity body is HTML text.
 - **Entity body** --> contains the object itself.

|HTTP status code| HTTP associated status message | Semantics |
|--|--|--|
| 200  |  OK| Request succeeded and the information is returned in the response. |
| 301 | Moved Permanently | 301 Moved Permanently: Requested object has been permanently moved; the new URL is specified in Location: header of the response message. The client software will automatically retrieve the new URL. |
| 400 |Bad Request  | This is a generic error code indicating that the request could not be understood by the server. |
| 404 | Not Found | The requested document does not exist on this server. |
| 505 | HTTP Version Not Supported | The requested HTTP protocol version is not supported by the server |

### 2.2.4 User-Server Interaction: Cookies
![enter image description here](https://lh3.googleusercontent.com/DQMqXE6N1pTeYiZfa9mSKTZQ_EWcxjS2hq2MOEDpUyn4OV4PmKRjHhQHqxxJgHFv-gDOLj3_wVr1)
 - Cookies, defined in  allow sites to keep track of users.
 - Cookie technology has four components:
    1. A cookie header line in the HTTP response message.
    2. A cookie header line in the HTTP request message.
    3. A cookie file kept on the user’s end system and managed by the user’s browser.
    4. A back-end database at the Web site.
 - The server creates a `unique identification number` and creates an `entry` in its back-end database that is `indexed by the identification number`.
 - In the HTTP response, a `Set-cookie: header`, which contains the `identification number`.
 - The browser then appends a line to the special cookie file that it manages.
    - This line includes the `hostname` of the server and the `identification number` in the Set-cookie: header.
 - Each time she requests a Web page, her `browser consults her cookie file`, extracts her `identification number for this site`, and puts a cookie header line that includes the identification number in the HTTP request.