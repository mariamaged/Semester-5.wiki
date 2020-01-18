# Networks - Application Layer
> At the core of network application development is writing programs that run on different end systems and communicate with each other over the network.

> In the Web application there are two distinct programs that communicate with each other: 
> 1. The `browser program` running in the `user’s host` (desktop, laptop, tablet, smartphone, and so on).
> 2. The `Web server program` running in the `Web server host`.

## Network Application Architectures
 - The **application architecture** is designed by the `application developer` and dictates how the application is `structured over the various end systems`.

#### Client-server Architecture
![enter image description here](https://lh3.googleusercontent.com/C9V8LnFjOb-arLjrXwc18LjIsW-f2Js24V56UZ9kvblA8FWuA6_uYxKNh-blf1G-LbDjwsmySs5I)
1. There is an `always-on` `host`, called the `server`, which `services requests` from many `other` `hosts`, called `clients`.
2. The server has a fixed, well-known address, called a static IP address.

#### P2P architecture

![enter image description here](https://lh3.googleusercontent.com/fs-JKqim7JRINZiLwlKr7bz1R8JwdviNP284O-gpf80EO1smUoaoYRTX1z61DUVjRsnbLxPMhxmk)\
&nbsp;
 - The application exploits `direct communication` between pairs of `intermittently connected hosts`, called `peers`.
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

## Processes Communicating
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

## Transport Services Available to Applications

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

## Transport Services Provided by the Internet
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

## Application-Layer Protocols
 - In particular, an application-layer protocol defines:
   - The `types` of messages exchanged, for example, `request messages` and `response messages`.
   - The `syntax` of the `various message types`, such as the fields in the message and how the fields are delineated.
   - The `semantics` of the `fields`, that is, the meaning of the information in the fields.
   - `Rules` for determining `when` and `how` a process sends messages and responds to messages.
 - ***public domain*** --> application-layer protocols that are specified in RFCs; for example, the Web’s application-layer protocol, HTTP (the HyperText Transfer Protocol).
 - ***propriety*** --> For example, Skype uses proprietary application-layer protocols.

## The Web and HTTP (HyperText Transfer Protocol)
### 2.2.1 Overview of HTTP
 - Defined in RFC 2616.
 - HTTP is implemented in two programs: a client program and a server program.
 - The client program and server program, executing on two different end systems, talk to each other by `exchanging HTTP messages`.\
&nbsp;
- HTTP uses **`TCP`** as its underlying transport layer protocol.
-  It is important to note that the server sends requested files to clients `without storing any state information` about the `client`.
- Because a HTTP server maintains no information about the clients, HTTP is said to be a **stateless protocol**.\
&nbsp;
 - **WEB TERMINOLOGY** -->
     - A *`Web page`* (also called a `document`) consists of `objects`.
     - An *object* is simply a `file`—such as an `HTML file`, a `JPEG image`, a `Java applet`, or a `video clip`—that is `addressable by a single URL`.
     - Most Web pages consist of a **base HTML file** and several referenced objects.
     - Each URL has two components: the `hostname` of the server that houses the object and the `object’s path name`.
   1. **Web Browser program** such as `Internet Explorer` and `Mozilla Firefox` implement the client side of HTTP.
   2. **Web Server program** such as `Apache` and `Microsoft Internet Information Center` implement the server side of HTTP.\
&nbsp;
>  - HTTP is becoming more like a transport protocol that provides a way for processes to communicate content across the boundaries of different networks.
>  - These processes do not have to be a Web browser and Web server.
1. **A media player program** could use HTTP to talk to a server and request album information.
2. **An Antivirus Software** could use HTTP to download the latest updates.
3. Developers could use HTTP to fetch project files.
4. `Consumer electronics products` like **digital photo frames** often use an **embedded HTTP server** as an interface to the outside world.
5. Machine-to-machine communication increasingly runs over HTTP.


### 2.2.2 Connections
> The usual way for a browser to contact a server is to establish a `TCP connection` to `port 80` on the `server's machine`.
 - The value of using TCP is neither `borrowers nor servers` have to worry about how to handle `long messages`, `reliability`, or `congestion control`. All of these are handled by the `TCP implementation`.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/eQpo9CR4Nhap5RiXnqXioetQtCTCgDBPAy-Z2dNnQry8g7JQP6L5dkKUOlSlms_A_I9PO46vMcW-)
#### HTTP with Non-Persistent/Sequential Connections
> Early in the web, with **HTTP 1.0**.
- After the connection was established a single request was sent over and a single response was sent back. Then the TCP connection was released.
 - Let’s suppose the page consists of a base HTML file and 10 JPEG images, and that all 11 of these objects reside on the same server.
   1. The HTTP client process `initiates a TCP connection` to the server www.someSchool.edu on `port number 80`, which is the `default port number for HTTP`.
   2. The HTTP client sends an `HTTP request message` to the server `via its socket`. The request message includes the `path name /someDepartment/home.index`. 
   3. The HTTP server process `receives the request message` `via its socket`, retrieves the object `/someDepartment/home.index` from its `storage (RAM or disk)`, encapsulates the object in an `HTTP response message`, and sends the response message to the client `via its socket`.
   4. The HTTP server process tells TCP to close the TCP connection. (But TCP doesn’t actually terminate the connection until it knows for sure that the client has received the response message intact.)
   5. The HTTP client `receives the response message`. The `TCP connection terminates`. The message indicates that the encapsulated object is an HTML file. The client extracts the file from the response message, examines the HTML file, and finds references to the 10 JPEG objects.
   6. The first four steps are then repeated for each of the referenced JPEG objects.

![enter image description here](https://lh3.googleusercontent.com/rj0rmOrxg024w33AfAiDqkysPTT6Qj229p5J58Lq8Piwd96WKQMPDKiGRzUUIAKtpH9hIaSSYhGK)\
&nbsp;
 - **Round-trip time (RTT)** --> the `time` it takes for a `small packet` to travel `from client to server` and then `back to the client`.
 - The RTT includes `packet-propagation delays`, `packet queuing delays` in intermediate routers and switches, and `packet-processing delays`.
 - The total response time is `two RTTs plus the transmission time` at the server of the HTML file.
#### HTTP with Non-Persistenet/ Parallel Connections
- The parallel connection was widely used by browsers before persistent connections.
- It has the disadvantage of sequential connections-extra overhead-but **`much better performance`**.
- This is because setting up and ramping up the connections in parallel hides some of the latency.
- However, running many TCP connections in parallel to the same sever is discouraged, because TCP performs congestion control for each connection **independently**.
   - As a consequence, the connections compete against each other, causing added packet loss, and in aggregate are more aggressive users of the network than a single connection.
#### HTTP with Persistent/Non-Pipelined Connections
> In HTTP 1.1.
 - Non-persistent connections have some shortcomings: 
     - A brand-new TCP connection must be established and maintained for each requested object.
     - For each of these connections, `TCP buffers must be allocated` and `TCP variables` must be `kept in both the client and server`.
     - This can place a significant burden on the Web server, which may be serving requests from hundreds of different clients simultaneously.
 - With persistent connections, it is possible to establish a TCP connection, send a request and get a response, and then send additional requests and get additional responses.
   - The relative overhead due to TCP is reduced by request.
 - This strategy is also called **connection reuse**.
 - The transfer of the same object proceeds more quickly.
    - It is because of the TCP congestion control.
    - At the start of the connection, TCP uses the `slow-start procedure` to `increase the throughput` until it learns the `behaviour of the network path`.\
 &nbsp;
> A new issue that persistent connections raise is **when to close the connection**.
  - There is no guarantee that the client will make another request of the server any time soon.
    - In practice, clients and servers usually keep persistent connections open until they have been idle for a short time (60 seconds). 
    - Or they have a large number of open connections and need to close some.
#### HTTP with Persistent/Pipelined Connections
 - It is also possible to pipeline requests, that is, send request 2 before the response to request 1 has arrived.
 - Specifically, the second and third requests are sent in rapid succession as soon as **`enough of the main page has ben retrieved`** to identify the images that must be fetched.
 - This method cuts down the time that the sever is idle, so it **further improves performance**.

## HTTP Message Format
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

## User-Server Interaction: Cookies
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

## Web Caching 
![enter image description here](https://lh3.googleusercontent.com/WiNFwx-Qg7K1GpLV3q3QgD783dbquX28WeBP1DPcde8IlcJ1rq0xHr5gbxMglkhqi1U7ddjjQPBV)
> - People often return to Web pages that they have viewed before, and related Web pages often have the same embedded resources.
> - Some examples are the images that are used for navigation across the site, as well as common style sheets and scripts.
> -  It would be wasteful to fetch all of these resources for these pages each time they are displayed because the browser already has a copy.
 - **Web cache/proxy server:** is a network entity that satisfies HTTP requests on behalf of the original Web server.
 - The web cache has its own **`disk storage`** and keeps **`copies of recently requested objected in its storage`**.
 - A web browser can be configured so that all of the user's HTTP requests are first directed to the Web cache.

1. The browser establishes a TCP connection to the Web cache and sends an HTTP request for the object to the Web cache.
2. The Web cache checks to see if it has a copy of the object stored locally. If it does, the Web cache returns the object within a HTTP response message to the client browser.
3. If the Web cache does not have the object, the Web cache opens a TCP connection to the original server. The Web cache then sends an HTTP request message for the object into the cache-to-server TCP connection. After receiving this request, the original server then sends the object within an HTTP response to the Web cache.
4. When the Web cache receives the object, it stores a copy in its local storage and sends a copy, within an HTTP response message, to the client browser (over the existing TCP connection between the client browser and the Web cache).

 - Typically a Web cache is purchased and installed by an ISP.
   - For example, a university may might install cache on its campus network and configure all of the campus browsers to point to the cache.
   - A major residential ISP might install one one or more caches in its network and preconfigure its shipped browsers to point to the installed caches.
#### Advantages
- Web caching has seen deployment in the internet for two reasons.
   1. A Web cache can **`substantially reduce the response time`** for a client request, particularly if the bottleneck bandwidth between the client and the original server is much less than the bottleneck bandwidth between the client and the cache.
   2. Web caches can **`substantially reduce traffic on an institution's access link to the internet`**. By reducing traffic, the institution does not have to upgrade bandwidth as quickly, thereby reducing costs.
#### Examples
![enter image description here](https://lh3.googleusercontent.com/cc_DID7EXD_VaxO6y9x0ghaN23GYPdCzT5_JrM_DxNMBv37JsRgXGz1Ib0cUFCCKM4cRu6YBkm5o)
1. The figure shows two networks- the `institutional network` and the rest of the `public network`.
2. The institutional network is a high speed `LAN`.
3. A router in the institutional network and a router in the internet are connected by a `15 Mbps link`.
4. The original servers are connected to the internet but are located all over the globe.
5. Suppose that the average `object size` is `1 Mbits` and that the average `request rate` is `15 requests per second`.
6. Suppose that the HTTP request messages are `negligibly small` and thus create no traffic in the networks or in the access link.
7. Suppose that the amount of time its takes from when the router on the Internet side of the access link forwards an HTTP request message (tyoically within a datagram) until it receives the response (typically within many datagrams) is two seconds on average. Informally, we refer to this last delay as the **"Internet delay"**.
8. The **total response time**- this, the time from the browser's request of an object until its receipt of the object-is the sum of the **LAN delay**, the **access delay**, and the **Internet's delay**.
9. **`The traffic intensity on the LAN`**: (15 requests/sec) . (1 Mbits/request)/ 100 Mbps = 0.15
10. **`The traffic intensity on the access link`**: (15 requests/sec) . (1 Mbits/request)/ 15 Mbps = 1. 
11. A traffic intensity of 0.15 on the LAN typically results in, at most, `tens of milliseconds of delay`.
12. A traffic intensity of 1 on the access link results in a delay that is very large and grows without bound.
13. Thus, the average response time to satisfy requests is going to be on the `order of minutes`, if not more, which is unacceptable for the institution's users.

#### First Solution
- lncrease the access rate from 15 Mbps to, say, 100 Mbps.
- This will lower the traffic intensity on the access link to 0.15, which translates to negligible delays between the two routers.
- In this case, the total response time will be roughly two seconds, that is, the internet delay. 
- But this solution also means that the institution must upgrade its access link to 100 Mbps, a **`costly proposition`**.

#### Second Solution
![enter image description here](https://lh3.googleusercontent.com/L0R7ghD6kOW-60SdRDod35iqGi_8WxujokiEuqEOQuz_OCtyxkB5U0zSiP780w5ZRC4p64cl0pE3)
- Now consider the alternative solution of not upgrading the access link but instead installing a Web cache in the institutional network.
- **Hit rates**-the fraction of requests that are satisfied by cache-typically range from `0.2` to `0.7` in practice. 
- Let's suppose that the cache provides a hit rate of `0.4` for this institution.
- Because the clients and the cache are connected by the same high-speed LAN, 40 percent of the requests will be satisfied **almost immediately**, say within, 10 milliseconds.
- Nevertheless, the remaining 60 percent of the requests still need to be satisfied by the origin severs.
- But with only 60 percent of the requested objects passing the access link, the traffic intensity on the access link is reduced from 1.0 to 0.6.
- Typically, a traffic intensity less than 0.8 corresponds to small delay, say, tens of milliseconds, on a 15 Mbps.
- Given these considerations, average delay therefore is\
0.4 . (0.01 seconds) + 0.6 (2.01 seconds) = (approximately) 1.2 seconds.
Thus, this second solution provides an even lower response time than the first solution, and its doesn't require the institution to upgrade its link to the internet.
## The Domain Name System
> Although `programs` theoretically could refer to `Web pages`, `mailboxes`, and `other resources` by using the network (e.g., IP address) of the computers on which they are stored, these addresses are `hard for people to people`.

> Also, browsing a company's Web pages from *128.111.24.41* means that if the company moves the Web server to a different machine with a different IP address, everyone needs to be told the new IP address.

  - The essence of DNS is the invention of `hierarchical`, `domain-based` **naming scheme** and a **`distributed database system for implementing this naming scheme`**.
  - It is primarily used for `mapping host names to IP addresses` but can also be used for other purposes.
  - DNS is defined in **RFC 1034**, **RFC 1035**, **RFC 2181**.
  - An application program calls a `library procedure` called the **resolver**, passing it the name as a parameter.
    - The resolver sends a `query` containing the name to a `local DNS sever`, which looks up the name and returns a `response` containing the IP address to the resolver, which then returns it to the caller.
    - The query and response messages are sent as **UDP packets**. 

### 7.1.1 The DNS Name Space
![enter image description here](https://lh3.googleusercontent.com/JD9uBM2g7c_0porz4wgHtxOoueyHgo_ypTMfG6gUYiPc1J2p_qluSliJ4RDIZN_tjAeKJ3CCC14f)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/eiOtFzFeerb66Jdgn4sG6eWF_F8csjs1lrPP0FPqVUB1K8cO8JI7yo25G2nteuB-oohyNi5dpjP-)
 - The top of the naming hierarchy is managed by an organization called **ICANN (Internet Corporation for Assigned Names and Numbers)**.
   - Conceptually, the internet is divided into over 250 **top-level domains**.
   - The top-level domains come in two flavors: **Generic** and **Countires**.
   - **Generic:** include original domains from 1980s and domains introduced via applications to ICANN. Other generic top-levels domains will be added in the future.
   - **Countries:** internationalized country domain names that use non-Latin alphabets were introduced in 2010.
   - The top-level domains are run by **registrars** appointed by ICANN.
- Each domain is partitioned into sub-domains, and these are further partitioned, and so on.
- A leaf domain may contain a `single host`, or it may represent a company and contain `thousands of hosts`.
- Domain names are **case-insensitive**.
- Component names can be up to **63 characters long**, and full path names must not exceed **255 characters**.
- There is no rule against registering under multiple top-level domains.

### 7.1.2 Domain Resource Records
 - Every domain, whether it is a single host or top-level domain, can have a `set` of **resource records** associated with it.
 - For a single host, the most common resource records is just its **IP address**, but many other kinds of resource records also exist.
 - A resource record is a `five tuple`. Although they are encoded in `binary` for `efficiency`, in most expositions resource records are presented in `ASCII text`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/bZgImaGqWDAGJpChG6zdF8wuVcqHIJp8pLICACZjfDYE_sy2BeH2DovR5RLQRZmt9lG2JcNxKzJ6)\
&nbsp;
1. **Domain_name:** tells the domain to which this record applies.
2. **Time_to_live:** gives an indication of how stable the record is.
   - Information that is highly **`stable`** is assigned a large number 86400 (the number of seconds in a day) .
   - Information that is highly **`volatile`** is assigned a small value, such as 60 (one minute).
 3. **Class:** for internet information, it is always ***IN***.
    - For non internet information, other codes can be used, but in practice these are rarely used.
3. **Type:** tells what kind of record this is.
   - An **`SOA`** record provides the name of the primary source of information about the `name server's zone`, the `email address of its administrator`, a `unique serial number`, and various `flags and timeouts`.\
   &nbsp;
   - The most important record type is the **`A`** (Address record). It hold a `32-bit IPv4` address of an interface for some host.
   - The corresponding **`AAAA`**(quad-A record) holds a `128-bit IPv6 address`.
   - Every Internet host must have at least one IP address so that other machines can communicate with it.
   - Some hosts have two or more network interfaces, in which case they will have two or more type *A* or *AAAA* resource records.
   - Consequently, DNS can return multiple addresses for a single name.\
   &nbsp;
   - A common record type is the **`MX`** record. 
   - It specifies the name of the host prepared to accept email for the specified domain.
   - It is used because not every machine is prepared to accept mail.
   - If someone wants to send mail to, for example, *bill@microsoft.com*, the sending host needs to find some mail server located at *microsoft.com* that is willing to except mail.\
  &nbsp;
   - Another important record is the **`NS`** record. 
   - It specifies a **name server** for the domain or sub-domain.
   - This is a host that has a copy of the database for a domain.\
  &nbsp;
   - **`CNAME`** records allow **aliases** to be created.
   - For example, a person familiar with Internet naming in general and wanting to send a message to user *paul* in the computer science at M.I.T might guess that paul@cs.mit.edu will work.
   - Actually, this address will not work, because the domain for M.I.T's computer science's department is csail.mit.edu.
   - However, as a service for people who do not know this, M.I.T could create a *CNAME* entry to point people and programs in the right direction.\
   &nbsp;
    ![enter image description here](https://lh3.googleusercontent.com/U4RCvgOwMeopmOFt5-KUronL_c3dO1IQxCN_pyb0F6RZMsbjKsvLvs91ruD4aDxdKCihesxlsjoD)\
 &nbsp;
4. **VALUE:** this field can be a number, a domain name, or an ASCII string.
    - The semantics depend on the record type.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/feApW2e6B5S0OPwnU_xQJxfI6OvUsbX3tibNJUwGIupxrIPbtPGPcaDV9Kac-qjtGGOupe9_S8it)

### 7.1.3 Name Servers
- In theory at least, a single name server could contain the entire DNS database and respond to all queries about it.
   - In practice, this server would be so **overloaded** as to be useless.
   - Furthermore, if it ever went down, the entire Internet would be **crippled**.\
  &nbsp;
   - To avoid the problems associated with having only a single source of information, the **`DNS name space`** is divided into **`nonoverlapping zones`**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/zbzLCc-2muox-rOfqQUvdxeQJx-lmz9N4T7-8zLkSqigBThTRXxOHxKuIy7rHLjptUV5msh6KcM1)
- Each zone is also associated with **`one or more name servers`**.
- These are hosts that hold the database for the zone.
- Normally, a zone will have **one primary name server**, which gets its information from a `file on its disk`.
- And **one or more secondary name servers**, which get their information from the primary name server.
- If the primary server is slow to respond, or is unavailable, the device is referred to one or more secondary name servers.
- To improve `reliability`, some of the name servers can be located outside the zone.
 - Each ISP- such as `university`, an `academic apartment`, an `employee's company`, or a `residential ISP`- has a local DNS name server.
 - When a host connects to an ISP, the ISP provides the host with the IP address of one or more of its local DNS name servers.\
&nbsp;
-  **Name resolution:** the process of `looking up a name` and `finding an address`.
- When a resolver has a query about a domain name, it passes the query to a `local DNS name server`.\
&nbsp;
 - If the domain being sought after falls under the jurisdiction of the local DNS name server, such as *top.cs.vu.nl* falling under *cs.vu.nl*, it returns the **authoritative resource records**.
 - Authoritative records are in contrast to **cached resource records**, which **may be out of date**.\
&nbsp;
> What happens when the domain is remote, such as when flits.cs.vu.nl wants to find the IP address of robot.cs.washington.edu at UW (University of Washington)?
 -  In this case, and if there is `no cached information` about the domain `available locally`, the name server begins a `remote query`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/s4-tOrTYMl61I4Z7hXEwppRMZLb7d8zYNWuaTq9Ry9RPfmDKUlPQLGk5OAFdmkPX-b_5mIEv6rVC)

1. The next step is to start at the top of the name hierarchy by asking one of the **root DNS name servers**.
   - To contact the root DNS name server, each name server must have information about one or more root name servers.
   - This information is normally present in a `system configuration` that is loaded into the `DNS cache` when the `DNS server` is started.
   - There are 13 root DNS servers, unimaginatively called *a.root-servers.net* through *m.root-servers.net*.
   - Each root server could logically be a single computer. However, since the entire Internet depends on the root servers, they are powerful and heavily replicated computers.
2. The root DNS name server must know the name server for the *edu* domain, in which cs.washington.edu is located. It returns it to the local DNS name server.
3. The local DNS name server sends the entire query to the edu name server (a.edu-servers.net). That server returns the name server for UW.
4. The local DNS name server then sends the query to the UW name server. If the domain name being sought was in the English department, the answer would be found, as the UW zone includes the English department.
5. But the computer science department has chosen to run its own name server. The query returns the name address of the UW Computer science name server.

##### Recursive Query
 - When the host flits.cs.vu.nl sends its query to the local name server, that name server handles the resolution on behalf of flits until its has the desired answer to return. 
 - It **does not return partial answers**.
 - They might be helpful but they are not what the query was seeking.

##### Iterative Query 
 - On the other hands, the root name server (and each subsequent name address) does not recursively continue the query for the local name address.
 - It just returns a partial answer and moves on to the next query.
 - The local name server is responsible for continuing the resolution by issuing further queries.

##### DNS Caching
 - DNS extensively exploits DNS caching in order to:
    - Improve the delay performance.
    - Reduce the number of DNS messages ricocheting around the Internet.
 - In a query chain, when a DNS server receives a DNS reply (containing, for example, a mapping from a host name to an IP address), it can **cache the mapping in its local memory**.
 - If a hostname/ IP address pair is cached in a DNS server and another query arrives to the DNS server for the `same hostname`, the DNS sever can provide the desired IP address, even if it is not authoritative for the hostname. 
 - Because mappings between hostnames and IP addresses are **by no permanent**, DNS servers discard cached information after a `period of time`.