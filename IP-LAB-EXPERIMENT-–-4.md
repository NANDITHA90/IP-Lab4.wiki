# 1) TCP WIRESHARK

### **a)** IP ADDRESS and TCP PORT NUMBER 
- IP Address : **192.168.1.102**
- PORT Number : **1161**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/95e8601b-b5b1-4687-95af-8935775d059c)


### **b)** IP ADDRESS and PORT 
- IP Address (gaia.cs.umass.edu) : **128.119.245.12**
-  PORT Number it is Sending and Receiving TCP Segments for this Connection : **80**

Since this lab is about TCP rather than HTTP, let’s change Wireshark’s “listing of captured packets” window so that it shows information about the TCP segments containing the HTTP messages rather than about the HTTP messages. To have Wireshark do this, select **Analyze->Enabled Protocols**. Then **uncheck the HTTP box** and select **OK**.

- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/a86ec3a3-324c-4902-bc78-3b5495f66a6d)


### **c)** SEQUENCE NUMBER of the TCP SYN Segment 
- Sequence Number (used to initiate the TCP connection between the client computer and gaia.cs.umass.edu): **0**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/c99b7136-67e1-4776-bf4b-d5b64a7d0fd1)

- Segment that IDENTIFIES the Segment as a SYN Segment : **SYN FLAG is Set to 1**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/c526efcb-920d-4f36-b6c2-4e7f6fc0619d)


### **d)** SEQUENCE NUMBER of the SYNACK Segment 
- Sequence Number (sent by gaia.cs.umass.edu to the client computer in reply to the SYN) : **0**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/23995850-16da-46ec-ac4e-0b81395da4ee)

- Value of the Acknowledgement Field (SYNACK Segment): **1**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/1d94702c-197a-44dc-8c95-9c4f8737c7c4)

- The value of the Acknowledgement field in the SYNACK segment is determined by the server gaia.cs.umass.edu.
- The server **adds** **1** to the initial sequence number of SYN segment from the client computer.
- Here, the initial sequence number of SYN segment from the client computer is **0**.
- That's why the value of the Acknowledgement field in the SYNACK segment is **1**.

- Segment that IDENTIFIES the Segment as a YNACK Segment : **Both SYN flag and Acknowledgement in the segment are set to 1**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/ae17ece9-a82a-46f7-a796-46adc3b1cd11)


### **e)** SEQUENCE NUMBER of the TCP Segment 
- Sequence Number (Containing the HTTP POST Command) : **1**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/7573d19e-148c-48ac-86fd-c064c9c20a75)
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/b304d618-3555-40fb-a0a7-6aa0935a6ab5)
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/fdff48d4-3e55-47a4-a457-573c3b29b314)

### **f)** RTT GRAPH 
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/c0d33caa-2a4e-4869-bd89-6b970409087c)
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/40a1d859-eb14-4da5-8b2c-3f81dbfab0f0)

### **g)** LENGTH
- Length of each of the first six TCP Segments :
  - **1st** Segment : **565**
  - **2nd** Segment : **1460**
  - **3rd** Segment : **1460**
  - **4th** Segment : **1460**
  - **5th** Segment : **1460**
  - **6th** Segment : **1460**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/8002ef0a-42f9-4485-b8f0-f38fe58ab970)

### **h)** RETRANSMITTED SEGMENTS (Trace File)
- **NO**, there are no Retransmitted Segments in the trace file since in the time sequence graph (stevens), all sequence numbers are strictly increasing.
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/42f8d8ee-8e17-4380-bb50-bad73011ecd0)
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/f879b64f-bb98-4e4a-b009-8efa998b2046)


### **i)** THROUGHPUT (bytes transferred per unit time) 
- **Throughput Value =  Total Bytes Transferred / Time Duration** 
- Total Bytes Transferred : **164041**
- Time Duration : **0.058416**
- THROUGHPUT Value :  **2808151.876198302 Bytes/Second** (or) **2.808 MBps**


# 2) UDP WIRESHARK

### **j)** FIELDS IN UDP HEADER
- **Source Port**
- **Destination Port**
- **Length**
- **Checksum**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/df20bc0b-97d8-48af-b72d-d41f52eacaae)

### **k)** LENGTH (UDP header fields) (in Bytes)
-  Length : **2** Bytes

### **l)** VALUE in LENGTH FEILD
- The value in the Length field of a UDP header represents the **TOTAL LENGTH of the UDP DATAGRAM**, including both the **UDP HEADER and the UDP DATA (PAYLOAD)**.
- The Length field indicates the length of the **ENTIRE UDP PACKET** in **BYTES**.
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/fad634ad-aec1-436f-91d7-f25dc9c84b0a)
- In the data provided above, **UDP header is 8 bytes long**, it means that the **UDP data (payload) is 50 bytes long**.

### **m)** PROTCOL NUMBER FOR UDP
- Protocol No. : **17** (**Decimal** Notation)
- Protocol No. : **11** (**Hexadecimal** Notation)
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/eecc36a6-222e-403c-8e8b-880c341e7b78)

### **n)** PAIR OF UDP PACKETS
- UDP Sent : 
  - Source Port: **4339**
  - Destination Port: **161**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/4f716114-446e-4b9a-aab7-f6cf1c33cdc7)

- UDP Reply : 
  - Source Port : **161**
  - Destination Port : **4339**
- ![image](https://github.com/NANDITHA90/IP-Lab4/assets/85455463/5d76d3bd-f5d5-4776-80c7-c79deeab895c)
- The relation between the port numbers is that the **SOURCE PORT** on the **SEND** message is the **DESTINATION PORT** of the **REPLY** message. The **DESTINATION PORT** for the **SENT** message is also the **SOURCE PORT** for the **REPLY** message.
