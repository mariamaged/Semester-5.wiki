
# Networks - Chapter 3
## 3.1
> A transport layer protocol provides for **logical communication** between application processes running on different hosts.

> By *logical communication*, we mean that from an application's perspective, it is as if the hosts running the processes were **directly connected**; in reality, the hosts may be on opposite sides of the planet, connected via numerous routers and a wide range of link types.

> Application processes use the logical communication provided by the transport layer to send messages to each other, `free from the worry of the details` of the `physical infrastructure used to carry these messages`.
 - Transport layer protocols are implemented in the `end systems` but `not in network routers`.
 - On the `sending side`, the transport layer converts the application layer `messages` it receives from an a `sending application process` into transport layer `segments`.
 - This is done by `breaking` the application messages into `smaller chunks` and adding a **transport layer header** to each chunk.\
 &nbsp;
 - The transport layer then passes the segment to the network layer at the sending end system, where the segment is encapsulated within a network-layer packet called a `datagram` and sent to the destination.
 - Network routers only act on the network layer fields of the datagram.
 - On the `receiving side`, the network layer extracts the transport-layer segment from the datagram and passes the segment up to the transport layer.
 - The transport layer then processes the received segment, making the data in the segment available to the receiving application.
### 3.1.1 Relationship Between Transport and Network Layers
![enter image description here](https://lh3.googleusercontent.com/K7GlY9GmchQBff2MfRLjD9W5vQ1R0GRMp7GzwO_RIQbQ1_P7u-WihqbA1V716oVD19DzuKt12ASI)
 - Whereas a transport-layer protocol provides **`logical communication`** between *processes* running on different hosts, a network-layer protocol provides **`logical communication`** between *hosts*.
### 3.1.2 Overview of the Transport Layer in The internet
 - The internet's network layer protocol name is **IP - Internet Protocol**.
 - The IP service model is **best-effort delivery service/ unreliable service**.
 - This mean that IP makes the best effort to deliver segments between communicating hosts, but it offers no *guarantees*.
1. It does not guarantee **segment delivery**.
2. It doesn't guarantee **orderly** delivery of segments.
3. It doesn't guarantee the **integrity** of the data in the segments.


#### Transport Layer Protocols Services
 - Extending host-to-host delivery to process-to-process delivery in what is called `multiplexing` and `demultiplexing`.
 - Intregity checks by including `error-detection fields` in their segment's headers.
 
### 3.1.3 Multiplexing and Demultiplexing
 - A process can have `one or more` **sockets**, doors through which data passes from the network to the process and through which data passes from the process to the network.
 - The transport layer in the receiving host does not actually deliver data to  a `process`, but instead to an `intermediary socket`. 
 - Because at any given time there can be more than one socket in the receiving host, each socket has a `unique identifier`.
 - The format of the identifier depends on whether the socket is UDP or a TCP socket.\
&nbsp;
 - **Demultiplexing:** the process of delivering the data in a transport layer segment to the correct socket.
 - **Multiplexing:** the process of gathering chunks at the source host from different sockets, encapsulating each data chunk with header information (that will be later used in demultiplexing) to create a segment and passing the segment to the network layer.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/GZ8vTABGp9-KwAARbp3DR8V3v55rJKfErNYM-HzI9INGXAqY8herMFOZHLJUirLYGLiHeFlol6MG)
 
 
 #### Segment Special Fields
 ![enter image description here](https://lh3.googleusercontent.com/ChFDE5_Tf9ADimocxzyqt68q9laUpjaPAq3sErbmezYwLUzU0hthj-7N0st97lzTR6WVlCWMVD3x)\
 &nbsp;
  - **Source Port Number Field/ Destination Port Number Field:**
      - Port numbers are used to identify processes.
      - Each port number has is a `16-bit number`, ranging from `0 to 65535`.
      - The port numbers ranging from `0 to 1023` are called **well-known port numbers** and are `restricted`, which means that they are reserved for use by well known application protocols such as `HTTP` (which uses port number `80`) and `FTP` (which uses port number `21`).
 - **Connectionless Multiplexing and Demultiplexing:**\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/hCJlL33LXQ9k1kdbMKhhzOy4u9Ey_yqWaKzo42f10KUGkdugHRZ0ChfuT24TthF_m_5Derg97RVG)\
&nbsp;
- When an UDP socket is created in this manner, the transport layer automatically assigns a port number to the socket.
- In particular, the transport layer assigns a port number in the range **`1024 to 65535 `** that is **currently not being used** by any other **UDP socket**.
- If the application developer writing the code were implementing the server side of the **"well-known protocol"**, then the developer would have to assign corresponding well-known port number.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/QRhaVT6YFr6D0F0MrhkKA1K2YSuE0LOpbcGtjTSpK1DKgINKfIlqFUQuIhiwN-ZDZg6kap4jWar6)\
&nbsp;
 - Typically, the client side of the application lets the transport layer automatically (and transparently) assign the port number.
 - It is important to note that a UDP socket is fully identified by a `two-tuple` consisting of a `destination IP address` and a `destination port number`.
 - As a consequence, if two UDP segments have different source IP addresses and/or source port numbers, but have the **same destination IP address and destination port number**, then the two segments will be directed to the same destination process via the same destination socket.
- The source port number serves as part of a **"return address"**- when B wants to send a segment back to A, the destination port in the B-to-A will take its value from the source port value of the A-to-B segment.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/sCEjD2lwsfZA5DryxMFgoJ2QAEdJy_DIN7k45tg4aEJp_y46AFdwR_Hdp9Aaq3UdQ6SQ27hS4mbo)
 - **Connection-oriented Multiplexing and Demultiplexing:**
- It is important to note that a TCP socket is fully identified by a `four-tuple` consisting of `IP destination address` , `destination port number`, `IP source address` and `source port number`.
 - Two arriving TCP segments with different source IP addresses or source port numbers will (with the exception of a TCP segment carrying the original connection-establishment request) be directed to two different sockets.\
 &nbsp;
  - The TCP server application has a **"welcoming socket"**, that waits for a connection establishment requests from TCP clients on **port number 12000**.
  - The TCP client creates a socket and sends a connection establishment request segment.
  - When the host operating system of the computer running the server process receives the incoming connection-request segment with destination port number 12000, it **locates the server process** that is waiting to accept a connection on port number 12000.
  - The server process then creates a new socket that note the four values previously mentioned.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/M3R70XXrII6sVVk8FN2jL52dUom-b6euD8X6BIaq90C36lJ3KhGCowuE8qebNaYlLe8B3W5ctQ9P)

## 3.5 Connection-Oriented Transport: TCP
> Defined in **RFC 793**, **RFC 1122**, **RFC 1323**, **RFC 2018**, **RFC 2581**.
### 3.5.1 The TCP Connection
 - TCP is said to be **connection-oriented** because before one application can begin to send data to another, they must send some `preliminary segments` to each other to establish the `parameters` of the `ensuing data transfer`.
 - As part of the TCP connection establishment, both sides of the connection will `initialize` many TCP `state variables`.\
 &nbsp;
 - The TCP "connection" is not an end to end **TDM or FDM** circuit as in  **circuit-switched networks**.
 - Nor is it a a **virtual circuit**, as the `connection state` resides *`entirely`* in the two `end systems`.
 - Because the TCP protocol `runs only in the end systems` and not in the intermediate network elements (routers and link layer switches), the intermediate network elements do not maintain TCP connection state.\
 &nbsp;
  - **Full-duplex service:** if there is a TCP connection between `process A` on `one host` and and `process B` on `another host`, the application-layer data can flow from process B to process A at the *same time* as application-layer data flows from process A to process B.
  - **Point-to-point service:** a TCP connection is between a single sender and a single receiver.
  - **Three-way handshake:** \
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/344e40tx7gL5-Mn1SLv7SVC4iE39f01u-_8GvgWVXPGBi61NfGYHysfrMKjkZuNd8w3mVWNNS7Ld)
     1. The client process first informs the client transport layer that it wants to   establish a connection to a process in the server by sending a segment to the server.
    2. The server responds with a second special TCP segment.
    3. The client responds again with a third special segment which may contain playload.
 - **Once a TCP connection is established and data is sent through a socket:** 
    - TCP directs this data to the connection's **send buffer** that is set aside during the initial three-way handshake.
    - From time to time, TCP will grab `chunks of data` from the send buffer and pass the data to the `network layer`.
    - The TCP specification [RFC 793] states that TCP should send that data in segments at its `own convenience`.\
 &nbsp;
    - The maximum amount of data that can be grabbed and placed in a segment is limited by **maximum segment size (MSS)**.
      - Typically set by first determining the length of the **`largest link-layer frame`** that can be sent by the `local sending host`: (**maximum transmission unit: MTU**).
      - Then setting the MSS to ensure that a TCP segment (when encapsulated in an IP datagram) plus the TCP/IP header length will fit into a single link layer frame. 
      - Both `Ethernet` and `PPP link-layer` protocols have an MSS of 1,500 bytes.\
&nbsp;
   - Each side of the connection has its own send and receive buffer.

![enter image description here](https://lh3.googleusercontent.com/3SLOvX1IqRtlzDev-9CBuUHGh8EX_J4GKdJdVgkRAKXYXq2uUtslQOQAXTtlPhIzBUU6_r88kEBv)
### 3.5.2 TCP segment structure
![enter image description here](https://lh3.googleusercontent.com/ScyhFp0HhTR0BHu2IvcYYZWCs7cgzhimz6Nb5wID9Hw-1wUdTULb-nVvq0WSYJ6rXn65WYWLEBho)\
&nbsp;
#### *Data field*
 - ***Large file***: such as an image as part of a Web page, is typically broken into chunks of  size MSS (except for the last chunk which will often be less than MSS).
 - ***Interactive applications /remote login applications like Telnet***: often transmit data chunks that are smaller than the MSS. With Telnet, that data field in the TCP segment is often only `1 byte`.
#### *Other fields*
 - **Source and Destination port numbers:** which are used for multiplexing/ de-multiplexing data from/to upper layer applications.
 - **Internet checksum field:** just like in a UDP segment.
 - The *32-bit* **sequence number** field and the *32-bit* **acknowledgement number** field are used by the TCP sender and receiver in implementing a `reliable data transfer service`.
 - The *16-bit* **receive window** field is used for `flow control`. It is used to indicate the `number of bytes a receiver is willing to accept`.
 - The *4-bit* **header length** field specifies the `length of the TCP header` in `32-bit words`. 
    - The TCP header can be of `variable length` due to the TCP options field. If it is empty, the TCP header length is `20 bytes`.
- The `optional` and `variable-length` **options** field is used when a sender and a receiver negotiate the maximum segment size or as a window scaling factor in for use in high-speed networks. 
- The **flag field** contains *6 bits*.
  1. ***ACK bit:*** is used to indicate that the value in the acknowledgement number is valid.
  2. ***RST bit, SYN bit and FIN bit:*** are used for connection setup and teardown.
  3. ***PSH bit:*** when set, this indicate that the receiver should pass the data to the upper layer immediately.
  4. ***URG bit*** indicates that there is data in the segment that the sending-side upper-layer entity has marked as "urgent".
     - The location of the last byte of this urgent data is indicated by the 16-bit **urgent data pointer field**.

### Sequence Numbers and Acknowledgement Numbers
- TCP views data as **`unstructured, but ordered stream of bytes`**.
- TCP's use of sequence numbers reflects this view in that sequence numbers are over the stream of **transmitted bytes** and *not* over the series of transmitted segments.
- **Sequence number:** the byte-stream number of the first byte in the segment.\
&nbsp;
> Scenario:
> 1. Suppose that process in Host A wants to send a stream of data to process in Host B over a TCP connection.
> 2. The TCP in Host A will implicitly number each byte in the data stream.
> 3. Suppose that the data stream consists of a file consisting of `500,00 ` bytes.
> 4. Suppose that the MSS is `1,000` bytes.
> 5. Suppose that the first byte of the data stream is `0`.
> 6. Suppose that TCP constructs `500` segments of the data stream.

> The first segment gets assigned sequence number 0.

> The second segment gets assigned sequence number 1000.

> The second segment gets assigned sequence number 2000.

![enter image description here](https://lh3.googleusercontent.com/fv83QNX5e8BvToBuZf9t7NKbIAp5mU6ugnNaWP530_2xthCdFsL5luAd01VXst3GEImWYJ2SS1p0)
 - Recall that TCP is full duplex, so that Host A may be receiving data from Host B while it sends data to Host B.
 - The acknowledgement number that Host A puts in its segment is the sequence number of the next byte Host A is expecting from Host B.

> Scenario 1:
> 1. Suppose that Host A has received all bytes number 0 through 535 from B and suppose that is about to send a segment to Host B.
> 2. Host A is waiting for Byte 536 and all subsequent bytes in Host B's data stream.
> 3. So Host A puts 536 in the acknowledgment number field of the segment to B.

> Scenario 2:
> 1. Suppose that Host A has received one segment from Host B containing bytes `0 through 535`.
> 2. Another segment containing bytes `900 through 1,000`.
> 3. For some reason, Host A has not yet received bytes `536 through 899`.
> 4. In this example, Host A is still waiting for the byte 536 (and beyond) in order to re-create B's data stream.
> 5. Thus, A's next segment to B will contain 536 in the acknowledgement number field.
> 6. Because TCP only acknowledges bytes up to the first missing byte in the stream, TCP is said to provide **cumulative acknowledgements**.

> What does a host do when it receives out-of-order segments in a TCP connection?

1. The receiver immediately discards out-of-order segments (which `can simplify receiver design`).
2. The receiver immediately keeps out-of-order bytes and waits for the missing bytes to fill in the gaps.
 - The second choice is more `efficient` in terms of `network bandwidth`, and is the approach `taken in practice`.\
&nbsp;
 - Both sides of the TCP connection **`randomly choose`** an initial sequence numbers.
 - This is done to minimize the possibility that a segment that is still present in the network from an earlier, already-terminated connection between these two hosts is mistaken for a valid segment in a later connection between these same two hosts (which also happen to be using the port numbers as the old connection).

#### Telnet: A Case Study for Sequence and Acknowledgment Numbers
- **Telnet:** 
  - Popular application-layer protocol used for remote login.
  - It runs over TCP and is designed to work between any pair of hosts.
  - An interactive application.
  - Many users now prefer to use the SSH protocol rather than Telnet, since data sent in a Telnet connection is **`not encrypted`**.\
 &nbsp;
 - Suppose Host A initiates a Telnet session with Host B.
 - Because Host A initiates the session, it is labelled the `client`, and Host B is labeled the `server`.
 - Each character typed by the client will be sent to the remote host .
 - The remote host will send back a copy of each character, which will be displayed on the Telnet user's screen.
 - This **"echo back"** is used to ensure that characters seen by the Telnet user have already been received and processed at the remote site.\
 &nbsp;
 - We suppose that the starting **`sequence number`** are 42 and 79 for the client and host respectively.
> 1. Three segments are sent.
> 2. The **first segment** is sent from the client to the server, containing the `1-byte ASCII representation` of the letter 'C' in its data field. This first segment also has `42` in its `sequence number field`. Also, because the client has not yet received any data from the server, the first segment will have `79` in acknowledgement number field.
> 3. The **second segment** has the `1-byte ASCII representation` of the letter 'C' in its data field. This second segment has the `sequence number` `79`, the initial sequence number of the server-to-data flow of this TCP connection, as this is the first byte of data that the server is sending. By putting `43` in the `acknowledgment field`, the server is telling the client that it has successfully received everything up through byte 42 and is now waiting for bytes 43 onwards.
> 4. The **third segment** has the sole purpose of acknowledging the data it has received from the server. This segment has an `empty data field`. The segment has `80` in the `acknowledgment number field` because the client has received the stream of bytes up through byte sequence number 79 and it is now waiting for byte 80 onwards. You might think it odd that this segment also has the `sequence number 43` since the segment contains no data. But **because TCP has a sequence number field**, the segment needs to have some sequence number.\
&nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/ytLwWzi2DkI6HSrv60WfQYFLBCKrm46IZ8CyQLfcCzYcJ-HI2SOukOpRDZwgVRqnMuwBwjd0BWPk)
 ### 3.5.4 Reliable Data Transfer
 - With IP service,
    - Datagrams can overflow router buffers and never reach their destination.
    - Datagram can arrive out of order.
    - Bits in the datagram can get corrupted (flipped from 0 to 1 and vice versa).
 - TCP's reliable data transfer ensures that:
    - The data stream that a process reads out of its receive buffer is **uncorrupted**, **without gaps**, **without duplication**, and **in sequence**.
    - That is, the byte stream is exactly the same byte stream that was sent by the end system on the other side of the connection.
  - It was conceptually easier to assume that an individual timer is associated with **each** transmitted but not yet acknowledged segment.
     - Timer management can require considerable overhead.
  - Thus, `the recommended TCP timer management procedures` use only a **single retransmission timer**, even if there are multiple transmitted but not yet acknowledged segments.

> Scenario: we suppose that data is being sent in only one direction, from Host A to Host B, and that Host A is sending a large file.

![enter image description here](https://lh3.googleusercontent.com/sEvBrvxmBj96dEhsbZWYNfoycnF8BrKnOpwfykl-wvsiLIfEDTWVp38TPQxN-alqBaBAKiXON5eP)
- **Event 1:** data received from application above.
   - Note that if the timer is already not running for some other segment, TCP starts the timer when the segment is passed to IP.
   - It is helpful to think of the timer as being associated with the oldest unacknowledged segment.
   - The expiration interval for this timer is the **TimeoutInterval**, which is calculated from **EstimatedRTT** and **DevRTT**.
 - **Event 2:** timeout.
    - TCP responds to the timeout event by re-transmitting the segment that caused the timeout.
    - TCP then restarts the timer.
 - **Event 3:** arrival of an acknowledgement segment (ACK) from the receiver (more specifically, a segment containing a valid ACK field value).
    - One the occurrence of this event, TCP compares the ACK value **y** with its variable **SendBase**.
    - The TCP state variable **SendBase** is the sequence number of the oldest unacknowledged byte.
    - TCP uses `cumulative acknowledgements`, so that **y** acknowledges the receipt of all bytes before byte number **y**.
    - If y>SendBase, then the ACK is acknowledging one or more previously unacknowledged segments.
    - Thus, the sender updates its SendBase variable.
    - It also restarts the timer if there currently are any not-yet-acknowledged segments.

#### A Few Interesting Scenarios
##### First
- Host A sends one segment to Host B.
- Suppose that this segment has sequence number `92` and contains `8 bytes`.
- After sending this segment, Host A waits for a segment from B with `acknowledgement number` `100`.
- Although the segment from A is received at B, the acknowledgement from B to A get lost.
- In this case, the timeout event occurs, and the Host A re-transmits the same segment.
- Of course, when Host B receives the re-transmission, it `observes from the sequence number that the segment contains data that has already been received`.
- Thus, TCP in Host B will discard the bytes in the re-transmitted segment.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/bL8xEnrBrnhFEoh51lJEeVJutWIxgVFMoJrV8BsdT-hermke4_PuAV1WaBg9EoVwlsBGgI4N-msw)

##### Second
- Host A sends **two segments** back to back.
- The first segment has sequence number `92` and `8 bytes` of data.
- The second segment has sequence number `100` and `20 bytes` of data.
- Suppose that both segments arrive intact at B, and B sends two separate acknowledgements for each of these segments.
- The first of these acknowledgements has acknowledgment number 100; the second has acknowledgement number 120.
- When the timeout event occurs, Host A re-sends the first segment with sequence number 92 and restarts the timer.
- As long as the ACK for the second segment arrives before the new timeout, the second segment will not be re-transmitted.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/skS4MEvj2w3odCKHVKxeK74ifPkMW9jNuqvG8Y5Bx-87XJGOk39qihckZXYLZ4qb27AF4mnSzapT)

##### Third
- Suppose that Host A sends the two segments, exactly as in the second example.
- The acknowledgement of the first segment is **lost** in the network.
- But just before the timeout event, Host A receives an acknowledgement with acknowledgment number 120.
- Host A therefore knows that Host B has received ***everything*** up through byte 119.
- So Host A does not resend either of the two segments.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/-PtmPHyZp2eh5FGKCNFK0HMKH6PHlcxHzBoY6PakNP7sJp0bwtyogD_ZbzYmMbgs5XyUK7CjtlL9)
#### Fast Retransmit
- One of the problems with timeout-triggered re-transmissions is that the timeout period can be **relatively long**.
- When a segment is lost, this long timeout period forces the sender to delay re-sending the lost packet, thereby **increasing the end-to-end delay**.
- Fortunately, the sender can often detect packet loss well before the timeout event occurs by noting so-called **duplicate ACKs**.\
&nbsp;
 - **A duplicate ACK:** is an ACK that re-acknowledges a segment for which the sender has `already received an earlier acknowledgement`.
 - Because a sender often sends a `large number of segments back to back`, if one segment is lost, there will likely be many back-to-back duplicate ACKs
 - If the TCP sender receives **three duplicate ACKs** for the same data, it takes this as an indication that the segment following the segment that has been ACKed three times has been lost.
 - In this case, the TCP sender performs a **fast retransmit**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/UprHVi7mFzbrDhPhMAMo4N4MlbZyrj3b2vbXpZmXJs1Dl8mP_NFnbtcZlttolvh_0X-tz8ixf_pm)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BFeflpPgyfY3Vt-CmZo32EYqeD5MZ3jCrttjfVa8Flx8jPdnvMsSCog2Kv0uBwknzXkcZoNeL-8Y) 
### 3.5.5 Flow Control
> When the TCP connection receives bytes that are `correct` and in `sequence`, it places the data in the receive buffer.

> The associated application process will read data from this buffer,  but not `necessarily` at the `instant` the data `arrives`.

> If the application is **relatively slow at reading the data**, the sender can easily **overflow** the connection's receive buffer by sending too much data too quickly.

> We suppose throughout this section that the TCP implementation is such that the TCP receiver discards out-of-order segments.
 - TCP provides flow control by having the `sender` maintain a `variable` called **receive window**.
- Because TCP is full-duplex, the sender at each side of the connection maintains a distinct receive window.
 - Informally, the receive window is used to give the sender an idea of how `much free buffer space` is available at the receiver.\
 &nbsp;
  - Suppose that Host A is sending data to Host B:
     - ***LastByteRead:*** the number of the last byte in the data stream read from the buffer by the application process in B.
     - ***LastByteRcvd:*** the number of the last byte in the data stream has arrived from the network and has been placed in the receiver buffer at B.
     - Because TCP is not allowed to overflow the allocated buffer, we must have 
![enter image description here](https://lh3.googleusercontent.com/kcRnrU6RBxvtR_t2rLY9C2votl1n3AihKWxsqFulRe5SE1uOfKIkZA_hRDcksGLrppK1fn8iUMMG)
 - The receive window, denoted by ***rwnd*** is set to be the amount of spare room in the buffer.
 - Because the spare room changes with time, rwnd is dynamic.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/xRfcs1UUGrCUvcYjSwcn0-C1B1RGy9tlhprxOhAZrD6vfgaoOnvepvj8qDVHB3et8XpJ-_4RBhNt)\
&nbsp;
#### How recieve window variable is used for flow control
 - Host B tells Host A how much spare room it has in the connection buffer by placing its current value of rwnd in the receive window field of every segment it sends to A.
 - Host A in turn keeps track of two variables, **LastByteSent** and **LastByteAcked**.
 - LastByteSent - LastByteAcked is the amount of unacknowledged data that is sent to the connection.
 - By keeping the amount of unacknowledged data less than the value of **rwnd**, Host A is assured that it is not overflowing the receive buffer at Host B.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/cF43w3y-Y0TUoerfEZXg9xL5mUBse7JjouvKYjtrz1K-Q73SaMpVvmdPQg9ytXmcKpfiDkUdd1Iu)
\
&nbsp;
  - Suppose that Host B's receive buffer becomes full so that rwnd = 0.
  - Host B advertises rwnd = 0 to host A.
  - As the application process at B empties the buffer, TCP doesn't send new segments with new rwnd values to Host A.
  - Indeed, TCP sends a segment to Host A only if it has data to send or if it has acknowledgement to send.
  - Host A is never informed that some space has opened up in Host B's receive buffer - Host A is blocked and can transmit no more data.
  - The TCP specification requires Host A to continue to send segments with one data byte when the rwnd is equal to 0.
  - These segments will be acknowledged by the receiver.
  - Eventually, the buffer will be begin to empty and the acknowledgements will contain a non-zero rwnd value.

## 3.7 TCP Congestion Control
> TCP must use `end-to-end` congestion control rather than `network-assisted` congestion control, since the IP layer provides no explicit feedback to the end systems regarding network congestion.
 - The TCP congestion-control mechanism keeps track of an additional variable called **congestion window**. 
 - The ***congestion window***, denoted by ***cwnd***, imposes a `constraint` on the `rate` at which a `TCP sender` can `send traffic` into the network.
 - Specifically, the amount of acknowledged data at a sender may not exceed the minimum of cwnd and rwnd:
![enter image description here](https://lh3.googleusercontent.com/JKohO9V1AaLaIMunT9wP3DwcoLrsAHUwYcdq4Bu-S-XIxjhZgA7G5onU7CcdY_vzlM0-NXKWbC5E)\
&nbsp;
  - In order to focus on congestion control, let us assume that the `TCP receive buffer` is so `large` that the receive window constraint can be ignored.
  - We will also assume that the sender always has data to send, i.e., that all segments in the congestion window are sent.
  - Consider a connection for which `loss` and `packet transmission delays` are negligible.\
 &nbsp;
  - At the beginning of every RTT, the constraint permits the sender to send ***cwnd*** bytes of data into the connection.
  - At the end of the RTT, the sender receives acknowledgments for the data.
  - Thus, the `sender's send rate` is roughly `cwnd/RTT bytes/sec`.

#### Perceiving congestion in the network
 - **Loss event:** at a TCP sender is the occurrence of either a `timeout` or the `receipt of four ACKs (one origin acknowledgement and three duplicate acknowledgements) triggered by the transmission of a lost segment`.
 - When there is `excessive congestion`, then `one or more router buffers` along the path `overflows`, causing a `datagram` (containing a TCP segment) to be `dropped`.\
 &nbsp;
 ##### Congestion-free
> When a loss event does not occur.
 - In this case, acknowledgements for previously unacknowledged segments will be received at the TCP sender.
 - TCP will take the arrival of these acknowledgements as an indication that `all is well`-the segments being transmitted into the network are being successfully delivered into the destination- and will use acknowledgements to **increase its congestion window**.\
 &nbsp;
 - If acknowledgements arrive at a `relatively slow rate `( if the end-to-end path has (1) *high delay* or contains a (2) *low-bandwidth link*), then the congestion window will be increased at a `relatively slow rate`.
 - If acknowledgements arrive at a `relatively high rate`, then the congestion window will be `increased more quickly`.
 - Because TCP uses `acknowledgments` to trigger (or clock) its increase in congestion window size, TCP is said to be ***self clocking***.\
&nbsp;
 - **TCP Congestion Control Algorithm**: was first described by **Jacobson 1988** and is first standardized in **RFC 5681**.
 - This algorithm has three main components:
    - Slow Start.
    - Congestion Avoidance.
    - Fast Recovery.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/Z9qOZ9LnHQWEpu-lEBX_m9t3MVXIPzTs355O7H9vs9hfzG9jQi4fHM7KMrX8o7bdIjy0DUYxk7YW)

### Slow Start
- When a TCP connection begins, the value of **cwnd** is typically `initialized` to a small value of **1 MSS**, resulting in an initial sending rate of roughly **MSS/RTT**.
  - For example, if **MSS = 500 bytes** and **RTT = 200 msec**, the resulting initial sending rate is only about **20 kbps**.
 - In the slow-start state, the value of **cwnd** begins at **1 MSS** and `increases` by `1 MSS` every time a transmitted segment is `first acknowledged`.\
&nbsp;
 - TCP sends the first segment into the network and waits for an acknowledgement.
 - When this acknowledgment arrives, the TCP sender increases the congestion window by 1 MSS and sends two maximum sized segments.
 - These segments are then acknowledged, with the sender increasing the congestion window by 1 MSS **for each of the acknowledged** segments, giving a congestion window of 4 MSS.
 - This process results in a **doubling** of the sending rate **every RTT**.
 - Thus, the TCP starts `slow` but `grows exponentially`.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/hfSbl62H96Abg9YdDSlTz12fu7xI7pNEDwus6rNHa8ijiQEhULX_BTB-zNuQbks006hHWSUQ6Fr_)
 - TCP's congestion-avoidance behaves the same when a timeout occurs. 
   - The value of **ssthresh** is updated to half the value of **cwnd**.
   - The value of **cwnd** is set to **1 MSS**.
   - TCP transitions into Slow Start State.\
  &nbsp;
  - Since **ssthresh** is half the value of **cwnd** when congestion was last detected, it might be reckless to keep doubling **cwnd** when it `reaches or surpasses` the value of **ssthresh**.
    - Thus when the value of **cwnd** equals **ssthresh**, slow start `ends` and TCP transitions into `congestion avoidance state`.\
  &nbsp;
 - In the case of **triple duplicate ACKs**, the network is still continuing to deliver segments from sender to receiver (as indicated by the receipt of duplicate ACKs).
   - So TCP's behavior to this type of event should be less drastic than with a timeout-indicated loss.
   - TCP `halves` the value of **cwnd** (adding in 3 MSS for good measure to account for the triple duplicate ACKs received).
   - Records the value of **ssthresh** to be `half` the value of **cwnd**.
   - TCP then transitions to Fast Recovery state.
### Congestion Avoidance
- On entry to the congestion-avoidance state, the value of **cwnd** is `approximately half its value` when congestion was last encountered.
- Thus, rather than doubling the value of **cwnd** every RTT, TCP adopts a more conservative approach and increases the value of **cwnd** by just a single MSS every RTT.
  - A common approach is for the TCP sender to increase cwnd by MSS bytes **(MSS/cwnd)** whenever a new acknowledgement arrives.
  - If **`MSS = 1460 bytes`**, **`cwnd = 14, 600 bytes`**.
  - Then **`10 segments are being sent within an RTT`**.
  - Each arriving ACK increases the congestion window by (1/10) MSS.
  - Thus, the value of the congestion window will have increased by one MSS when all 10 segments have been received.\
&nbsp;
 - TCP's congestion-avoidance behaves the same when a timeout occurs. 
   - The value of **ssthresh** is updated to half the value of **cwnd**.
   - The value of **cwnd** is set to **1 MSS**.
   - TCP transitions into Slow Start State.\
&nbsp;
 - In the case of a triple duplicate ACKs, the network is still continuing to deliver segments from sender to receiver (as indicated by the receipt of duplicate ACKs).
   - So TCP's behavior to this type of event should be less drastic than with a timeout-indicated loss.
   - TCP `halves` the value of **cwnd** (adding in 3 MSS for good measure to account for the triple duplicate ACKs received).
   - Records the value of **ssthresh** to be `half` the value of **cwnd**.
   - TCP then transitions to Fast Recovery state.

### Fast Recovery
- The value of **cwnd** is increased by 1 MSS for **every duplicate ACK** received for the missing segment that caused TCP to enter the fast recovery state.
- When an ACK arrives for the missing segment, TCP enters the congestion-avoidance state after **deflating (setting it to ssthresh)** the **wongestion window**.\
&nbsp;
> Fast recovery is a recommended, but not required, component of TCP.

|TCP version| Implements Fast Recovery? |
|--|--|
| TCP Tahoe | No |
| TCP Reno | Yes |
![enter image description here](https://lh3.googleusercontent.com/6zCqzQPHBsp8sGvEgMGXzpEYExlghTE1wMPZEWQ78YZEyCMU9Mu5qnxkI5NnHZsjigdRL7F4LjFh)