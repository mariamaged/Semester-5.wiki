# Chapter 1
## 1.1.1 What is the Internet?
![enter image description here](https://lh3.googleusercontent.com/R6VHPYPSRNwoJYH7oue_zFV5gKAW0RWQpvLw_tF_FUlEaTebW5bRFN94YOHErBaasZq53Ve2qtdF)\
&nbsp;
  - A `computer network` that `interconnects` hundreds of millions of `computing devices` around the world.
      - **1. Traditional desktop PCs.**
      - **2. Linux workstations.**
      - **3. Servers that store and transmit information such as `web pages`, `e-mail messages`.**
      - **4. Laptops.**
      - **5. Smartphones.**
      - **6. Tablets.**
      - **7. TVs.**
      - **8. Gaming consoles.**
      - **9. Web cams.**
      - **10. Automobiles.**
      - **11. Environmental sensing devices.**
      - **12. Picture frames.**
      - **13. Home electrical and security systems.**
&nbsp;
 - In internet jargon, these computing devices are called `hosts` or `end systems`.
 - `End systems` are connected together by a `network` of (1)`communication links` and (2)`packet switches`.

### Communication links:
 - Are made up of different types of physical media:
     - **Coaxial cable.** 
     - **Copper wire.**
     - **Optical fibre.**
     - **Radio spectrum.**
  - Different links can transmit data at different rates, with the `transmission rate` of a link measured in `bits/second`.
  - When one end system has data to send to another end system, the sending end system `segments the data` and `adds header bytes` to each segment.
  - The resulting `packages of information`, known as `packets` in the jargon of computer networks, are then sent to the destination end system, where they are reassembled into the original data. 

### Packet switches:
 - Takes a packet arriving on one of its `incoming` communication links and forwards that packet one one of its `outgoing` communication links.
 - The most prominent types are:
    - **Routers --> typically used in the network core.**
    - **Link-layer switches. --> typically used in access networks.**
***

> The `sequence` of `communication links` and `packet switches` `traversed` by a `packet` from the `sending end system` to the `destination end system` is known as a `route` or `path` through the network.
***

### ISPs
 - End systems access the Internet through `Internet Service Provider (ISP)`:
     - **1. Residential ISPs (local cable or telephone companies).**
     - **2. Corporate ISPs.**
     - **3. University ISPs.**
     - **4. ISPs that provide WiFi access in airports, hotels, coffee shops, and other public places.**
- Each ISP is in itself a `network of packet switches and communication links`.
- ISPs provide a variety of types of network access to the end system:
    - **1. Residential Broadband Access such as `cable modem` or `DSL`.**
    - **2. High Speed Local Area Network Access.**
    - **3. Wireless access.**
    - **4. 56 kbps Dial-up Modem Access.**\
 &nbsp;
- The internet is all about connecting end systems to each other, so the ISPs that provide access to end systems must also be interconnected.
- `Lower-tier` ISPs are interconnected through `national` and `international` `upper-tier` ISPs such as `Level 3 Communications`, `AT&T`,`Sprint`, and `NTT`.
-  An`upper-tier` ISP consists of high-speed routers interconnected with high-speed fibre-optic links.
- Each ISP network is `(1) managed independently`, `(2) runs the IP protocol`, and conforms to `(3) certain naming and address conventions`.

### Protocols
 - End systems, packet switches, and other pieces of the Internet run protocols that `control` the `sending` and `receiving` of `information` within the internet.
 - The **`Transmission Control Protocol (TCP)`** and the **`Internet Protocol (IP)`** are two of the most important protocols in the internet.
 - The IP protocol specifies the `format of the packets` that are sent and received among routers and end systems.
 - Different examples of protocols:
     - **1. Hardware-implemented protocols in two physically connected computers control the flow of bits on the `wire` between the two network interface cards.**
     - **2. Congestion-control protocol in end systems control the rate at which packets are transmitted between sender and receiver.**
     - **3. Protocols in routers determine a packet's path from source to destination.**
     - **4. When you type a URL of a Web Page into your Web Browser, (1) Your computer will send a connection request message to the Web server, (2) the Web Server will eventually receive your connection request message and return a connection reply message, (3) your computer then sends the name of the Web Page it wants to fetch from that Web Server in a **GET** message, (4) the Web Server returns the Web Page (file) to your computer.**

#### Human Protocal Analogy
 - *There are `specific messages we send`, and `specific actions we take` in response to the `received reply messages` or `other events`.*\
&nbsp;
 - *If people run different protocols (for example, if one person has manners but the other doesn't or if one understands the concept of time but the other doesn't), the protocols don't inter-operate and no useful work can be accomplished.*\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/zxlUul269-1KsGdX2lMV78ZClulcR7YOEtSAWhMvxKv7jicj6MhtYPeUBDmgrEXhy_gSWMUNGH0R)

***
## 1.1.2 A Services Description
 - **Internet**: is also described as --> *An infrastructure (analogues to a postal office) that provides services to applications*.
   - **1. Electronic mail.**
   - **2. Web Surfing.**
   - **3. Social Networks.**
   - **4. Instant Messaging.**
   - **5. Voice-over-IP (VoIP).**
   - **6. Video Streaming.**
   - **7. Distributed Games.**
   - **8. Peer-to-Peer (P2P) File Sharing.**
   - **9. Television Over The Internet.**
   - **10. Remote Login.**
 - The applications are said to be `distributed applications`, since they involve multiple end systems that exchange data with each other.
 - Internet applications `run` on `end systems`  - they `don't run` in the `packet switches` in the network core.\
&nbsp;
 - `End systems` attached to the `Internet` provide an **Application Programming Interface (API)** that specifies how a:\
 (1) program\
 (2) running on one end system\
 (3) asks the Internet infrastructure\
 (4) to deliver data\
 (5) to a specific destination program\
 (6) running on another end system.\ 
 (7) Thus, it is a set of rules that the program must follow in order to have the internet deliver the data to the program that will receive the data. 

***
## 1.2 Network Edge
### 1.2.0 End systems
 - End systems are also called `hosts` because they host application programs.
   - **Clients** --> host application programs like a `web browser program` and a `email client program`.
   - **Severs** --> host application programs like a `web server program` and a `email server program`.
   - **Data Centers** --> have more than `100,000` servers. Google uses around 30-50 data centers.

### 1.2.1 Access Networks
> The network that physically connects an end system to the first router (also known as the **"edge router"**) on a path from the end system to an other distant end system.

![enter image description here](https://lh3.googleusercontent.com/T1rhS7pHCnCAnvbklLcUUrUojjyyTGExhx5SDISHHS0rAD3o2tv-MIUuk8jLAMEWzzCpZYpqeRBe)\
&nbsp;
#### Home Access: DSL, Modem Cable, FTTH, Dial-up and Satellite
**1. Digital Subscriber Line (DSL) [Residential Broadband Access]:**

![enter image description here](https://lh3.googleusercontent.com/mkzfNAcNR1vFwHgf8YSDMs4_fKtRGjbFESv-tfnnmQv_q2NnNxsPQH2Zg17AKgku42VMuIVWnFHz)
> Obtained from the `same telephone company` that the user uses, which then becomes `his ISP` as well as his telephone company.
-  The user's `DSL modem` uses the user's `existing telephone line`(twisted copper wire) to exchange data with the `Digital Subscriber Line Access Multiplexer (DSLAM)` located in the `Local Central Office (CO)`.\
&nbsp;
- **DSL Modem** --> takes `digital data` and translates it to `high-frequency tones`.
- **DSLAM** --> takes `analog signals` and translates them back to the `digital format`.\
&nbsp;
 - The telephone line carries both data and traditional telephone signals `simultaneously`, which are encoded at different frequencies:
    - ***`High-speed downstream channel`*** --> 50 kHz to 1 MHz band.
    - ***`Medium-speed upstream channel`*** --> 4 kHz to 50 kHz band.
    - ***`Two-way telephone channel`*** --> 0 kHz to 4kHz band.
 - The customer's `splitter` splits the data and the telephone signals.
 - The `telephone company's local central office DSLAM` separates the data an phone signals and sends the data to the internet.
 - Hundreds or even thousands of households may connect to a single DSLAM.\
 &nbsp;
 - **Standard DSL downstream transmission rate** --> 12 Mbps (1999) or 24 Mbps (2003).
 - **Standard DSL upstream transmission rate** --> 1.8 Mbps (1999) and 2.5 Mbps (2003).
 - Standard rates may be different due to:
   - Tiered service (different rates for different prices).
   - The maximum rate can be limited by the distance between the home and the CO (distance should be between 5 to 10 miles).
   - The gauge of the twisted pair line, and the degree of electrical interference.


**2. Cable [Residential Broadband Access]:**

![enter image description here](https://lh3.googleusercontent.com/jXX4-o3a_aoRZcDEFV07YOiQ9JyWmFAvxR_di9__fcwB_8xyCYKUyPYdaTfWf_qXAqboJ56SfIuB)

> Obtained from the `television company` which the user uses, which then becomes his `ISP` as well as his television company.

 -  `Fibre optics` connect the `cable head end` to `neighborhood-level junctions`, from which traditional `coaxial cable` is then used to reach `individual homes`.
 - Each neighborhood junction typically supports 500 to 5,000 homes.
 - Because both fibre and coaxial cable are both employed in the system, it is often referred to as `fibre coax (HFC)`.\
 &nbsp;
  - **Cable Modem** --> An external device that connects to the Home PC through an Ethernet Port. It divides the HFC network into two channels, ` high-speed downstream channel` and `high-speed upstream channel` which are asymmetric when it comes to the transmission rates. 
  - **Cable Modem Termination System** --> takes `analog signals` and translates them back to the `digital format`.\
&nbsp;
 - **Standard Downstream Transmission Rate** --> 42.8 Mbps.
 - **Standard Upstream Transmission Rate** --> 30.7 Mbps.
 - Standards transmission rates may be different due to:
     -  Lower contracted data rates.
     - Medial Impairments.\
   &nbsp;
 - This cable acces is a `shared broadcast medium`.
 - A `distributed multiple access protocol` is needed to coordinate transmissions and avoid collisions.


**3. FTTH (Fiber to the Home) [Residential Broadband Access]:**
 - Provides an `optic fibre path` from the central office directly to the home.
 - Optical Distribution Networks: 
     -  Direct Fiber --> One fibre leaving the CO to the home.
     - Shared Fiber --> Each fibre leaving the CO is shared by multiple homes. It is not untill the fibre gets relatively close to the homes that it is split into individual customer-specific fibres.

***
## 1.3 The Network Core
### 1.3.1 Packet Switching
> If a `source end system` or a `packet switch` is `sending` a `packet` of `L bits` over a `link` with `transmission rate R bits/sec`, then the time it takes to transmit the packet is `L/R seconds`.

#### Store and Forward Transmission
![enter image description here](https://lh3.googleusercontent.com/Wty-25yH9wESUCW2C2CtaL9I2E6Qc73E2SjGW2CVmsig0xzy1_8_eN9jbg8tl_U51-hKG_kqVDYJ)
 - The packet switch must receive the `entire packet` before it can begin to transmit the `first bit` of the packet onto the `outbound link`.

#### Queuing Delays and Packet Loss
 - Each packet switch has multiple links attached to it.
 - For each attached link, the packet switch has an **output buffer/output queue** which **stores packets** that the router is about to send into that link.
 - Packets suffer **output buffer queuing delays** which are variable and depend on the **level of congestion** in the network.
 - Since the amount of `buffer space` is `finite`, **packet loss** will occur - either the `arriving packet` or one of the `already queued packets` will be dropped.

#### Forwarding Tables and Routing Protocols
1.  Every end system has an `IP address`.
2. When a source end system wants to send a packet to a destination end system, the source end system includes the destination's IP address in the packet's header.
3. The router examines a portion of the packet's destination address and forwards that packet to an adjacent router.
4. Each router has a `forwarding table` that maps destination addresses (or portions of it) to that router's outbound links.

### 1.3.2 Circuit Switching

![enter image description here](https://lh3.googleusercontent.com/BIt_7508xDLkR2_pdhuX-3OnZFD65W5M4iyOR2Ymw3j0MktUdwQjp8DoxeBoGLDAhHYi5gASpBYa)

> The resources needed along a path (buffers, link transmission rates) to provide for communication between the end systems are *reserved* for the duration of the communication session between the end systems.

 - **Traditional Telephone  Networks:** 
     - Before the sender can send the information, the `network` must `establish a connection` between the `sender` and the `receiver`.
     - The is a *bona fide/circuit* connection for which the `switches` on the `path` between the sender and receiver maintain `connection state` for that `connection`.
     - It reserves a `constant transmission rate` so that the sender can send data to the receiver at the `guaranteed constant rate`.

#### Multiplexing in Circuit Switching
>  A circuit in a link is implemented with either **frequency-division multiplexing (FDM)** or **time-division multiplexing (TDM)**.
 -   **Frequency-division multiplexing (FDM):**
     - The `frequency spectrum` of a link is divided up among the connections established across the link.
     - `Bandwidth/ width of the frequency band` is typically `4kHz`.
     - FM radio stations also use FDM to share the frequency spectrum between `88 MHz` and `108 MHz`. \
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/wRz7LAJt-JZ80zhDSCn2NFgKPQzM_qrTol6ngV-Cmq4sWWYg5fbmj9oLm1dLcg-H-S1o3q4DF2aH)\
 &nbsp;
 - **Time-division multiplexing (TDM):**
    - Time is divided into `frames` of `fixed duration`, and each frame is divided into a `fixed number` of `slots`.
    - When the network establishes a connection across the link, the network dictates one time slot in every frame to this connection.
    - The transmission rate of the connection is the frame rate multiplied by the number of bits in a slot.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/NHGPM1x9IZQjGXyNM_lkq99viPaLqxQLrc5hEdrhAOw243hxOoHjfNVgc0AZ-YbziAN2ro-lytrx)\
&nbsp;
#### Disadvantages of Circuit Switching
 - The dictated circuits are **idle** during **silent periods**.
 - Establishing end-to-end circuits and reserving end-to-end transmission capacity is complicated and requires complex signaling software.
 - **Comparison 1:**
    - If a link has a transmission rate of 1 Mbps.
    - If each user sends data at 100kbps when they are active which is 90% of the time.
    - Then we would need to use TDM with 10 slots.
    - This means that 10 users are only allowed to have simultaneous connections.
    - If the frame duration is 1 second, then each slot gets 100 ms each.
    - In packet switching, the probability that a user is active is 0.1.
    - If there are 35 users, the probability that 11 or more are active is 0.0004.
    - Thus, the probability that 10 or less are active is 0.9996.
    - If it does happen and there are 10 or less users active, then the aggregate arrival rate of data is less than or equal to 1 Mbps.
    - This means that there will be no delay and it will act just like circuit switching except while allowing for three times the number of users.
 - **Comparison 2:**
   - If the same link has a transmission rate of 1 Mbps.
   - And a user suddenly wants to send 10^6 bits over the link.
   - And the users are inactive, sending no data.
   - For packet switching, this will take only 1 second.
   - If we have the same TDM with 10 slots.
   - And the slots can hold 1,000 bits.
   - And the frame duration is 0.001 second.
   - And the slot duration is 0.0001s.
   - And frame rate is 100 frames per second.
   - It would take 10 total seconds to send the message.

### 1.3.3 Network of Networks
![enter image description here](https://lh3.googleusercontent.com/RuN7n47QoBeys-N_ZLygdSCKXNeOw8PUteXHrAUziA9MxnYMXtda2n80KNWzxotWJoWtcJvQs57v)\
&nbsp;
 - ***Network Structure 1:***
    - Interconnects all of the `access ISPs` with a `global transit ISP`.
    - The global transit ISP would  `charge` each of the access ISPs for `connectivity`, with the `pricing reflecting` (but not directly proportional to) the `amount of traffic` an access ISP exchanges with the global ISP.
    - The access ISP is said to be a **customer** and the global ISP is said to be a **provider**.

 - ***Network Structure 2:***
    - `Two-tier hierarchy` with global transit providers residing at the top tier and access ISPs at the bottom tier.
    - The global transit providers must themselves be interconnected.

 - ***Network Structure 3:***
    - In any given region, there may be a **regional ISP** to which the access ISPs in the region connect to.
    - The regional ISP connects to one of the global transit providers.

 - ***Points of Presence (PoP):***
    -  A group of `one or more routers` in the `provider network` where `customer ISPs` can connect to the `provider ISP`.
    - For a `customer network` to connect to a `provider's PoP`, it can lease a `high-speed link` from a `third-party telecommunications provider` to directly connect one of its routers to a router at the PoP.

 - ***Multihome:***
    - Any ISP may choose to multihome, that is, to connect to two or more provider ISPs.

 - ***Peer Networks:***
    - A pair of nearby ISPs at the `same level of hierarchy` can **peer**, that is, they can `directly connect` their networks together so that all the traffic between them passes over the direct connection rather than through `upstream intermediates`.
    - It is typically `settlement-free`, that is, neither ISP pays the other.

 - ***Internet Exchange Point (IXP):***
    - A `meeting point` where multiple ISPs can peer together, (typically in a `standalone building` with its own `switches`).

 - ***Content Provider Networks:***
    - The Google's data centers are interconnected via Google's `private TCP/IP network`, which `spans` the `entire globe`, but is nevertheless `separate` from the `public internet`.
    - It carries traffic to/from Google servers.
    - It tries to `bypass` the upper tiers by peering with lower-tier ISPs, either by directly connecting with them or by connecting with them at IXPs.
    - It connects to tier 1 ISPs and pays those ISPs for the traffic it exchanges with them.

***
## 1.4 Delay, Loss and Throughput in Packet-switched Networks
### 1.4.1 Overview of Delay in Packet-Switched Networks
![enter image description here](https://lh3.googleusercontent.com/71DSiekbJ5fBLx2cL0U_Az6ioTXWUsy6SB1ee1yeqvL_4_rcWnPFgSlWDDC0nA4mLOwZkt0JPpbp)\
 &nbsp;
> A packet can only be transmitted on a link only if there is `no other packet currently being transmitted` on the link and if there is no other `packets preceding it` in the queue.

#### Processing Delay
 - The time required to examine the packet's header and determine where to direct the packet.
 - The time needed to check for `bit-level errors` in the packet that occurred in transmitting the packet's bits from the upstream node to router A.
 - Typically `microseconds or less`.

#### Queuing Delay
 - The time the packet waits in the output queue/buffer.
 - Typically `microseconds or milliseconds`.

#### Transmission Delay
 - The time to push all the packet's bits into the connection link.
 - Typically `microseconds or milliseconds`.
 
 #### Propagation Delay
  - The time required for the bits to propagate from the beginning of the link to router B.
  - It depends on the` physical medium` of the link.
  -  The propagation rate is in the range of `2.10^8` and `3.10^8` meters per second.
  - This range is equal to or little less than the speed of light.
  - Typically `milliseconds`.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/ZtlcTrPUTUXJ1445010luT-SzjKhTg3oef_5FJOXvJGPdnOpy_c6PcPukO2Ami6-9SrSEoYhqZcU)
 
### 1.4.2 Queuing Delay and Packet Loss
 - Let `a` denote the average rate at which packets arrive at the queue (packets/sec).
 - Let `R` be the transmission rate of the link (bits/sec).
 -  All packets consist of `L bits`.
 - `La` is the average rate of bits arriving at the queue (bits/sec).
 - The ratio `La/R` is called the **traffic intensity**.\
 &nbsp;
 - If `La/R > 1`, then the average rate at which bits arrive at the queue exceeds the rate at which the bits can be transmitted from the queue.
 - Th queue will tend to increase without bound.
 - The queuing delay will approach infinity.\
 &nbsp;
  - If `La/R <=1`, then the nature of the arriving traffic impacts the queuing delay.
  - If `one packet` arrives each `L/R seconds`, the preceding packet would be already transmitted, and it will have no queue to wait for.
  - If `N packets` arrive simultaneously each `N(L/R) seconds`, the first packet has an empty queue before it, while the second waits L/R, and the third waits 2L/R,..., and the nth packets waits (n-1)L/R.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/9-aoFIqWjI-I2hH0-rU6oDad4k-EPOTC8TsQjDUR9Lk3YkHJW6Ly38ZMIuBzjT5MMRVNXRJzt3RA)

## 1.5 Protocol Layers and Their Service Models
![enter image description here](https://lh3.googleusercontent.com/y3FYs4znbCI-AIWbQzWWt2srByFZWPHufzorJt6hrhpUmfJqhPpb_OaigWwF9I29skbS_8V19afw)
 - Each `layer provides its service` by:
1. `Performing certain actions` within that layer (for example, at the gate layer, loading and unloading people from an airplane).
2. `Using the services` of the layer `directly below it` (for example, in the gate layer, using the runway-torunway passenger transfer service of the takeoff/landing layer).

- This `simplification` itself is of considerable value by providing `modularity`, making it much easier to change the `implementation of the service` provided by the layer.
- As long as the layer provides the same service to the layer above it, and uses the same services from the layer below it, the remainder of the system `remains unchanged`.

#### Protocol Layering
![enter image description here](https://lh3.googleusercontent.com/Ay3xsutK1TYFkzIIrHnQYY2TBEG4fmuHGyawzz4AfsVjxq0Hz5u86Th8qLWJsN40WmzyGtCqVucC)
 - Each protocol belongs to one of the layers, just as each function in the airline architecture in Figure 1.22 belonged to a layer.
 - **Protocol stack** --> the protocols of the various layers.
 - A protocol layer can be implemented in software, in hardware, or in a combination of the two.
 - Potential drawbacks of protocol layering:
    - One layer may duplicate lower-layer functionality.
    - Functionality at one layer may need information (for example, a timestamp value) that is present only in another layer.

#### Application Layer
| Protocol | Function |
|--|--|
| HTTP | Web document request and transfer |
| SMTP | Transfer of e-mail messages |
| FTP | Transfer of files between two end systems |
| DNS | Translation of human-friendly names for Internet end systems like www.ietf.org to a 32-bit network address |

- An application-layer protocol is `distributed over multiple end systems`, with the application in one end system using the protocol to exchange packets of information with the application in another end system.
- We’ll refer to this packet of information at the application layer as a **message**.

### Transport Layer
- The Internet’s transport layer transports application-layer messages between application endpoints.
- In the Internet there are two transport protocols, `TCP` and `UDP`.
 - ***TCP*** -->
    - Connection-oriented service.
    - Guaranteed delivery of application-layer messages to the destination and flow control (that is, sender/receiver speed matching).
    - Breaks long messages into `shorter segments` and provides a `congestion-control mechanism`, so that a source `throttles its transmission rate` when the network is congested.
 - ***UDP*** -->
     - Connectionless service. 
     - No-frills service that provides no reliability, no flow control, and no congestion control.
 - We’ll refer to a transport-layer packet as a **segment**.

### Network Layer
 - Responsible for `moving` network-layer `packets` known as **datagrams** from `one host to another`.
 - The Internet transport-layer protocol (TCP or UDP) in a source host passes a transport-layer `(1) segment` and a `(2) destination address` to the network layer.
 - The network layer then provides the service of delivering the segment to the `transport layer in the destination host`.
 - The Internet’s network layer includes the celebrated `IP Protocol`, which defines the `fields` in the datagram as well as how the `end systems and routers` act on these fields.

### Link Layer
 - To move a packet `from one node` (`host or router`) `to the next node` in the route, the network layer relies on the services of the link layer.
 - In particular, at each node, the network layer passes the datagram down to the link layer, which delivers the datagram to the next node along the route.
 - Some link-layer protocols provide reliable delivery, from `transmitting node`, `over one link`, to `receiving node`.
 - Examples:
    -  **Ethernet**.
    -  **WiFi**.
    - **The cable access network’s DOCSIS protocol**.
- We’ll refer to the linklayer packets as **frames**.

### Physical Layer
 - ***Job of the link layer*** --> is to move `entire frames` from one network element to an adjacent network element.
 - ***Job of the physical layer*** --> is to move the `individual bits` within the frame from one node to the next.
 - The protocols in this layer are again `link dependent` and further depend on the actual `transmission medium` of the link (for example, `twisted-pair copper wire`, single-mode fiber optics).

## Encapsulation
![enter image description here](https://lh3.googleusercontent.com/MFpmzX2ShT3IHTBC8j6FsF7tT9gLzsZadLsw7of2sZnz74t-uAGDpKf0w1UHlkaMLbfHm6gV3g4h)\
&nbsp;
 - Routers and link-layer switches *`do not implement`* all of the layers in the protocol stack.
   - Link-layer switches implement `layers 1 and 2`.
   - Routers implement `layers 1 through 3`.
- Hosts implement `all five layers`.
- At the sending host, 
   1. An application-layer message (M in Figure 1.24) is passed to the transport layer.
   2. The transport layer takes the message and `appends additional information` (so-called `transport-layer header information, Ht` in Figure 1.24) that will be used by the receiver-side transport layer.
  3. The application-layer message and the transport-layer header information together constitute the **transport-layer segment**.
  4. Same happens for all protocol layers.  \
&nbsp;
 - The process of encapsulation can be more complex than that described above.
 - A large message may be divided into multiple transport-layer segments (which might themselves each be divided into multiple network-layer datagrams).
 - At the receiving end, such a segment must then be reconstructed from its constituent datagrams.