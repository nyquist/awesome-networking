# Awesome Computer Networking Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
An [awesome list](https://github.com/sindresorhus/awesome) of resources to design, implement and operate computer networks.

# Contents
- [Network Design Resources](#network-design-resources)
- [Network Implementation](#network-implementation)
  - [Routing](#routing)
  - [Switching](#switching)
  - [VPN](#vpn)
  - [Network Services](#network-services)
  - [DNS and DHCP Servers](#dns-and-dhcp-servers)
  - [Network Simulators and Traffic Generators](#network-simulators-and-traffic-generators)
  - [Network Connectivity](#network-connectivity)
- [Network Operations](#network-operations)
  - [Network Change Management](#network-change-management)
  - [Network Automation](#network-automation)
  - [AI for Networking](#ai-for-networking)
  - [Network Monitoring](#network-monitoring)
  - [Security Monitoring](#security-monitoring)
  - [Network Inventory](#network-inventory)
- [Networking Labs](#networking-labs)
- [Related Resources](#related-resources)
  - [Networking Utilities](#networking-utilities)
  - [Systems Monitoring](#systems-monitoring)
  - [Knowledge Resources](#knowledge-resources)

# Network Design Resources
- [Arista Design and Deployment Guides](https://www.arista.com/en/solutions/design-guides)
- [Aruba Validated Solution Guides](https://arubanetworking.hpe.com/techdocs/VSG/) - Validated campus and data center design guides for HPE Aruba Networking solutions.
- [Cisco Design Zone](https://www.cisco.com/c/en/us/solutions/design-zone.html#~stickynav=1)
- [Cumulus Linux Documentation](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/)
- [Fortinet Document Library](https://docs.fortinet.com/) - Official Fortinet documentation, including architecture and design guides for SD-WAN, campus, and data center deployments.
- [Juniper Networks Documentation](https://networkingdocs.hpe.com/documentation/juniper/)
- [Nokia Validated Designs Hub](https://documentation.nokia.com/networks-design-hub/data-center-networks.html) - Rigorously tested, automation-ready data center network architectures.

# Network Implementation
## Routing
- [BIRD](https://bird.network.cz/) - Open-source BGP, OSPF, RIP and Babel routing daemon; a mainstay of route servers at internet exchange points.
- [ExaBGP](https://github.com/Exa-Networks/exabgp) - Programmatic BGP: announce and withdraw routes from scripts via a simple text configuration.
- [Free Range Routing](https://frrouting.org/) - IP routing protocol suite for Linux and Unix platforms which includes protocol daemons for BGP, IS-IS, LDP, OSPF, PIM, and RIP.
- [OpenBGPD](https://www.openbgpd.org/) - OpenBSD BGP daemon; a free alternative to commercial route reflectors, also packaged on other BSDs and Linux.
- [VyOS](https://vyos.io/) - Open source network operating system that can be installed on physical hardware or a virtual machine on your own server, or a cloud platform.

## Switching
- [DPDK](https://www.dpdk.org/) - Libraries and drivers for fast userspace packet processing; the base for most modern high-speed dataplanes.
- [FD.io VPP](https://fd.io/) - Vector packet processing framework: userspace forwarding at high packet rates.
- [Open vSwitch](https://www.openvswitch.org/) - Production-quality multilayer virtual switch; the standard switching layer in SDN and hypervisor networking.
## VPN
- [Firezone](https://github.com/firezone/firezone) - Open-source VPN server and egress firewall for Linux built on WireGuard. Firezone is easy to set up (all dependencies are bundled thanks to Chef Omnibus), secure, performant, and self hostable.
- [Headscale](https://github.com/juanfont/headscale) - Self-hosted coordination server implementing the Tailscale control plane.
- [Netbird](https://github.com/netbirdio/netbird) - Open-source WireGuard-based mesh VPN with access control, private ACLs and SSO integration.
- [OpenVPN](https://openvpn.net/) - The classic open-source SSL/TLS VPN server and client.
- [Pilot Protocol](https://github.com/TeoSlayer/pilotprotocol) - Overlay network stack for AI agents with virtual addresses, encrypted UDP tunnels (AES-256-GCM), NAT traversal, and mutual trust. Written in Go with zero dependencies.
- [PiVPN](https://www.pivpn.io/) - Simplest OpenVPN setup and configuration, designed for Raspberry Pi.
- [strongSwan](https://www.strongswan.org/) - Cross-platform IPsec-based VPN solution with full IKEv1/IKEv2 support.
- [Tailscale](https://tailscale.com/) - Zero-config WireGuard-based mesh VPN with SSO; free tier, commercial for advanced features.
- [Tunnet](https://github.com/tunnetio/Tunnet) - Open-source private mesh networking with a self-hostable control plane, public tunnels, and identity-based access (source-available).
- [WireGuard](https://www.wireguard.com/) - Fast, modern, formally verified VPN with a minimal codebase; in-kernel since Linux 5.6.

## Network Services
- [Bunny.net](https://bunny.net/) - Global Content Delivery Platform
- [MikroRadius](https://mikroradius.com) - Cloud RADIUS, Wi-Fi vouchers, captive portal and PPPoE management for MikroTik RouterOS, free tier for 1 router.
- [OPNsense](https://opnsense.org/) - Open-source firewall and routing platform, forked from pfSense with a hardening focus.
- [pfSense](https://www.pfsense.org/) - FreeBSD-based open-source firewall and routing distribution.
- [Pi-Hole](https://pi-hole.net/) - Network-wide ad blocking via your own Linux hardware.
- [PortNox](https://www.portnox.com/pricing/) - Network Access Control as a Service (Commercial)

## DNS and DHCP Servers
- [BIND9](https://www.isc.org/bind/) - The reference implementation of DNS: authoritative and recursive server from ISC.
- [CoreDNS](https://coredns.io/) - Plugin-chain DNS server; the DNS engine behind Kubernetes and many service meshes.
- [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) - Lightweight DNS forwarder and DHCP server for small networks.
- [Kea DHCP](https://www.isc.org/kea/) - Modern DHCPv4/DHCPv6 server from ISC with a configuration API and hooks.
- [Knot DNS](https://www.knot-dns.cz/) - High-performance authoritative-only DNS server.
- [PowerDNS](https://www.powerdns.com/) - Authoritative and recursive DNS with database-backed zones and an API.
- [Unbound](https://www.nlnetlabs.nl/projects/unbound/about/) - Validating, recursive, caching DNS resolver.

## Network Simulators and Traffic Generators
- [Aurora](https://github.com/Daniele-Cangi/Aurora) - A C++20 network research testbed for deterministic heterogeneous-network simulation and authenticated process-separated UDP transport emulation, with reproducible testing of fixed and bio-inspired adaptive protection policies.
- [GNS3](https://www.gns3.com/) - Network software emulator that allows the combination of virtual and real devices, used to simulate complex networks.
- [hping3](https://github.com/antirez/hping) - Command-line packet crafting and network probing tool.
- [iperf3](https://github.com/esnet/iperf) - TCP, UDP and SCTP bandwidth measurement tool, the de facto standard for link benchmarking.
- [MIMIC Simulator](https://www.gambitcomm.com/site/products.php) - Simulates up to 100,000 SNMP, NetFlow/IPFIX, gNMI, Redfish/IPMI and IoT (MQTT, CoAP) devices on one server, to test network management, telemetry and monitoring applications (commercial).
- [Mininet](https://mininet.org/) - Instant Virtual Network on your Laptop.
- [Multi-Generator](https://github.com/USNavalResearchLaboratory/mgen) - Open source software that provides the ability to perform IP network performance tests and measurements using TCP and UDP/IP traffic.
- [Network-Conditions-Emulator](https://github.com/marty90/Network-Conditions-Emulator) - Artificially limit uplink and downlink bandwidth, delay and loss rate on selected interfaces.
- [Ostinato](https://ostinato.org/) - Packet crafter, network traffic generator and analyzer with a friendly GUI.
- [pyNTM](https://pyntm.readthedocs.io/en/latest/index.html) - a network traffic modeler written in python 3.
- [Scapy](https://github.com/secdev/scapy) - Python library for crafting, sending, sniffing and dissecting packets.
- [SIPp](https://sipp.sourceforge.net/index.html) - Free Open Source test tool / traffic generator for the SIP protocol.
- [snabb](https://github.com/snabbco/snabb) - Snabb (formerly "Snabb Switch") is a simple and fast packet networking toolkit.
- [StarTrinity SIP Tester™](https://startrinity.com/VoIP/SipTester/SipTester.aspx) - VoIP monitoring and testing tool, VoIP recorder.
- [tcpreplay](https://github.com/appneta/tcpreplay) - Replay previously captured pcap traffic at arbitrary rates.
- [TRex](https://trex-tgn.cisco.com/) - Cisco's open-source traffic generator at scale, stateful and stateless.
- [vqfx10k-vagrant](https://github.com/juniper/vqfx10k-vagrant) - Vagrant files to bring up Juniper virtual QFX instances.
  
## Network Connectivity
- [Megaport](https://www.megaport.com/) - Network as a Service (NaaS) platform (commercial)
- [OTDR Master](https://otdrmaster.com/en) - Browser-based viewer for fiber OTDR trace files (.sor, .trc, .tst and other vendor formats): trace, events, cursor measurements, PDF report (free, optional paid plan)
- [Packetfabric](https://packetfabric.com/) - Network as a service provider (commercial)
- [Subtelforum Online Map](https://subtelforum.com/online-map/) - Submarine cables map

# Network Operations

## Network Change Management
- [Batfish](https://github.com/batfish/batfish) - Network configuration analysis tool that can find bugs and guarantee the correctness of (planned or current) network configurations.
- [fetchconfig](https://github.com/udhos/fetchconfig) - fetchconfig is a Perl script for retrieving configuration of multiple devices.
- [Jazigo](https://github.com/udhos/jazigo) - Jazigo is a tool written in Go for retrieving configuration for multiple devices, similar to rancid, fetchconfig, oxidized, Sweet.
- [Jerikan](https://github.com/jerikan-network/cmdb) - a configuration management system for network teams
- [Netshot](https://github.com/netshot-net/Netshot) - Network configuration and compliance management software.
- [Oxidized](https://github.com/ytti/oxidized) - Network device configuration backup tool. It's a [RANCID](https://www.shrubbery.net/rancid/) replacement.
- [stockpiler](https://github.com/lykinsbd/stockpiler) - Stockpiler gathers network device configurations and stores them in a local Git repository.
- [sweet](https://github.com/AppliedTrust/sweet) - Network device configuration backups and change alerts for the 21st century - inspired by RANCID.

## Network Automation
- [Ansible](https://github.com/ansible/ansible) - IT automation platform that makes your applications and systems easier to deploy by using SSH, with no agents to install on remote systems.
- [AWX](https://github.com/ansible/awx) - the upstream project for Tower / AAP2, a commercial derivative of AWX.
- [Blackbox](https://backbox.com/) - Network automation for the hybrid multi-cloud era (commercial).
- [CNaaS-NMS](https://github.com/SUNET/cnaas-nms) - Campus Network-as-a-Service - Network Management System. Software to automate management of a campus network (LAN).
- [GitNOps](https://github.com/mcgonagle/GitNops) - GitNops is an operational framework that takes DevOps best practices used for application development such as version control, collaboration, compliance, and CI/CD, and applies them to network automation.
- [gotextfsm](https://github.com/sirikothe/gotextfsm) - Port of Google's TextFSM library from Python to Go/Golang.
- [itential.com](https://www.itential.com/) - Low-Code Automation for Physical, Virtual, and Cloud Networks (commercial).
- [Napalm](https://napalm-automation.net/) - Vendor neutral, cross-platform open source project that provides a unified API to network devices.
- [Nephio](https://nephio.org/) - Nephio’s goal is to deliver carrier-grade, simple, open, Kubernetes-based cloud native intent automation and common automation templates.
- [netmiko](https://github.com/ktbyers/netmiko) - Multi-vendor library to simplify Paramiko SSH connections to network devices.
- [nornir](https://github.com/nornir-automation/nornir) - Pluggable multi-threaded framework with inventory management to help operate collections of devices.
- [ntc-templates](https://github.com/networktocode/ntc-templates) - TextFSM templates for parsing show commands of network devices.
- [pyats](https://developer.cisco.com/pyats/) - pyATS enable network engineers to perform stateful validation of their device operational status.
- [Scrapli](https://github.com/scrapli/scrapli) - Python library for SSH/Telnet connections to network devices with structured, fast parsing; a modern alternative to Netmiko.
- [TextFSM](https://github.com/google/textfsm) -  Python module for parsing semi-structured text into Python tables.
- [trigger](https://github.com/trigger/trigger) - Robust network automation toolkit written in Python that was designed for interfacing with network devices.
- [TTP](https://github.com/dmulyalin/ttp) - TTP is a Python library for semi-structured text parsing using templates.
- [Unimus](https://unimus.net/) Unimus makes Network Automation and Configuration Management easy (commercial).
- [xpresso](https://github.com/CiscoTestAutomation/xpresso) - the standard pyATS UI dashboard

## AI for Networking
- [genieacs-mcp](https://github.com/GeiserX/genieacs-mcp) - MCP server for GenieACS, the open-source TR-069 ACS: lets an AI assistant search routers, ONTs and other CPE devices, read their parameters, tasks and faults, and reboot them, push firmware or set parameters.
- [NetClaw](https://github.com/automateyournetwork/netclaw) - A CCIE-level AI network engineering coworker, built on OpenClaw
- [NetPilot](https://www.netpilot.io) - AI agent that designs, builds, and validates multi-vendor network labs from a plain-English prompt, on real NOSes (Cisco, Juniper, Arista, Nokia, and more) via containerlab.

## Network Monitoring
- [BGPAlerter](https://github.com/nttgin/BGPalerter) - Self-configuring BGP monitoring tool
- [Cacti](https://www.cacti.net/) - RRDtool-based network graphing and monitoring frontend.
- [Elastiflow](https://github.com/robcowart/elastiflow) - Netflow collector and reporting.
- [Forward Networks](https://www.forwardnetworks.com/) - Network Behavior Analysis (Commercial).
- [goFlow](https://github.com/cloudflare/goflow) - a NetFlow/IPFIX/sFlow collector in Go.
- [IS-IS Watcher](https://github.com/Vadims06/isiswatcher) - Monitors IS-IS topology changes and PDU updates in real time. Provides event visualization and historical tracking via Topolograph or centralized logging through ELK.
- [LibreNMS](https://www.librenms.org/) - Network monitoring system that supports automatic discovery, alerting, distributed polling and others.
- [MRTG](https://oss.oetiker.ch/mrtg/) - The classic SNMP bandwidth graphing tool.
- [NetHawk](https://github.com/Flowtriq/nethawk) - Real-time network traffic analysis TUI built in Go. Single binary, zero config, works over SSH. Features bandwidth monitoring, protocol breakdown, top talkers, and DDoS attack detection.
- [ntopng](https://github.com/ntop/ntopng) - Web-based network traffic analysis and flow monitoring.
- [Observium](https://observium.org/) - Low-maintenance auto-discovering network monitoring platform.
- [OSPF Watcher](https://github.com/Vadims06/ospfwatcher) - Monitors OSPF topology changes and LSA updates in real time. Provides event visualization and historical tracking via Topolograph or centralized logging through ELK.
- [Packet Communication Investigator](https://github.com/michoo/pci) - import network traffic into a graphtool to analyse packet interactions between machines and network.
- [perfSONAR](https://www.perfsonar.net) - Network measurement toolkit designed to provide federated coverage of paths, and help to establish end-to-end usage expectations.
- [pmacct](https://github.com/pmacct/pmacct) - Small set of multi-purpose passive network monitoring tools, including Netflow or IPFIX generation.
- [rkik](https://github.com/aguacero7/rkik) - Light, easy-to-use monitoring tool for NTP servers
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) - Self-hosted HTTP/TCP availability and response-time monitoring with TLS certificate and domain expiry checks and status pages.
- [SmokePing](https://github.com/oetiker/SmokePing) - Latency and loss measurement with RRDtool graphing and alerting.
- [Smoking Pi](https://github.com/estcarisimo/smoking-pi) - Latency and packet loss monitoring for an internet connection, built on SmokePing. Runs ping, DNS, TCP, and HTTP probes from a Raspberry Pi or a Linux host, with the history in Grafana. 
- [sping](https://github.com/LambdaBytes/sping) - Cross-platform ICMP/TCP connectivity diagnostics with multi-target monitoring, gateway/WAN context, and structured JSON output.
- [ToDD](https://github.com/toddproject/todd) - Distributed, testing-on-demand system focused on testing network related conditions.
- [UDPing](https://github.com/yahoo/UDPing) - Measure latency and packet loss across a link.
- [Vaping](https://github.com/20c/vaping) - vaping is a healthy alternative to smokeping.
- [vFlow](https://github.com/EdgeCast/vflow) - High-performance, scalable and reliable IPFIX, sFlow and Netflow collector (written in pure Golang).
- [vnStat](https://github.com/vergoh/vnstat) - Console-based network traffic monitor with persistent per-interface accounting.
- [Whilo Trace](https://github.com/Whilo-Labs/whilo-trace) - Desktop app that monitors the network path to several hosts at once: per-hop packet loss and latency over time, the hop where the loss starts, the route on a world map and a report for the ISP.
- [Zabbix](https://www.zabbix.com/) - Enterprise-class open-source monitoring for networks, servers and services.
## Security Monitoring
- [Arkime](https://github.com/arkime/arkime) - Arkime augments your current security infrastructure to store and index network traffic in standard PCAP format, providing fast, indexed access.
- [Canary](https://canary.tools/) - Honeypot solution (commercial).
- [CanaryTokens](https://canarytokens.org/generate) - Free honeytoken.
- [cPacket](https://www.cpacket.com) - Performance monitoring solutions that deliver real-time analysis and coverage (Commercial).
- [FastNetMon](https://fastnetmon.com/) - DDoS detection tool (Open Source or Commercial).
- [Flowtriq](https://github.com/Flowtriq/flowtriq-pfsense-opnsense) - Commercial DDoS detection for pfSense, OPNsense, and VyOS routers via NetFlow export, with real-time alerting and automated mitigation.
- [iotaudit](https://github.com/emirmrkaljevic/iotaudit) - Local CLI that audits the smart home devices on your own network: who each one talks to, unencrypted traffic, open ports, default credentials and known CVEs, with an A to F grade and an HTML report.
- [Malcolm](https://github.com/idaholab/Malcolm) - Malcolm is a powerful, easily deployable network traffic analysis tool suite for full packet capture artifacts (PCAP files) and Zeek logs.
- [SafePcap](https://omnipacket.com/safepcap) - GDPR and NISTIR 8053 Compliance for your Pcap files.
- [Security Onion](https://securityonion.net/) - Linux distribution for threat hunting and network security monitoring, bundling Suricata and Zeek.
- [Snort](https://www.snort.org/) - The original open-source IDS/IPS.
- [Suricata](https://suricata.io/) - High-performance open-source IDS/IPS with full protocol analysis and file extraction.
- [tcpcat](https://github.com/NycolazSec/tcpcat) - Port scanner for the servers you administer: checks what is reachable against exposure rules written in YAML, reports the gaps in CI, and tests the ports of an earlier scan again to confirm each fix.
- [wanguard-notify](https://github.com/Flowtriq/wanguard-notify) - Alert bridge for Andrisoft Wanguard that forwards DDoS attack notifications to Slack, Discord, PagerDuty, Telegram, Microsoft Teams, email, and webhooks.
- [Zeek](https://zeek.org/) - Zeek is an open source network security monitoring tool.
- [zeek2es](https://github.com/corelight/zeek2es) - A Zeek log to Elastic/OpenSearch log converter.

## Network Inventory
- [drawthe.net](https://github.com/cidrblock/drawthe.net) - Draws network diagrams dynamically from a text file describing the placement, layout and icons.
- [infrahub](https://github.com/opsmill/infrahub) -  Infrahub is a graph-based data management platform with built-in version control, CI workflows, peer review, and API access. It’s purpose-built to power reliable infrastructure automation at scale.
- [ipfabric](https://ipfabric.io/product/network-mapping) - Network Topology Mapping & Visualization (Commercial).
- [nautobot](https://github.com/nautobot/nautobot) - Network Source of Truth & Network Automation Platform.
- [netbox](https://github.com/digitalocean/netbox) - IP address management (IPAM) and data center infrastructure management (DCIM) tool.
- [nsot](https://github.com/dropbox/nsot) - Network Source of Truth is an open source IPAM and network inventory database.
- [phpipam](https://phpipam.net/) - Open-source web IP address management application (IPAM).
- [Scanopy](https://github.com/scanopy/scanopy) - Network documentation tool that discovers devices on a schedule, draws L2 and L3 diagrams from the network itself, and keeps a device inventory (open source, with paid editions).
- [TopoAI](https://www.topoai.cc/) - AI-assisted network topology diagram drafts from sanitized natural-language infrastructure scenarios for documentation and handoffs.

# Networking Labs
- [Cisco DevNet Labs](https://developer.cisco.com/site/sandbox/) - Cisco's sandboxing environment.
- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) - Cisco's original (and in later years free) network simulation tool.
- [CloudMyLab](https://cloudmylab.com) - Managed hosted labs for GNS3, EVE-NG and Cisco Modeling Labs on cloud or bare-metal (commercial); official EVE-NG hosting partner.
- [CML](https://www.cisco.com/site/us/en/learn/training-certifications/training/modeling-labs/index.html) - Cisco Modeling Labs is a network simulation tool with both free and paid versions. CML is the successor to VIRL. Community contributed content and resources are available via [cml-community](https://github.com/CiscoDevNet/cml-community).
- [containerlab](https://github.com/srl-labs/containerlab) - Container-based networking labs, though support has been added to integrate Virtual Machines (VMs).
- [CyberWebEyeOS](https://cyberwebeyeos.com/en/cli-lab/) - Online network CLI lab in the browser: task-based labs for 13 vendor families, checked against simulated device state.
- [dCloud](https://dcloud.cisco.com/) - Fully scripted, customizable environments available almost instantly in the cloud for free.
- [EVE-NG](https://www.eve-ng.net/) - The Emulated Virtual Environment For Network, Security and DevOps Professionals. There is a paid Professional Edition as well as a free [Community Edition](https://www.eve-ng.net/index.php/community/).
- [Hack the Route](https://hacktheroute.com/) - Browser-based networking labs on real Linux machines and links: addressing, switching and VLANs, OSPF, BGP, NAT, DNS, VPNs and firewalls with ip, tcpdump and nft, guided steps that check your work, and break/fix faults. Free and paid versions.
- [natted.cloud](https://natted.cloud) - Browser-based networking labs built on Linux network namespaces, with BIRD2 for OSPF/BGP and iptables for firewalling and NAT. Build a topology, trace a packet hop by hop, or run real `ping`, `traceroute` and `birdc` against it. Free, no install.
- [netlab](https://github.com/ipspace/netlab) - netlab is bringing infrastructure-as-code concepts to networking labs. You'll describe your high-level network topology and routing design in a YAML file, and the tools in this repository auto-define details.
- [PNETLab](https://github.com/pnetlab/pnetlab_main) - Introducing the most powerful tool to create, share and practice Networking Lab with multi-vendors.
- [zNetLaB](https://znetlab.com) - Browser-based network simulator with multi-vendor command lines (Cisco IOS/IOS-XE, NX-OS, IOS XR, Junos, Arista EOS) and 3000+ auto-checked guided labs from CCNA to CCIE level. Free tier, no install.

# Related Resources

## Networking Utilities
- [chromaterm](https://github.com/hSaria/ChromaTerm) - ChromaTerm is a Python module and script used for coloring the output to terminals.
- [iproute2](https://github.com/shemminger/iproute2) - The Linux networking toolbox: ip, ss and tc for interfaces, routes, sockets and traffic control.
- [IPWho](https://www.ipwho.org) - IP geolocation API providing IPv4 and IPv6 location, ASN and ISP information, with a free plan.
- [MoonProxy](https://github.com/MoonProxyHQ/moonproxy-desktop) - Open-source cross-platform GUI desktop client for FRP (fast reverse proxy), enabling NAT traversal without touching the command line.
- [net-benchmark](https://github.com/net-benchmark/net-benchmark) - DNS/HTTP/SSL benchmarking and diagnostics CLI.
- [netshoot](https://github.com/nicolaka/netshoot) - a Docker + Kubernetes network trouble-shooting swiss-army container.
- [NsLookup.io](https://www.nslookup.io) - Simple service that shows all DNS records for a domain name.
- [ops_tcpdump_handler](https://github.com/cerner/ops_tcpdump_handler) - Chef Cookbook to test network connectivity .
- [prt](https://github.com/rekurt/prt) - Terminal UI for inspecting network connections and identifying the processes using local ports on macOS and Linux.
- [telnetmyip.com](https://telnetmyip.com/) - Get your public IP over telnet or SSH with a JSON reply; ipv4. and ipv6. endpoints test a specific IP stack.
- [Topolograph](https://topolograph.com/) - Network visualization and analytics platform that reconstructs OSPF and IS-IS topologies from LSDB data. Supports offline analysis, topology comparison, what-if scenarios and historical event tracking.
- [Valla DNS](https://valladns.com) - Free, no-signup browser-based DNS, WHOIS, propagation, SSL and email-health (SPF/DKIM/DMARC/MX) checker with a global propagation map.

## Systems Monitoring
  - [Elasticsearch](https://github.com/elastic/elasticsearch) - Open Source, Distributed, RESTful Search Engine.
  - [LogStash](https://github.com/elastic/logstash) - Transport and process your logs, events, or other data.
  - [Kibana](https://github.com/elastic/kibana) - Analytics and search dashboard for Elasticsearch.
- [ELK Stack](https://www.elastic.co/elastic-stack) - Elasticsearch, Logstash, and Kibana: the open-source stack for search, log ingestion, and visualization.
- [Grafana](https://grafana.com/) - Open source software for time series analytics.
- [Graylog](https://www.graylog.org/) - Parse and enrich logs, wire data, and event data from any data source (Commercial, Free for less than 5GB/day).
- [monit](https://mmonit.com/monit/) -Small Open Source utility for managing and monitoring Unix systems. Monit conducts automatic maintnance and repair and can execute meaningful causal actions in error situations.
- [netdata](https://github.com/firehol/netdata) - Distributed real-time performance and health monitoring.
- [Prometheus](https://prometheus.io/) - Open-source systems monitoring and alerting toolkit originally built at SoundCloud.
- [sensu](https://sensuapp.org/) - Monitor servers, services, application health, and business KPIs. Collect and analyze custom metrics. Get notified about failures before your users do. Give your business the competitive advantage it deserves. (Open Source or Commercial).
- [SolidPing](https://github.com/fclairamb/solidping) - Self-hosted uptime monitoring with ICMP, TCP, UDP, DNS, NTP, TLS certificate and SNMP (v1/v2c/v3, OID value) checks. Private agents probe hosts inside a LAN and connect out to the server over WebSocket.

## Knowledge Resources
- [Cisco DevNet Basics](https://developer.cisco.com/video/net-prog-basics) - Learn network programmability basics.
- [Cisco Tools](https://www.cisco.com/c/en/us/support/web/tools-catalog.html) - List of Cisco tools maintained by Cisco.
- [Juniper Day One Books](https://www.juniper.net/documentation/jnbooks/us/en/day-one-books) - Day One Books cover networking technologies using step-by-step instructions and practical examples written by working engineers
- [Packet Pushers Podcast](https://packetpushers.net/) - Podcast about data networking by network architects. Deeply technical & unabashedly nerdy.
- [Risky Business Podcast](https://risky.biz/) - Features news and in-depth commentary from security industry luminaries.
- [Software Gone Wild Podcast](https://www.ipspace.net/Podcast/Software_Gone_Wild/) - Software Gone Wild is focusing on architectures, solutions and technologies that real networking engineers use in production networks.

