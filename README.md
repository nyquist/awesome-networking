# Awesome Computer Networking Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
An [awesome list](https://github.com/sindresorhus/awesome) of resources to design, implement and operate computer networks.

# Contents
- [Network Design Resources](#network-design-resources)
- [Network Implementation](#network-implementation)
  - [Routing](#routing)
  - [Switching](#switching)
  - [VPN](#vpn)
  - [Network Services](#network-services)
  - [Network Simulators and Traffic Generators](#network-simulators-and-traffic-generators)
  - [Network Connectivity](#network-connectivity)
- [Network Operations](#network-operations)
  - [Network Change Management](#network-change-management)
  - [Network Automation](#network-automation)
  - [Network Monitoring](#network-monitoring)
  - [Security Monitoring](#security-monitoring)
  - [Network Inventory](#network-inventory)
  - [Networking Labs](#networking-labs)
- [Related resources](#related-resources)
  - [DevNet Tools](#devnet-tools)
  - [DevNet Monitoring](#devnet-monitoring)
  - [DevNet Knowledgebase](#devnet-knowledgebase)
  - [DevNet Inventory](#devnet-inventory)
  - [Knowledge Resources](#knowledge-resources)

# Network Design Resources
- [Arista Design and Deployment Guides](https://www.arista.com/en/solutions/design-guides)
- [Cisco Design Zone](https://www.cisco.com/c/en/us/solutions/design-zone.html#~stickynav=1)
- [Cumulus Networks Validated Design Guides](https://cumulusnetworks.com/learn/web-scale-networking-resources/?validated-design-guides) 
- [Juniper Solution Center](https://www.juniper.net/documentation/en_US/release-independent/solutions/information-products/pathway-pages/solutions/index.html)

# Network Implementation
## Routing
- [Free Range Routing](https://frrouting.org/) - IP routing protocol suite for Linux and Unix platforms which
includes protocol daemons for BGP, IS-IS, LDP, OSPF, PIM, and RIP.
- [VyOS](https://vyos.io/) - Open source network operating system that can be installed on physical hardware or a virtual machine on your own server, or a cloud platform.

### SD-WAN
- [Silver Peak](https://www.silver-peak.com/) - SD-WAN Solution(Commercial).
## Switching
- [snabb](https://github.com/snabbco/snabb) - Snabb (formerly "Snabb Switch") is a simple and fast packet networking toolkit.

## VPN
- [Firezone](https://github.com/firezone/firezone) - Open-source VPN server and egress firewall for Linux built on WireGuard. Firezone is easy to set up (all dependencies are bundled thanks to Chef Omnibus), secure, performant, and self hostable.
- [Pilot Protocol](https://github.com/TeoSlayer/pilotprotocol) - Overlay network stack for AI agents with virtual addresses, encrypted UDP tunnels (AES-256-GCM), NAT traversal, and mutual trust. Written in Go with zero dependencies.
- [PiVPN](https://www.pivpn.io/) - Simplest OpenVPN setup and configuration, designed for Raspberry Pi.
- [Tunnet](https://github.com/tunnetio/Tunnet) - Open-source private mesh networking with a self-hostable control plane, public tunnels, and identity-based access (source-available).

## Network Services
- [Pi-Hole](https://pi-hole.net/) - Network-wide ad blocking via your own Linux hardware.
- [PortNox](https://www.portnox.com/pricing/) - Network Access Control as a Service (Commercial)
- [Bunny.net](https://bunny.net/) - Global Content Delivery Platform

## Network Simulators and Traffic Generators
- [GNS3](https://www.gns3.com/) - Network software emulator that allows the combination of virtual and real devices, used to simulate complex networks.
- [Mininet](http://mininet.org/) - Instant Virtual Network on your Laptop.
- [WANem](http://wanem.sourceforge.net/) - Wide Area Network Emulator.
- [Ostinato](https://ostinato.org/) - Packet crafter, network traffic generator and analyzer with a friendly GUI.
- [SIPp](http://sipp.sourceforge.net/index.html) - Free Open Source test tool / traffic generator for the SIP protocol.
- [StarTrinity SIP Tester™](https://startrinity.com/VoIP/SipTester/SipTester.aspx) - VoIP monitoring and testing tool, VoIP recorder.
- [Multi-Generator](https://github.com/USNavalResearchLaboratory/mgen) - Open source software that provides the ability to perform IP network performance tests and measurements using TCP and UDP/IP traffic.
- [Network-Conditions-Emulator](https://github.com/marty90/Network-Conditions-Emulator) - Artificially limit uplink and downlink bandwidth, delay and loss rate on selected interfaces.
- [snabb](https://github.com/snabbco/snabb) - Snabb (formerly "Snabb Switch") is a simple and fast packet networking toolkit.
- [vqfx10k-vagrant](https://github.com/juniper/vqfx10k-vagrant) - Vagrant files to bring up Juniper virtual QFX instances.
- [Packet Communication Investigator](https://github.com/michoo/pci) - import network traffic into a graphtool to analyse packet interactions between machines and network.
- [SafePcap](https://omnipacket.com/safepcap) - GDPR and NISTIR 8053 Compliance for your Pcap files.
- [Arkime](https://github.com/arkime/arkime) - Arkime augments your current security infrastructure to store and index network traffic in standard PCAP format, providing fast, indexed access.
- [pyNTM](https://pyntm.readthedocs.io/en/latest/index.html) - a network traffic modeler written in python 3.
- [Aurora](https://github.com/Daniele-Cangi/Aurora) - A C++20 network research testbed for deterministic heterogeneous-network simulation and authenticated process-separated UDP transport emulation, with reproducible testing of fixed and bio-inspired adaptive protection policies.
- [MIMIC Simulator](https://www.gambitcomm.com/site/products.php) - Simulates up to 100,000 SNMP, NetFlow/IPFIX, gNMI, Redfish/IPMI and IoT (MQTT, CoAP) devices on one server, to test network management, telemetry and monitoring applications (commercial).
  
## Network Connectivity
- [Packetfabric](https://packetfabric.com/) - Network as a service provider (commercial)
- [Prosimo](https://prosimo.io/) - Autonomous Multi-Cloud Network (commercial)
- [Subtelforum Online Map](https://subtelforum.com/online-map/) - Submarine cables map
- [Megaport](https://www.megaport.com/) - Network as a Service (NaaS) platform (commercial)
- [OTDR Master](https://otdrmaster.com/en) - Browser-based viewer for fiber OTDR trace files (.sor, .trc, .tst and other vendor formats): trace, events, cursor measurements, PDF report (free, optional paid plan)

# Network Operations
## Network Change Management
- [Batfish](https://github.com/batfish/batfish) - Network configuration analysis tool that can find bugs and guarantee the correctness of (planned or current) network configurations.
- [Oxidized](https://github.com/ytti/oxidized) - Network device configuration backup tool. It's a [RANCID](https://www.shrubbery.net/rancid/) replacement.
- [Netshot](http://www.netfishers.onl/netshot) - Network configuration and compliance management software.
- [Jazigo](https://github.com/udhos/jazigo) - Jazigo is a tool written in Go for retrieving configuration for multiple devices, similar to rancid, fetchconfig, oxidized, Sweet.
- [fetchconfig](https://github.com/udhos/fetchconfig) - fetchconfig is a Perl script for retrieving configuration of
	multiple devices.
- [sweet](https://github.com/AppliedTrust/sweet) - Network device configuration backups and change alerts for the 21st century - inspired by RANCID.
- [stockpiler](https://github.com/lykinsbd/stockpiler) - Stockpiler gathers network device configurations and stores them in a local Git repository.
- [Jerikan](https://github.com/jerikan-network) - a configuration management system for network teams

## Network Automation
- [gotextfsm](https://github.com/sirikothe/gotextfsm) - Port of Google's TextFSM library from Python to Go/Golang.
- [Napalm](https://napalm-automation.net/) - Vendor neutral, cross-platform open source project that provides a unified API to network devices.
- [netmiko](https://github.com/ktbyers/netmiko) - Multi-vendor library to simplify Paramiko SSH connections to network devices.
- [ntc-templates](https://github.com/networktocode/ntc-templates) - TextFSM templates for parsing show commands of network devices.
- [TextFSM](https://github.com/google/textfsm) -  Python module for parsing semi-structured text into Python tables.
- [trigger](https://github.com/trigger/trigger) - Robust network automation toolkit written in Python that was designed for interfacing with network devices.
- [TTP](https://github.com/dmulyalin/ttp) - TTP is a Python library for semi-structured text parsing using templates.
- [Ansible](https://github.com/ansible/ansible) - IT automation platform that makes your applications and systems easier to deploy by using SSH, with no agents to install on remote systems.
- [nornir](https://github.com/nornir-automation/nornir) - Pluggable multi-threaded framework with inventory management to help operate collections of devices.
- [CNaaS-NMS](https://github.com/SUNET/cnaas-nms) - Campus Network-as-a-Service - Network Management System. Software to automate management of a campus network (LAN).
- [pyats](https://developer.cisco.com/pyats/) - pyATS enable network engineers to perform stateful validation of their device operational status.
- [itential.com](https://www.itential.com/) - Low-Code Automation for Physical, Virtual, and Cloud Networks (commercial).
- [AWX](https://github.com/ansible/awx) - the upstream project for Tower / AAP2, a commercial derivative of AWX.
- [Unimus](https://unimus.net/) Unimus makes Network Automation and Configuration Management easy (commercial).
- [Blackbox](https://backbox.com/) - Network automation for the hybrid multi-cloud era (commercial).
- [Nephio](https://nephio.org/) - Nephio’s goal is to deliver carrier-grade, simple, open, Kubernetes-based cloud native intent automation and common automation templates.
- [GitNOps](https://github.com/mcgonagle/GitNops) - GitNops is an operational framework that takes DevOps best practices used for application development such as version control, collaboration, compliance, and CI/CD, and applies them to network automation.

## AI for Networking
- [Cisco LLM Security Leaderboard](https://leaderboard.aidefense.cisco.com/methodology) - Comprehensive model safety and security rankings, including single-turn score, multi-turn score, and detailed metrics.
- [NetClaw](https://github.com/automateyournetwork/netclaw) - A CCIE-level AI network engineering coworker, built on OpenClaw
- [NetPilot](https://www.netpilot.io) - AI agent that designs, builds, and validates multi-vendor network labs from a plain-English prompt, on real NOSes (Cisco, Juniper, Arista, Nokia, and more) via containerlab.
- [DefenseClaw](https://github.com/cisco-ai-defense/defenseclaw) - DefenseClaw is the enterprise governance layer for OpenClaw
- [genieacs-mcp](https://github.com/GeiserX/genieacs-mcp) - MCP server for GenieACS, the open-source TR-069 ACS: lets an AI assistant search routers, ONTs and other CPE devices, read their parameters, tasks and faults, and reboot them, push firmware or set parameters.

## Network Monitoring
- [rkik](https://github.com/aguacero7/rkik) - Light, easy-to-use monitoring tool for NTP servers
- [perfSONAR](https://www.perfsonar.net) - Network measurement toolkit designed to provide federated coverage of paths, and help to establish end-to-end usage expectations.
- [UDPing](https://github.com/yahoo/UDPing) - Measure latency and packet loss across a link.
- [Vaping](https://github.com/20c/vaping) - vaping is a healthy alternative to smokeping.
- [veryflow](https://www.veriflow.net/) - Continuous network verification system.
- [Forward Networks](https://www.forwardnetworks.com/) - Network Behavior Analysis (Commercial).
- [ToDD](https://github.com/toddproject/todd) - Distributed, testing-on-demand system focused on testing network related conditions.
- [OSPF Watcher](https://github.com/Vadims06/ospfwatcher) - Monitors OSPF topology changes and LSA updates in real time. Provides event visualization and historical tracking via Topolograph or centralized logging through ELK.
- [IS-IS Watcher](https://github.com/Vadims06/isiswatcher) - Monitors IS-IS topology changes and PDU updates in real time. Provides event visualization and historical tracking via Topolograph or centralized logging through ELK.
- [pmacct](http://www.pmacct.net/) - Small set of multi-purpose passive network monitoring tools, including Netflow or IPFIX generation.
- [LibreNMS](https://www.librenms.org/) - Network monitoring system that supports automatic discovery, alerting, distributed polling and others.
- [NetHawk](https://github.com/Flowtriq/nethawk) - Real-time network traffic analysis TUI built in Go. Single binary, zero config, works over SSH. Features bandwidth monitoring, protocol breakdown, top talkers, and DDoS attack detection.
- [Observium](https://observium.org/) - Low-maintenance auto-discovering network monitoring platform.
- [Elastiflow](https://github.com/robcowart/elastiflow) - Netflow collector and reporting.
- [vFlow](https://github.com/EdgeCast/vflow) - High-performance, scalable and reliable IPFIX, sFlow and Netflow collector (written in pure Golang).
- [goFlow](https://github.com/cloudflare/goflow) - a NetFlow/IPFIX/sFlow collector in Go.
- [BGPAlerter](https://github.com/nttgin/BGPalerter) - Self-configuring BGP monitoring tool
- [xpresso](https://github.com/CiscoTestAutomation/xpresso) - the standard pyATS UI dashboard
- [NexusFlowMeter](https://github.com/Collgamer0008/NexusFlowMeter) - high-performance network flow analysis tool that converts packet capture (PCAP) files into comprehensive flow-based insights, includes various productibity features.
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) - Self-hosted HTTP/TCP availability and response-time monitoring with TLS certificate and domain expiry checks and status pages.
- [Smoking Pi](https://github.com/estcarisimo/smoking-pi) - Latency and packet loss monitoring for an internet connection, built on SmokePing. Runs ping, DNS, TCP, and HTTP probes from a Raspberry Pi or a Linux host, with the history in Grafana. 
- [sping](https://github.com/LambdaBytes/sping) - Cross-platform ICMP/TCP connectivity diagnostics with multi-target monitoring, gateway/WAN context, and structured JSON output.
## Security Monitoring
- [cPacket](https://www.cpacket.com) - Performance monitoring solutions that deliver real-time analysis and coverage (Commercial).
- [Proxmox Mail Gateway](https://www.proxmox.com/en/proxmox-mail-gateway) - Open-source email security solution helping you to protect your mail server against all email threats the moment they emerge.
- [FastNetMon](https://fastnetmon.com/) - DDoS detection tool (Open Source or Commercial).
- [Flowtriq](https://github.com/Flowtriq/flowtriq-pfsense-opnsense) - Commercial DDoS detection for pfSense, OPNsense, and VyOS routers via NetFlow export, with real-time alerting and automated mitigation.
- [PyREBox](https://github.com/Cisco-Talos/pyrebox) - Python scriptable Reverse Engineering Sandbox, a Virtual Machine instrumentation and inspection framework based on QEMU.
- [Canary](https://canary.tools/) - Honeypot solution (commercial).
- [CanaryTokens](https://canarytokens.org/generate) - Free honeytoken.
- [Malcolm](https://github.com/idaholab/Malcolm) - Malcolm is a powerful, easily deployable network traffic analysis tool suite for full packet capture artifacts (PCAP files) and Zeek logs.
- [Zeek](https://zeek.org/) - Zeek is an open source network security monitoring tool.
  - [zeek2es](https://github.com/corelight/zeek2es) - A Zeek log to Elastic/OpenSearch log converter.
- [iotaudit](https://github.com/emirmrkaljevic/iotaudit) - Local CLI that audits the smart home devices on your own network: who each one talks to, unencrypted traffic, open ports, default credentials and known CVEs, with an A to F grade and an HTML report.
- [DrKeithJones.com](https://drkeithjones.com) - Keith Jones' blog on cyber security and security monitoring.
- [wanguard-notify](https://github.com/Flowtriq/wanguard-notify) - Alert bridge for Andrisoft Wanguard that forwards DDoS attack notifications to Slack, Discord, PagerDuty, Telegram, Microsoft Teams, email, and webhooks.

## Network Inventory
- [infrahub](https://github.com/opsmill/infrahub) -  Infrahub is a graph-based data management platform with built-in version control, CI workflows, peer review, and API access. It’s purpose-built to power reliable infrastructure automation at scale.
- [nautobot](https://github.com/nautobot/nautobot) - Network Source of Truth & Network Automation Platform.
- [phpipam](https://phpipam.net/) - Open-source web IP address management application (IPAM).
- [nsot](https://github.com/dropbox/nsot) - Network Source of Truth is an open source IPAM and network inventory database.
- [netbox](https://github.com/digitalocean/netbox) - IP address management (IPAM) and data center infrastructure management (DCIM) tool.
- [ipfabric](https://ipfabric.io/product/network-mapping) - Network Topology Mapping & Visualization (Commercial).
- [drawthe.net](https://github.com/cidrblock/drawthe.net) - Draws network diagrams dynamically from a text file describing the placement, layout and icons.
- [TopoAI](https://www.topoai.cc/) - AI-assisted network topology diagram drafts from sanitized natural-language infrastructure scenarios for documentation and handoffs.

## Networking Labs

- [CML](https://www.cisco.com/site/us/en/learn/training-certifications/training/modeling-labs/index.html) - Cisco Modeling Labs is a network simulation tool with both free and paid versions. CML is the successor to VIRL. Community contributed content and resources are available via [cml-community](https://github.com/CiscoDevNet/cml-community).
- [Cisco DevNet Labs](https://developer.cisco.com/site/sandbox/) - Cisco's sandboxing environment.
- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) - Cisco's original (and in later years free) network simulation tool.
- [CloudMyLab](https://cloudmylab.com) - Managed hosted labs for GNS3, EVE-NG and Cisco Modeling Labs on cloud or bare-metal (commercial); official EVE-NG hosting partner.
- [containerlab](https://github.com/srl-labs/containerlab) - Container-based networking labs, though support has been added to integrate Virtual Machines (VMs).
- [CyberWebEyeOS](https://cyberwebeyeos.com/en/cli-lab/) - Online network CLI lab in the browser: task-based labs for 13 vendor families, checked against simulated device state.
- [dCloud](https://dcloud.cisco.com/) - Fully scripted, customizable environments available almost instantly in the cloud for free.
- [EVE-NG](https://www.eve-ng.net/) - The Emulated Virtual Environment For Network, Security and DevOps Professionals. There is a paid Professional Edition as well as a free [Community Edition](https://www.eve-ng.net/index.php/community/).
- [Hack the Route](https://hacktheroute.com/) - Browser-based networking labs on real Linux machines and links: addressing, switching and VLANs, OSPF, BGP, NAT, DNS, VPNs and firewalls with ip, tcpdump and nft, guided steps that check your work, and break/fix faults. Free and paid versions.
- [natted.cloud](https://natted.cloud) - Browser-based networking labs built on Linux network namespaces, with BIRD2 for OSPF/BGP and iptables for firewalling and NAT. Build a topology, trace a packet hop by hop, or run real `ping`, `traceroute` and `birdc` against it. Free, no install.
- [netlab](https://github.com/ipspace/netlab) - netlab is bringing infrastructure-as-code concepts to networking labs. You'll describe your high-level network topology and routing design in a YAML file, and the tools in this repository auto-define details.
- [PNETLab](https://github.com/pnetlab/pnetlab_main) - Introducing the most powerful tool to create, share and practice Networking Lab with multi-vendors.
- [zNetLaB](https://znetlab.com) - Browser-based network simulator with multi-vendor command lines (Cisco IOS/IOS-XE, NX-OS, IOS XR, Junos, Arista EOS) and 3000+ auto-checked guided labs from CCNA to CCIE level. Free tier, no install.

# Related resources
## DevNet Tools
- [Celery](http://www.celeryproject.org/) - Asynchronous task queue/job queue based on distributed message passing. It is focused on real-time operation, but supports scheduling as well.
- [Ajenti](https://ajenti.org/) - Manage a remote Linux box at any time using everyday tools like a web terminal, text editor, file manager and others.
- [ProxMox Virtualiation Platform](https://www.proxmox.com/en/proxmox-ve) - Open-source platform for enterprise virtualization that tightly integrates KVM hypervisor and LXC containers, software-defined storage and networking functionality on a single platform, and easily manages high availability clusters and disaster recovery tools with the built-in web management interface.
- [ops_tcpdump_handler](https://github.com/cerner/ops_tcpdump_handler) - Chef Cookbook to test network connectivity .
- [chromaterm](https://github.com/hSaria/ChromaTerm) - ChromaTerm is a Python module and script used for coloring the output to terminals.
- [telnetmyip.com](https://telnetmyip.com/) - Simple service that returns your source IP information in a json format.
- [icanhaztraceroute.com](https://icanhaztraceroute.com/) - Simple service that returns a traceroute back to your source IP.
- [Who is my ISP?](https://www.whoismyisp.org) - Simple service that shows the ISP of an IP.
- [IPWho](https://www.ipwho.org) - IP geolocation API providing IPv4 and IPv6 location, ASN and ISP information, with a free plan.
- [NsLookup.io](https://www.nslookup.io) - Simple service that shows all DNS records for a domain name.
- [Topolograph](https://topolograph.com/) - Network visualization and analytics platform that reconstructs OSPF and IS-IS topologies from LSDB data. Supports offline analysis, topology comparison, what-if scenarios and historical event tracking.
- [net-benchmark](https://github.com/net-benchmark/net-benchmark) - DNS/HTTP/SSL benchmarking and diagnostics CLI.
- [netshoot](https://github.com/nicolaka/netshoot) - a Docker + Kubernetes network trouble-shooting swiss-army container.
- [netshoot](https://github.com/nicolaka/netshoot) - a Docker + Kubernetes network trouble-shooting swiss-army container.
- [DNSlookup](https://dnslookup.pro/) - Easy DNS lookup Tools
- [What is my isp](https://whois-myisp.com/) -  tool to find ISP name
- [iptoolspro.com](https://iptoolspro.com) - Free browser-based network tools: IP lookup, DNS lookup, port checker, traceroute, MAC address lookup, VPN leak test, IP blacklist check, and more.
- [MoonProxy](https://github.com/MoonProxyHQ/moonproxy-desktop) - Open-source cross-platform GUI desktop client for FRP (fast reverse proxy), enabling NAT traversal without touching the command line.
- [prt](https://github.com/rekurt/prt) - Terminal UI for inspecting network connections and identifying the processes using local ports on macOS and Linux.
- [Obelinf Toolkit](https://obelinf.com/toolkit/) - Free browser-based network toolkit with IP and subnet calculators, VLAN planning, device naming conventions, checklists, and reference tables.
- [Valla DNS](https://valladns.com) - Free, no-signup browser-based DNS, WHOIS, propagation, SSL and email-health (SPF/DKIM/DMARC/MX) checker with a global propagation map.

## DevNet Monitoring
- [netdata](https://github.com/firehol/netdata) - Distributed real-time performance and health monitoring.
- [Grafana](https://grafana.com/) - Open source software for time series analytics.
- [monit](https://mmonit.com/monit/) -Small Open Source utility for managing and monitoring Unix systems. Monit conducts automatic maintnance and repair and can execute meaningful causal actions in error situations.
- [Prometheus](https://prometheus.io/) - Open-source systems monitoring and alerting toolkit originally built at SoundCloud.
- [sensu](https://sensuapp.org/) - Monitor servers, services, application health, and business KPIs. Collect and analyze custom metrics. Get notified about failures before your users do. Give your business the competitive advantage it deserves. (Open Source or Commercial).
- ELK Stack
  - [Elasticsearch](https://github.com/elastic/elasticsearch) - Open Source, Distributed, RESTful Search Engine.
  - [LogStash](https://github.com/elastic/logstash) - Transport and process your logs, events, or other data.
  - [Kibana](https://github.com/elastic/kibana) - Analytics and search dashboard for Elasticsearch.
- [Graylog](https://www.graylog.org/) - Parse and enrich logs, wire data, and event data from any data source (Commercial, Free for less than 5GB/day).
- [SolidPing](https://github.com/fclairamb/solidping) - Self-hosted uptime monitoring with ICMP, TCP, UDP, DNS, NTP, TLS certificate and SNMP (v1/v2c/v3, OID value) checks. Private agents probe hosts inside a LAN and connect out to the server over WebSocket.

## DevNet Knowledgebase
- [ITGlue](https://www.itglue.com/) - IT focused documentation solution (Commercial).

## DevNet Inventory
- [Snipe IT](https://snipeitapp.com/) - Open Source Asset Management tool.

## Knowledge Resources
- [Packet Pushers Podcast](https://packetpushers.net/) - Podcast about data networking by network architects. Deeply technical & unabashedly nerdy.
- [Risky Business Podcast](https://risky.biz/) - Features news and in-depth commentary from security industry luminaries.
- [Software Gone Wild Podcast](https://www.ipspace.net/Podcast/Software_Gone_Wild/) - Software Gone Wild is focusing on architectures, solutions and technologies that real networking engineers use in production networks.
- [Cisco DevNet Basics](https://developer.cisco.com/video/net-prog-basics) - Learn network programmability basics.
- [Cisco Tools](https://www.cisco.com/c/en/us/support/web/tools-catalog.html) - List of Cisco tools maintained by Cisco.
- [Juniper Day One Books](https://www.juniper.net/documentation/jnbooks/us/en/day-one-books) - Day One Books cover networking technologies using step-by-step instructions and practical examples written by working engineers
- [Network Lab Pro Edition](https://chaithu-lets-code.github.io/SubnetPro) - Network reference and utilities



- [Subnet Calculator](https://afrozahmad.com/subnet-calculator/) - Free IPv4 and IPv6 subnet calculator with VLSM splitting, wildcard mask and binary view.
