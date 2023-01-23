Scanning Goals:

 Looking for specific systems and applications to target

Finding live hosts: ICMP and/or TCP/UDP network scans

Finding open ports on live hosts: TCP/UDP port scans

Gather information about firewalls and IDS/IPS: Examining results and output from scanning tools

 Finding Live Hosts

ICMP - Internet Control Messaging Protocol

Ping is the most directly used ICMP commands

 Ping Sweep

-Pros: Simple and can be an effective first pass to enumerate live hosts
-Cons: 
Noisy and can be obvious to system defenders
Many Network Security Devices block ICMP
Not all systems respond to an echo request

 TCP/UDP Scanning
How do you find live hosts if ICMP is blocked? - TCP or UDP!
Pros: Can be more reliable and may be less noisy if you target specific well known TCP/UDP ports
Cons: Can be slow, especially if you are testing a lot of TCP/UDP ports

 NMAP
-NMAP can potentially determine: The computers that are active on the target network,Listening ports,What service is running on those ports (e.g. HTTP not on port 80), Operating system (meh), User credentials.

 NMAP Default Scan
Nmap does discovery with:

-an ICMP echo request

-a TCP SYN packet to port 443

-a TCP ACK packet to port 80

-an ICMP timestamp request.

Then performs a 1,000 port scan

 -NMAP has an option to do host discovery without a full port scan

    -sn  will only send pings and a few tcp packets to try and determine if a host is available

-sS Syn Scan

-T3 Normal timing

-Standard output (to monitor)

-Simple port mapping to a list of services

   -nmap-services

NMAP SYN Scan

-sS SYN Scan

  - Default scan option used when no scan option is defined

  - Can be intentionally initiated when the -sS option is set

  - This scan initiated a TCP connection with the target but never completes the three-way handshake

  - AKA SYN Scan: It sends a SYN but does not send the final ACK

NMAP TCP Connect

-sT TCP Connect Scan

  -The TCP connect scan can often be used to gather more information about the target than the stealth scan as a full TCP connection is made with the targeted host.

  -Completes the 3-way handshake


NMAP UDP Scan
–sU UDP Scan (You need to be root)

Unlike scanning TCP ports, UDP scans expect to receive replies back from systems that have the tested ports closed


-If the packet sent elicits a response from the target, then the port being probed is open


-If no response is received, then the port could be open or could be filtered by a device like a firewall


-Closed UDP ports can be identified by an ICMP response with a type 3 and code 3 response (port unreachable)


-Ports that are confirmed to be filtered will have an ICMP response of type 3 with codes of 1, 2, 9, 10, or 13, indicating various unreachable errors


NMAP Port Options

  Use the -p switch
- -p <port ranges> (only scan specific ports)

   -individual port numbers

   -ranges separated by a hyphen
 
   - -p- is a shortcut to scan 1-65535

- When scanning a combination of protocols T: = TCP, U: = UDP, S: = SCTP, and P: = IP Protocol

 ex.) -p U:53,111,137,T:21-25,80,139,8080 would scan UDP ports 53, 111,and 137, as well as the listed TCP ports.

Host Discovery vs. Port Scanning

  Two goals of reconnaissance stage
    - Find Live hosts

    - Figure out what ports/services are running on those hosts


ARP Ping-Host Discovery 

- On the local subnet -nmap will do "arp pings"

- ARP Converts IP addresses to MAC addresses with layer 2 broadcasts

- If system responds = IP is up (Only works on same subnet)

- ``--disable-arp-ping`` if you dont want this to happen


Port Scan with only NMAP

- For efficiency it may be advisable to separate host discovery and port scans

- To perform port scans without discovery use the -Pn option (this means no ping)

- -sL (use the list of targets instead of discovery)


NMAP Service and Version Detection

- Simply identifying that a port is open is useful -but understanding what service is running on that port is more beneficial

- for example: port 80 is usually http and 25 for smtp 

- ``-sv`` will perform a service detection


NMAP OS Fingerprinting

-NMAP can also do remote OS detection using TCP/IP stack fingerprinting 

-Performs dozens of tests such as 
  -TCP Initial sequence number sampling,

  -TCP options support and ordering,

  -and the initial window size check,


NMAP OS Fingerprinting 

- ``-o`` calls the OS fingerprint test

- ``--osscan-limit``
  
  -OS detection is far more effective if at least one open and one closed TCP port are found. Set this option and Nmap will skip OS detection against hosts that do not meet this criteria. This can save substantial time

- ``--max-os-tries`` (Set the maximum number of OS detection tries against a target)

- If cannot fingerprint on first try nmap will try 4 more times by default

- This can be slow, so may want to set to lower value

