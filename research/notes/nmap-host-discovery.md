────(g000sha@DESKTOP-G37OTB9)-[~/portfolio][main]
└─$ cat research/README.md << 'EOF'
heredoc> # Host Discovery in Nmap: ARP vs. ICMP
heredoc>
heredoc> Notes on the **Host Discovery** phase (identifying live hosts in a network prior to port scanning and service enumeration), focusing on how **ARP** and **ICMP** behave during Nmap scans.
heredoc>
heredoc> ---
heredoc>
heredoc> ## Overview
heredoc>
heredoc> Before scanning for open ports or running service/OS detection, the first step in a network assessment is determining which targets are online. Depending on whether the target is in the same local broadcast domain or across a routed network, Nmap relies on different probing mechanisms.
heredoc>
heredoc> ---
heredoc>
heredoc> ## 1. ARP (Address Resolution Protocol — Layer 2)
heredoc>
heredoc> - Resolves an IPv4 address to a physical MAC address within the same local network segment (broadcast domain).
heredoc> - Operates at **Layer 2 (Data Link)** and does not traverse routers into external subnets.
heredoc> - **Nmap Behavior:** When scanning targets on a local Ethernet/LAN segment, Nmap defaults to ARP ping (`ARP who-has` / `ARP reply`) before attempting Layer 3 probes. Because OS host firewalls typically do not block ARP, this is a reliable way to detect live local hosts (`received arp-response`) even when ICMP is filtered.
heredoc>
heredoc> ---
heredoc>
heredoc> ## 2. ICMP (Internet Control Message Protocol — Layer 3)
heredoc>
heredoc> - A network-layer protocol used for diagnostics and control messages (e.g., `Echo Request` — Type 8, Code 0; `Echo Reply` — Type 0, Code 0).
heredoc> - Operates at **Layer 3 (Network)** and works across routed subnets.
heredoc> - **Nmap Behavior:** Passing `-sn` disables port scanning and triggers host discovery. When scanning remote subnets—or when ARP ping is explicitly disabled—Nmap uses ICMP Echo Requests (`-PE`) alongside other default probes. However, many firewalls drop incoming ICMP Echo Requests, which can cause active hosts to appear offline if no alternative discovery probes are used.
heredoc>
heredoc> ---
heredoc>
heredoc> ## 3. Useful Nmap Flags & Examples
heredoc>
heredoc> | Flag | Purpose |
heredoc> | :--- | :--- |
heredoc> | `-sn` | Ping scan — disables port scanning and performs host discovery only |
heredoc> | `-PE` | Sends ICMP Echo Request packets (Type 8 / Code 0) |
heredoc> | `--disable-arp-ping` | Forces Nmap to skip local ARP discovery and use Layer 3 probes |
heredoc> | `--packet-trace` | Displays every packet sent (`SENT`) and received (`RCVD`) with headers and TTL |
heredoc> | `--reason` | Prints the exact reason a host or port was marked with a given state |
heredoc> | `-iL <file>` | Reads target IPs/ranges from an input file |
heredoc> | `-oA <basename>` | Saves scan output simultaneously in `.nmap`, `.gnmap`, and `.xml` formats |
heredoc>
heredoc> ### Practical Commands
heredoc>
heredoc> ```bash
heredoc> # Scan an entire /24 subnet for live hosts and save all output formats
heredoc> sudo nmap 10.129.2.0/24 -sn -oA discovery_subnet
heredoc>
heredoc> # Scan a specific octet range
heredoc> sudo nmap 10.129.2.18-20 -sn -oA discovery_range
heredoc>
heredoc> # Scan targets from a list file
heredoc> sudo nmap -sn -iL hosts.lst -oA discovery_list
heredoc>
heredoc> # Force pure ICMP Echo discovery on a local target and inspect raw packets
heredoc> sudo nmap 10.129.2.18 -sn -PE --disable-arp-ping --packet-trace --reason -oA host_icmp
heredoc> EOF
cat: research/README.md: No such file or directory
