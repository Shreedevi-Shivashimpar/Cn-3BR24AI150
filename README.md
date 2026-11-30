# Cn-3BR24AI150
# Computer Networks Lab (Java)

This repository contains Java implementations of 8 core Computer Networks laboratory programs covering error detection, routing algorithms, socket programming, cryptography, and congestion control[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).

## Prerequisites & How to Run

Ensure **Java Development Kit (JDK)** is installed on your system. To compile and run any program from the terminal:

```bash
javac FileName.java
java FileName```
Exp. No. Program Title Java Class / File(s) Key Networking Concept
1 Error Detection using CRC-CCITT Crc.java Data Link Layer Error Detection
2 Shortest Path using Bellman-Ford BellmanFord.java Distance Vector Routing
3 Hostname to IP Address Resolution test.java DNS / InetAddress Lookup
4 Local Host IP & Name Discovery locall.java Local Network Interface Query
5 File Transfer using TCP/IP Sockets Server.java, Client.java Connection-Oriented Socket Programming
6 Message Exchange using UDP Sockets UDPS.java, UDPC.java Connectionless Datagram Communication
7 Data Encryption & Decryption using RSA RSA.java Asymmetric Public-Key Cryptography
8 Congestion Control using Leaky Bucket lb.java Traffic Shaping & Rate Limiting

Detailed Explanation of Programs

1. Error Detecting Code Using CRC-CCITT (Crc.java)
Objective: Detect transmission errors in digital data frames using Cyclic Redundancy Check (CRC).  
How it Works: The program treats the input binary data string as a large binary number and appends n-1 zeros (where n is the length of the generator polynomial divisor). Using modulo-2 binary division (XOR operations), it computes the remainder and appends it to the original data to form the transmitted CRC codeword. At the receiver side, the received codeword is divided by the same divisor—a non-zero remainder indicates data corruption.  
2. Shortest Path Routing Using Bellman-Ford Algorithm (BellmanFord.java)
Objective: Compute the shortest path from a single source vertex to all other vertices in a weighted directed graph.  
How it Works: Implementing the core logic behind Distance Vector Routing, the program initializes distances to all nodes as infinity (999) except the source (0). It iteratively relaxes all edges |V| - 1 times using the adjacency matrix. Finally, it performs one additional pass to detect and report if the graph contains any negative-weight cycles.  
3. Find IP Address of a Given Hostname (test.java)
Objective: Resolve a domain/hostname into its corresponding IPv4 and IPv6 addresses.  
How it Works: Uses Java's java.net.InetAddress class and its getAllByName(host) method to query DNS records for a given hostname (e.g., www.geeksforgeeks.org) and prints all associated IP addresses, handling invalid hosts via UnknownHostException.
3. Find IP Address of a Given Hostname (test.java)
Objective: Resolve a domain/hostname into its corresponding IPv4 and IPv6 addresses.  
How it Works: Uses Java's java.net.InetAddress class and its getAllByName(host) method to query DNS records for a given hostname (e.g., www.geeksforgeeks.org) and prints all associated IP addresses, handling invalid hosts via UnknownHostException.  
4. Determine Local Computer IP Address and Hostname (locall.java)
Objective: Retrieve the network identity of the local machine.  
How it Works: Calls InetAddress.getLocalHost() to fetch the local host instance, then uses .getHostAddress() and .getHostName() to display the machine's local IP address and system hostname.
5. Client-Server File Transfer Using TCP/IP Sockets (Server.java & Client.java)
Objective: Transfer a file reliably from a server to a client over a TCP connection.  
How it Works:
Server (Server.java): Opens a ServerSocket on port 5000, accepts an incoming client connection, reads the requested file in 1024-byte chunks using FileInputStream, and streams the file metadata and bytes over DataOutputStream.  
Client (Client.java): Connects to the server IP on port 5000, sends the start signal, receives the byte stream via DataInputStream, and reconstructs the file locally using FileOutputStream.  
6. Client-Server Communication Using UDP (UDPS.java & UDPC.java)
Objective: Exchange messages between a client and server using connectionless datagram sockets.  
How it Works:
Server (UDPS.java): Binds a DatagramSocket to port 6788, listens continuously for incoming DatagramPacket requests, processes the payload, and sends a reply packet back using the client's extracted IP address and port.  
Client (UDPC.java): Packages a text message into a DatagramPacket, transmits it to 127.0.0.1 on port 6788, and waits to print the server's response.
7. RSA Algorithm for Encryption and Decryption (RSA.java)
Objective: Encrypt plaintext messages and decrypt ciphertext using asymmetric public-key cryptography.  
How it Works: Generates two large 1024-bit probable prime numbers (p and q) using BigInteger. It computes N = p \times q, Euler's totient \phi(N) = (p-1)(q-1), a public exponent e coprime to \phi(N), and the private key exponent d = e^{-1} \bmod \phi(N). Encryption is performed via C = M^e \bmod N and decryption via M = C^d \bmod N using .modPow().  
8. Congestion Control Using Leaky Bucket Algorithm (lb.java)
Objective: Regulate bursty network traffic into a steady, constant output rate.  
How it Works: Simulates a finite buffer (buck_cap = 4) with a fixed transmission rate (rate = 3 packets per clock tick). For each incoming packet, if adding it exceeds the bucket capacity, the packet is marked as dropped; otherwise, it is accepted into the bucket and drained at the constant output rate.  
