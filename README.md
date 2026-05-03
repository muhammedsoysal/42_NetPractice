*This project has been created as part of the 42 curriculum by musoysal.*

# Description
NetPractice is a foundational networking project in the 42 curriculum. The primary goal is to provide a practical, hands-on understanding of TCP/IP networking through a dedicated training interface. In this project, you act as a network administrator tasked with configuring small-scale networks. By solving increasingly complex levels, I deepened my knowledge of IP addressing, subnetting logic, and routing rules required for host-to-host and host-to-internet communication.

# Instructions

### How to Run
Due to technical design and security constraints on various web browsers, it is required to use a local web server to deliver NetPractice’s web pages.

1. **Using run.sh (Preferred):**
   The project includes a shell script that automatically selects an available port, starts a Python HTTP server, and opens the simulation in your browser.
   ```bash
   bash run.sh
   ```

2. **Manual Method:**
   If the script does not function properly, you can start the server manually using Python's built-in module:
   ```bash
   python3 -m http.server 49242
   ```
   After starting the server, open your web browser and navigate to:
   `http://localhost:49242`
   The training interface entry page is:
   `http://localhost:49242/index.html`

### Submission & Level Completion
The training interface consists of several networking puzzles grouped into levels.
- You must solve a total of **10 mandatory levels**.
- For each successfully configured level (where all visual goals turn green), use the **"Get my config"** button.
- This will export a configuration file containing your solution for that specific level.
- **Requirement:** All **10 exported configuration files** must be placed at the root of your Git repository for final evaluation.
- **Submission detail:** Submit **one exported configuration file per level** (**10 files total**) in the repository root.

# Resources

### Networking Concepts Studied
During this project, I explored and implemented various networking fundamentals:

#### 1. TCP/IP & IPv4 Addressing
IPv4 addresses are 32-bit identifiers expressed in dotted-decimal format (e.g., `192.168.1.1`). They consist of four octets (8 bits each), with values ranging from 0 to 255.
- **Private Networks (RFC 1918):** IPs used locally, not routable on the public internet.
  - `10.0.0.0/8` (Class A)
  - `172.16.0.0/12` (Class B)
  - `192.168.0.0/16` (Class C)
- **Loopback Address (`127.0.0.0 - 127.255.255.255`):** Reserved for internal testing on a single device. These addresses cannot be used for communication between separate hosts.

#### 2. Subnet Mask, Subnetting & CIDR
Subnetting is the process of dividing a large network into smaller segments to reduce broadcast traffic and improve security.
- **Subnet Mask:** A 32-bit mask (e.g., `255.255.255.0`) used to separate network bits from host bits.
- **CIDR (Classless Inter-Domain Routing):** Specifies the number of bits used for the network portion (e.g., `/24`).
- **Network Address:** The very first IP in a subnet (e.g., `192.168.1.0` in `/24`). It identifies the network itself. All host bits are set to `0`. It cannot be assigned to any host.
- **Broadcast Address:** The very last IP in a subnet (e.g., `192.168.1.255` in `/24`). It is used to send data to all devices within that specific subnet. All host bits are set to `1`. It cannot be assigned to any host.
- **Usable Host Range:** All IP addresses between the Network Address and the Broadcast Address.

#### 3. Default Gateways & Routing
- **Default Gateway:** The "exit door" for a host. It is the IP address of the router interface connected to the same local subnet.
- **Static Routing:** Manually defining paths in a routing table. To ensure successful communication, the **"Ping-Pong Rule"** must be followed: a route must exist both *to* the destination and *back* to the source.

#### 4. Hardware: Switch vs. Router
- **Switch (Layer 2):** Connects devices in the same subnet and forwards traffic using MAC addresses.
- **Router (Layer 3):** Connects different subnets and forwards packets using IP addresses and a routing table.
- **Quick rule:** Same subnet → Switch, different subnet → Router (default gateway).

#### 5. OSI Model (7 Layers)
The OSI model standardizes networking into 7 abstraction layers. NetPractice specifically focuses on the first three layers (Physical, Data Link, and Network) to teach fundamental routing and switching logic:

- **Layer 1: Physical** – RAW bit transmission (cables, Wi-Fi signals).
- **Layer 2: Data Link** – Local network communication using MAC addresses and Switches.
- **Layer 3: Network** – Logical addressing and path determination using IP addresses and Routers.
- Layer 4: Transport – Ensures end-to-end communication (TCP/UDP).
- Layer 5: Session – Manages connections and sessions between applications.
- Layer 6: Presentation – Data translation, encryption, and formatting.
- Layer 7: Application – Interaction with user-facing applications (HTTP, FTP, DNS).

### AI Usage
AI tools were used for the following tasks:
- **Log Analysis:** Investigating issues such as "loop detected" errors and routing failures during level troubleshooting.
- **Network Calculations:** Verifying binary-to-decimal conversions, subnet boundaries, and usable host ranges while preparing and validating level configurations.

### References & Tutorials
- Official NetPractice training level files (`level1.json` to `level10.json`) used as training and submission artifacts.
- [DeltaNet Academy: IPv4 & Routing](https://www.youtube.com/watch?v=Yu8nz0GJpls&list=PL966g7O8Fr34Z-PsTCM1YBzB6COiu0uZp) - Video tutorials on routing logic and IP addressing.
- [DeltaNet Academy: Subnetting Masterclass](https://www.youtube.com/watch?v=1fTdar_GL9A&list=PL966g7O8Fr34AuPFQjb0v87rmtDApmmK_) - Detailed guide on subnetting and CIDR calculations.
- [Wikipedia: Classless Inter-Domain Routing (CIDR)](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) - Technical overview of CIDR notation and its applications.
- [GeeksforGeeks Networking](https://www.geeksforgeeks.org/computer-network-tutorials/) - Quick reference for OSI models and TCP/IP summaries.