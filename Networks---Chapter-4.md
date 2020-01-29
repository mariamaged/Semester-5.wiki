# Networks Chapter - 4
## 4.4 The Internet Protocol (IP) - Forwarding and Addressing in the Internet
![enter image description here](https://lh3.googleusercontent.com/YGHjY-xwQ3FovtS0gAvGMtbp1JuMOMgxl5sT70vty-UGFy-xCc43jkBUCaZzOFFI_X8Sy3OLixVY)
### 4.4.1 Datagram Format 
![enter image description here](https://lh3.googleusercontent.com/BOY17v51t-8MjoDLsipGPbYBcWD67eFIrBBWrRFsgCYPA9wuL-8YVARmOZb2kQQ1229y_bXbc88v)\
&nbsp;
#### Key Fields
 - ***Version number:*** these `4 bits` specify the `IP protocol version` of the datagram. By looking at these 4 bits, the router can determine how to interpret the rest of the datagram.
 - ***Header length:*** An IPV4 datagram can contain a `variable number` of `options` (which are included in the IPV4 header). These `4 bits` are needed to determine where in the IP datagram the data actually begins. The typical IP datagram has a `20-byte header`.
 - ***Type of service:*** the type of service (TOS) bits were included in the IPv4 header to allow different types of IP datagrams (for example, datagrams particularly requiring `low delay`, `high throughput`, or `reliability`) to be distinguished from each other.
   - To distinguish **real-time** datagrams such as those used by an **IP telephony application** from **non real-time** datagrams such as those used by **FTP protocol**.
 - ***Datagram length***: the total length of the datagram (`header plus data`) measured in `bytes`. Since this fields is `16 bits`, the theoretical maximum size of the IP datagram is `65,535 bytes`. However, datagrams are rarely larger than `1,500 bytes`.\
&nbsp;
- ***Identifier, flags, fragmentation offset***: these three fields have to do with the so-called `IP fragmentation`. The new IPv6 doesn't allow for fragmentation.
- ***Time to live:*** included to ensure that datagrams `do not circulate` forever( due to, for example, a long-lived routing loop) in the network. This field is `decremented` by `one` each time the datagram is `processed by a router`. If the TTL reaches `0`, the datagram is `dropped`.
- ***Protocol***: is used only when an IP datagram reaches its final destination.  It indicates the specific `transport layer protocol` to which the `data portion` of the datagram should be passed.
  - `6` indicates TCP.
  - `17` indicates UDP.
- ***Header checksum***: aids the router in detecting `bit errors` in a received IP datagram.
  1. Treating each `2 bytes` as a number and `summing these numbers` using `1s complement arithmetic`. 
  2. A router computes the `header checksum` for each received IP datagram and detects an error condition if the checksum carried in the datagram header does not equal the computed checksum.
  3. Routers typically `discard` datagrams for which an error has been detected.\
 &nbsp;
 - ***Source and destination IP address***: When a source creates a datagram, it inserts its IP address into the `source IP address` and inserts the IP address of the ultimate destination into the `destination IP address`.
   - Often the source host determines the destination IP address **DNS lookup**.
 - ***Options:*** Since some datagrams may require options processing and others not, the amount of time needed to process an IP datagram at a router can vary greatly.
   - IP options were dropped in IPv6 header.

#### IP Datagram Fragmentation
 -  The maximum amount of data that a link layer frame can carry is called the **Maximum Transmission Unit (MTU)**.
 -  `Ethernet` frames can carry `1,500 bytes`.
 - Frames for `wide area links` can carry no more than `576 bytes`.
 - Because each IP datagram is encapsulated within the link-layer frame for transport from one router to the next router, the MTU of the link-layer protocol places a hard limit on the length of the IP datagram.

> Scenario
 - Imagine that you are a router that interconnects several links, each running link-layer protocols with different MTUs.
 - Suppose that you receive an IP datagram from one link.
 - You check your forwarding table to determine the outgoing link.
 - This outgoing link has an MTU that is smaller than the length of the datagram.
> Solution
 - The solution is to fragment the data in the IP datagram into two or more IP datagrams, encapsulate each of these smaller IP datagrams in a separate link-layer frame; and send these frames over the outgoing link.
 - Each of these smaller datagrams is referred to as a **fragment**.
 - Fragments need to be reassembled before they reach the transport layer at the destination.\
&nbsp;
 - When an datagram is created, the sending host stamps the datagram with an `identification number` as well as `source` and `destination IP address`.
    - Typically, the sending host `increments` the identification number for each datagram it sends.
 - When a router needs to fragment a datagram, each resulting datagram is stamped with the `source address`, `destination address`, and `identification number` of the *`original datagram`*.\
 &nbsp;
 - Because IP is an *unreliable service*, one or more of the fragments may never arrive at the destination.
 - For this reason, in order for the destination host to be absolutely sure that it has received the last fragment of the original datagram, the `last fragment` has a `flag bit` set to `0` whereas `all the fragments` have this `flag bit` set to `1` .
 - Also, in order for the destination host to determine whether a fragment is `missing`(and also to be able to `reassemble the fragments` in their proper order), the `offset field` is used to specify `where the fragment fits within` the original IP datagram.
 - If one or more of the fragments does not arrive at the destination, the incomplete datagram is `discarded` and not passed to the transport layer.
#### Example
 - A datagram of 4,000 bytes (20 header bytes and 3980 payload).
 - This datagram must be forwarded to a link with an MTU of 1,500 bytes.
 - This implies that the 3,980 data bytes in the original datagram must be allocated to three separate fragments.
 - Suppose that the original datagram is stamped with the identification number 777.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/iQp2woiuKQoQokFbLrYltKs4cVCnRauJYV1YkAEf0-pPe9DIWAP6jA-JRMI3drfAUIbW653miJFd)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ucfFixDRAZrHOiaUssJ-PxL3z5y9U0JkS-ONHyGeJJSK5HOk_kI7u9lNUpG1pB3RDvSIBAqJ37DF)
### 4.4.2 IPv4 Addressing
 - A host typically has only a `single link` into the network; when IP in the host wants to send a datagram, it does so over the link.
   - **Interface:** The boundary between the host and the physical link.
- Because a router's job is to receive a datagram on one link and forward the datagram to on another link, a router necessarily has two or more links to which it is conencted.
  - The boundary between the router and any of its links is also called an **interface**.
- IP requires that each host and router interface to have its own IP address.
 - Each interface on every host and router in the global internet must have an IP address that is **globally unique** (except for interfaces behind NATs).
\
&nbsp;
 - Each IP address is `32 bits long` (equivalently `4 bytes`) and there are, thus, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{32}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{32}" title="\large 2^{32}" /></a> possible IP addresses, approximately 4 billion.
 - These addresses are written in the so called **dotted-decimal notation**, in which each byte of the address is written in its decimal form and is separated by a dot from other bytes in the address.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/hOPUk-D-dectiRMnRwuC_FsVSPGkC5OGBCaqnCfvhGdr93hA0ziI3ePM2FR3PHAs-jpgZVPdDrZg)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pounV0Kx5XB_M6AGCqBhfvbkkrseZKhWkO_h1fLS48B9qizkfghCjLMlySQDUzssxvpOh61dDfsG)\
&nbsp;

#### Example
![enter image description here](https://lh3.googleusercontent.com/cTMu40h_39DaafnvqXeVxVXCqabfxVHnL3xtOZPM2aKKSAsBuE3yF_uwec6Q2c_egQlq8vbQKn5O)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/hbUwiUPkIw6jYOHAllk9rxarL9DJnvF1O62ygtQLQudhUGoFySQH6cQPFWo1zhjoNNFClg0LMq1o)\
&nbsp;
 - The three hosts in the upper-left portion and the router interface to which they are connected, all have an IP address of the form 223.1.1.xxx.
 - That is, they all have the same leftmost 24 bits in their IP address.\
 &nbsp;
 - The four interfaces are also interconnected  to each other by a network **that contains no routers**.
 - This network could be interconnected by an `Ethernet LAN`, in which case the `interfaces` would be interconnected by an `Ethernet switch` or by `wireless access point`.
 - We will represent this routerless network connecting these hosts as a **cloud**.\
 &nbsp;
 - In IP terms, this network interconnecting three host interfaces and one router interface forms a **subnet**.
 - IP addressing assigns an address to this subnet: 223.1.1.0/24 where the `/24 notation`, sometimes known as **subnet mask**, indicates that the leftmost `24 bits` of the 32 bit quantity define the subnet address.

#### Classless Interdomain Routing
> Generalizes the notion of subnet addressing.

> The IP address is divided into two parts and again has the dotted decimal form *a.b.c.d/x* where x indicates the numbers of bits in the first part of the address.
 - The `x most significant bits` of an address of the form constitute the `network portion` of the IP address, and are often referred to as the **prefix**.
 - When a router outside the organization forwards a datagram whose destination address is inside the organization, only the leading x bits of the address need to be considered.
 - The remaining 32-x bits of an address can be thought of as a **`distinguishing among the devices within the organization`**, all of which have the same network prefix.
 - These lower-order bits may (or may not) have an additional subnetting structure.\
 &nbsp;
  - Before CIDR was adopted, the network portions of an IP address were constraint to be `8`, `16`, or `24` bits in length.
    - An addressing scheme called **classful addressing**, since subnets with 8-, 16-, and 24- subnet addresses were known as class `A`, `B` and `C` networks, respectively.
    - This requirement turned out to be problematic for supporting the **rapidly growing number of organizations** with small and medium sized subnets.
    - A **class C** subnet could accommodate only up to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^8" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^8" title="\large 2^8" /></a> - 2 = 256 (two of the <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^8" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^8" title="\large 2^8" /></a> = 256 addresses are reserved for special uses.) - too small for many organizations.
    - A **class B** subnet could accommodate up to 65, 534 hosts, which was too large.\
&nbsp;
 - **The IP Broadcast address: 255.255.255.255**.
   - When a host sends a datagram with destination address 255.255.255.255, the message is delivered to `all hosts` on the `same subnet`.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/Gch0WeZM5IinA2THVCJXV2oemqE_LsEGV203oHppA5t9LzX3Tf7onBcVxe84raami-uuutzaYAci)

### Obtaining a Block of Addresses
- In order to obtain  a block of IP addresses for use within an organization's subnet, a network administrator might first contact its ISP, which would provide addresses from a larger block of addresses that had already been allocated to the ISP.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/v__1OQSj12qiSaV4PXz98pLKUMS1iTnYJAAMJf-xCzbMjdHfWZfyE5FoJ9sJsd0AvZdlIPiJR99s)\
&nbsp;
 - IP addresses are managed under the authority of of the Internet Corporation for Assigned Names and Numbers.

### Obtaining a Host Addresses: the Dynamic Host Configuration Protocol
- Once an organization has obtained a block of addresses, it can assign individual IP addresses to the host and router interfaces in its organization.
- A **`system administrator`** will typically:
  - Manually configure the IP addresses into the router.
  - Often remotely with a network management tool.
- Host addresses can also be configured manually, but more often this task is now done using the **Dynamic Host Configuration Protocol (DHCP)**. 
  - DHCP allows a host to obtain (be allocated) an IP address **automatically**.
  - A network administrator can configure DHCP so that a given host receives the `same IP address each time it connects to the network`.
  - A host may be assigned a **temporary IP address** that will be `different each time the host connects to the network`.
  - DHCP also allows a host to know additional information, such as:
     - Subnet mask.
     - Address of its first hop-router (default gateway).
     - Address of its DNS server.\
  &nbsp;
- DHCP is a **client-server protocol**.
- A client is typically a newly arriving host wanting to obtain network configuration information, including an IP address for itself.
- In the simplest case, each subnet will have a **DHCP server**.
  - If there is no server present on the subnet, a **DHCP relay agent (typically a router)** that knows the address of a DHCP server for that network is needed.
### Four Steps
#### Step 1
- *DHCP server discovery*. 
- The first task of a newly arriving host to find a DHCP server with which to interact.
- This is done using a **DHCP discover message**, which a client sends within a UDP packet to `port 67`.
- The UDP packet is encapsulated in an IP datagram.
- Its `source IP address is 0.0.0.0`.
- It `destination IP address is 255.255.255.255`.
- The DHCP client passes the IP datagram to the link layer, which then broadcasts this frame to all nodes attached to the subnets.

### Step 2
- *DHCP server offer*.
- A DHCP server receiving a DHCP discover message responds to the client with a **DHCP offer message** that is `broadcast to all nodes on the subnet`.
- Each offer message contains:
   - Transaction ID of the received discovered message.
   - The network mask.
   - The proposed IP address.
   - IP address **lease time** - the amount of time for which an IP address will be valid. It is common for the server to set the lease time to be several hours or a day.
 - Since several DHCP severs can be present on the subnet, the client can find itself in the enviable position of being able to choose from among several other offers.
### Step 3
- *DHCP request*. 
- The newly arriving client will choose from among one or more server offers and respond to its selected offer with a **DHCP request message**, `echoing back the configuration parameters`.
### Step 4
- *DHCP ACK*.
- The server responds to the DHCP request message with a **DHCP ACK message**, `confirming the request parameters`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/TpsT7FYEz__QNjbpZ3NUUL-VguX7xz2DiyWkUUvbNrQZZqNt-NJeOp_-28JgUTmNXhnEfS3t8YDm)