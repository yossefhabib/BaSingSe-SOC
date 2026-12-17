# BaSingSe SOC
 
A home security operations lab I built to practise the whole loop: collect the logs, watch the hosts, attack my own machines, and detect it.
 
It runs on a $180 used mini PC with a firewall, a SIEM, host monitoring and a local AI assistant that can query the logs, all as VMs. The attack lab runs on my desktop.
 
*Status: December 2026. This repo is the build. The detections I test on it are in **[BaSingSe-Detections](https://github.com/yossefhabib/BaSingSe-Detections)**. My detailed build notes and configs are in a private repo.*
 
---
#### Local AI SOC Chat
  
<img width="1916" height="903" alt="25 Iroh console chat" src="https://github.com/user-attachments/assets/84ebcf6b-3b6d-4542-9485-2d70327bbb78" />
 
 
▶ **[Watch the chat demo on YouTube](https://youtu.be/lIxy6WSstRA)**
 
#### Dashboard
  
<img width="1892" height="908" alt="26 Iroh console dashboard" src="https://github.com/user-attachments/assets/8024c765-aca9-466b-8437-a26c6f80251d" />
 
▶ **[Watch the dashboard demo on YouTube](https://youtu.be/-fkYrk66xiY)**
 
#### Lab map: My favorite part 
  
<img width="2553" height="1222" alt="27 Iroh lab map" src="https://github.com/user-attachments/assets/6af55656-e130-48f7-92f8-de35de3938ab" />
 
▶ **[Watch the lab map demo on YouTube](https://youtu.be/6ZnImictXFs)**
 
## At a glance
 
| | |
|-|-|
| **Hypervisor** | Lenovo ThinkCentre M920q (i7-8700T, 32 GB, 1 TB NVMe) running **Proxmox VE 9.2** |
| **Firewall** | **OPNsense 26.7** as a VM. Every lab connection to the internet goes through it and is logged |
| **SIEM** | **Graylog 7.2** as a VM, on 24/7 |
| **Monitoring** | **Checkmk 2.5** as a VM, watching 7 hosts. Its alert history and audit log go into Graylog |
| **AI assistant** | **Hermes Agent** ("Iroh") as a VM. It queries Graylog read-only, using a model that runs locally on my desktop's GPU |
| **Attack lab** | Hyper-V on my desktop: a Windows Server 2022 domain controller, a Windows 11 target, Kali |
| **Detections** | In their own repo: **[BaSingSe-Detections](https://github.com/yossefhabib/BaSingSe-Detections)** |
 
```mermaid
flowchart LR
    HOUSE[House network<br/>10.0.0.0/24]
    subgraph PVE[BaSingSe: Proxmox VE on the M920q]
        FW[OPNsense<br/>firewall]
        GL[Graylog<br/>SIEM]
        CMK[Checkmk<br/>monitoring]
        IROH[Iroh<br/>Hermes Agent]
    end
    subgraph DESK[JuiceBox: Hyper-V on my desktop]
        DC[Domain controller]
        WIN[Windows 11 target]
        KALI[Kali]
    end
    SW[Netgear GS108]
    HOUSE --- FW
    FW --- SW --- DESK
    FW -- firewall logs --> GL
    DC -- Windows logs --> GL
    WIN -- Windows logs --> GL
    CMK -- alert history + audit log --> GL
    KALI -. attacks on an isolated network .-> WIN
    CMK -. watches .-> FW
    CMK -. watches .-> GL
    IROH -- read-only queries --> GL
```
 
---
 
## 1. The first plan, and why I changed it
 
The first firewall was **FREEZE**, an old Lenovo Legion gaming laptop running OPNsense on bare metal. It kept the lab VMs' internet traffic off the house network, behind a Netgear GS108 switch and a USB network adapter.
 
<img width="4284" height="5712" alt="1 FREEZE and the lab network gear" src="https://github.com/user-attachments/assets/8e9a2431-7181-4059-8164-da11fb51dd69" />
 
<img width="4284" height="5712" alt="2 FREEZE OPNsense console" src="https://github.com/user-attachments/assets/8af9c1c5-6064-474e-a1f3-0adaa912333b" />
 
### Making the lab cable
 
I crimped the cable between FREEZE and the switch myself: cut the jacket back, untwist and order the pairs, push the head on and crimp it, then check every wire on a tester. This was the first time I've ever done this and it took A LOT of failed attempts.
 
<img width="3024" height="4032" alt="3 learning to cut and order wires" src="https://github.com/user-attachments/assets/a5f07094-e6f8-4795-99e5-dbf4d5470a6f" />
 
<img width="4284" height="5712" alt="4 added the ethernet head on" src="https://github.com/user-attachments/assets/7822350f-6070-4c67-91f5-da161842fad2" />
 
<img width="4284" height="5712" alt="5 testing ethernet" src="https://github.com/user-attachments/assets/5c3586c0-f4f6-4ee0-9190-f7acbd64138c" />
 
### Proving the wall worked
 
A failed ping isn't proof, so I checked the firewall's own log. Every ping from the lab to the house hit the named rule `Block Lab to home`.
 
<img width="1277" height="825" alt="6 blocked ping logs" src="https://github.com/user-attachments/assets/27aaea14-da4e-418c-bb9a-fd88d43ca35a" />
 
### Why FREEZE didn't last
 
- **The USB NIC kept disconnecting and reconnecting under FreeBSD.** The default driver made the adapter drop off in a loop. Switching it to a different USB mode at early boot fixed it.
- **The laptop couldn't grow into a SIEM host.** Before I committed to running everything on it, I checked the memory: both slots were already full at 16 GB, and it had lid-switch and old-battery workarounds to run 24/7. A SIEM has to be on all the time, and Graylog's search backend wants memory.
 
So I replanned around a dedicated box. FREEZE stayed untouched as the rollback until the new firewall had proved itself, and then I retired it.
 
## 2. The hardware
 
- **ThinkCentre M920q, bought it used for $180.** It was listed as a 16 GB but when I plugged it in and checked, it had 32 GB! A very pleasant surprise however the storage went the other way: listed at 512 GB, it arrived with 256 GB which in my situation wasn't that big a deal since it wasn't getting swapped either way.
- **Proxmox VE 9.2** instead of Ubuntu + KVM: same hypervisor underneath, but adding a guest takes minutes in the web UI, and snapshots and scheduled backups are built in.
- **The USB NIC from FREEZE moved over.** I planned a PCIe riser and a dual-port Intel card. On Linux the same USB adapter has been stable, so I didn't buy them.
 
All four VMs on the one box: the firewall, Graylog, Checkmk and Iroh.
 
<img width="1813" height="951" alt="24 Proxmox VM list" src="https://github.com/user-attachments/assets/f11c48ae-5975-408b-a3c0-187740e0c2cc" />
 
### The NVMe upgrade
 
The M920q arrived with a 256 GB drive. I raw-cloned the boot drive onto a **1 TB Samsung 990 PRO** in a USB docking station, then swapped it in. I kept the old drive as a rollback.
 
<img width="1280" height="960" alt="7 cloning the drive onto the new ssd with a docking station" src="https://github.com/user-attachments/assets/40ac057e-d4e3-4dc4-a96e-abdb0c9c574c" />
 
<img width="4284" height="5712" alt="8 Upgraded basingses storage" src="https://github.com/user-attachments/assets/28709c50-bd8c-4e71-8301-f1d5153c15a9" />
 
<img width="1280" height="842" alt="9 Proxmox installer" src="https://github.com/user-attachments/assets/4d5a6c7a-affe-4f37-9a25-15b4230393d7" />
 
### How the Netgear GS108 splits the traffic
 
The switch is unmanaged and carries only lab traffic. The house never touches it.
 
| Traffic | Path | Touches the GS108? |
|-|-|-|
| House devices, my desktop itself | ISP gateway, house network | No |
| Lab VMs going to the internet | Lab VM → desktop's second USB NIC → **GS108** → BaSingSe's USB NIC → OPNsense LAN → out | **Yes** |
| Attacks (Kali → Windows target) | A Hyper-V internal switch inside my desktop | No, never leaves the desktop |
| Management (Proxmox, Graylog, Checkmk, Iroh) | A bridge inside BaSingSe with no physical port | No |
 
My desktop has no address on the lab side of the switch, so the lab VMs can reach the internet without being able to reach the desktop.
 
## 3. The firewall and the lockdown
 
Four networks, all private ranges:
 
| Network | Range | What's on it |
|-|-|-|
| House | 10.0.0.0/24 | Home devices; the firewall's WAN side |
| Lab external | 10.20.0.0/24 | The lab VMs' route to the internet, **blocked from the house** |
| MON (management) | 10.40.0.0/24 | Proxmox, Graylog, Checkmk, Iroh. Exists only inside BaSingSe |
| Lab internal | 192.168.100.0/24 | VM-to-VM and all attack traffic |
 
The rules I care most about:
 
- **The hypervisor has no IP on the house or lab networks.** It lives only on MON.
- **All admin access goes through logged port forwards** on the firewall, and only from two named machines on my home network.
- **MON can't reach the house or the lab**, except for two passes, each with a logged rule of its own: Checkmk to its agents, and Iroh to the local model.
- **The lab can't reach any of it.** From Kali, the firewall GUI, Proxmox and everything on MON time out.
 
### The rule I forgot to apply
 
I wrote the new MON rules, pinged the firewall from the hypervisor, and got nothing. The rules were right. I just hadn't clicked **Apply**. In OPNsense a rule does nothing until you do.
 
<img width="773" height="297" alt="10 Failed, didnt go through after setting up the rules" src="https://github.com/user-attachments/assets/6895c1cf-4ed6-4100-97d6-6f250fbef987" />
 
<img width="680" height="258" alt="11 Opp forgot to apply the rules, all good now" src="https://github.com/user-attachments/assets/9214cc93-076c-4c42-8d03-2188dde7675c" />
 
### Admin access and MON rules
 
Every admin path is a Destination NAT forward on the firewall's WAN address, limited to named source machines and logged.
 
<img width="1610" height="655" alt="12 Destination NAT list" src="https://github.com/user-attachments/assets/81d1c50c-ceba-4958-b772-02033570a64b" />
 
<img width="1658" height="655" alt="13 Updated the firewall rules" src="https://github.com/user-attachments/assets/d2fccabe-be95-46c7-b5a0-527d582dbffa" />
 
### Testing it from the attacker's side
 
From Kali, the firewall GUI, the hypervisor and MON all time out, while the internet and DNS still work. A port scan of Graylog's ingest and API ports comes back `filtered`: only the two Windows lab VMs may ship logs to it.
 
<img width="1290" height="739" alt="14 Making sure that kali cant reach opnsense now" src="https://github.com/user-attachments/assets/21377c6c-085f-435e-ba90-8f414b24c296" />
 
<img width="1460" height="1031" alt="15 Nmap port check firwall" src="https://github.com/user-attachments/assets/12bfb23a-5c1d-4e8f-8aa0-ce42f17f498b" />
 
## 4. Graylog: logs from everywhere
 
Graylog runs in its own VM (Graylog, Data Node and MongoDB in Docker on Ubuntu), with a separate 100 GB data disk.
 
| Stream | Source | How it arrives |
|-|-|-|
| OPNsense Firewall | Every firewall decision | Syslog, split into fields by a Graylog pipeline |
| Windows Events | The DC and the Windows 11 target | Winlogbeat, managed centrally with Graylog Sidecar |
| JuiceBox Host | My desktop (Security and System logs) | Sidecar + Winlogbeat |
| MiniJuiceBox | My Linux mini server | Filebeat |
| Checkmk | Checkmk's alert history and audit log | Filebeat on the Checkmk VM, split into fields by a Graylog pipeline |
 
**About 90% of the raw firewall log was noise:** blocked multicast and broadcast chatter from the house network. A four-stage pipeline splits each firewall line into fields (action, interface, zone, addresses, ports) and drops the noise, which kept the real blocked traffic visible and the disk small.
 
<img width="2482" height="1185" alt="16 So much noise from WAN" src="https://github.com/user-attachments/assets/99a6f9e9-c0f9-4229-a567-f4a3531e395b" />
 
<img width="2513" height="1130" alt="17 Greylog pipeline stages" src="https://github.com/user-attachments/assets/dcdb9494-1c54-4f5c-8262-97bbc1e7049e" />
 
<img width="2532" height="847" alt="18 First graylog agents up and running" src="https://github.com/user-attachments/assets/4903e6a6-4402-4aac-9402-222072d51adf" />
 
## 5. Checkmk and backups
 
- **Checkmk Community 2.5** watches **7 hosts**: Proxmox through a read-only API user, OPNsense over SNMPv3 (MON only, Checkmk only), and agents on the Graylog, Checkmk and Iroh VMs, my desktop and my Linux mini server.
- **Proxmox backups run nightly in two jobs:** one for the firewall and Graylog, one for Checkmk and Iroh. They're on the same disk for now, so they protect against my mistakes, not against the disk failing. An off-box copy is on the roadmap.
 
<img width="2546" height="1073" alt="19 all 7 hosts are up and running on checkmk" src="https://github.com/user-attachments/assets/301c2815-34c7-4ac9-8554-ae4d3f018ac3" />
 
### Checkmk's history in Graylog
 
Checkmk knows when a host or an agent goes down; Graylog didn't. Now **Filebeat on the Checkmk VM ships Checkmk's alert history and its audit log** (who changed what in the monitoring) into Graylog, where a pipeline splits each line into fields: host, service, state, hard or soft, and the check's output.
 
- **Small:** about 11 MB a month.
- **Noisy where it matters:** 71% of the lines came from two flapping checks on one host (a CPU temperature threshold and a Docker network interface). Every query on this stream filters them out until I fix the checks.
- **Proved, not assumed:** I checked that a day's log rotation didn't lose or double any lines, and that Filebeat comes back on its own after a reboot.
 
## 6. Iroh: a local AI assistant for the SIEM
 
Iroh is **Hermes Agent** in its own VM, connected to **Graylog's built-in MCP server** through a read-only account. I can ask it plain questions ("how many failed logons in the last day, and from where?") from a terminal or a small web console with quick reports.
 
- **The model runs on my own GPU** (a 12 GB card, through Ollama). Logs never leave the house.
- **Read-only by design:** a Graylog Reader role, Hermes's other tools switched off, and nothing scheduled or unattended.
- **It has a Pause button.** The same GPU makes the daily cybersecurity news videos for **[JuiceBot](https://github.com/yossefhabib/JuiceBot-AI)**, my automated YouTube Shorts pipeline. Iroh has to step aside every morning so the video run gets the GPU.
- **What I learned:** Hermes needs at least a 64K-token context, which ruled out the bigger models on a 12 GB card. Out of two that fit, `gemma4` won a bake-off. And a local model will give a confident wrong answer (it once "worked out" an uptime from data that has no uptime in it). So I check anything it tells me against Graylog.
 
### Getting Hermes to talk to Graylog
 
It didn't connect on the first try. First Graylog answered `403 Not authorized`: the read-only account also needed Graylog's MCP access role. Then Hermes asked for a newer MCP protocol version than Graylog 7.2 speaks. Pinning the protocol header to the version Graylog accepts fixed it, and all 12 Graylog tools showed up.
 
<img width="1488" height="539" alt="20 Fuck hermes wont speak to the graylog mcp" src="https://github.com/user-attachments/assets/ac443bed-8298-4522-a5d6-d1fff78b80a0" />
 
<img width="1485" height="732" alt="21 FINALLY the hermes can speak to the graylog mcp" src="https://github.com/user-attachments/assets/f11fae6a-00bd-492e-90db-cf0b9c7b69f2" />
 
<img width="1368" height="786" alt="22 first hermes tool call" src="https://github.com/user-attachments/assets/8109a0ce-7823-4e11-9b34-ecabc350c3f4" />
 
### The console
 
I honestly vibe coded the console. It keeps it personal for me, and it isn't exposed to the internet: it's only reachable from two machines on my home network. Here is the V1 of the console: 

<img width="2524" height="1160" alt="23 Pausing hermes test" src="https://github.com/user-attachments/assets/d9ff1dbd-7b15-4ed3-aaf3-495a97804252" />
 
I ended up tweaking it a lot more and it grew into three tabs. This is v7. I have each tab with a short demo video.
 
#### Chat
 
Ask Iroh in plain words, or start from a quick report: a morning brief, a pre-flight check before a test session, firewall blocks, failed logons. The Pause button hands the GPU back to the morning video run.
 
<img width="1916" height="903" alt="25 Iroh console chat" src="https://github.com/user-attachments/assets/84ebcf6b-3b6d-4542-9485-2d70327bbb78" />
 
 
▶ **[Watch the chat demo on YouTube](https://youtu.be/lIxy6WSstRA)**
 
#### Dashboard
 
Every monitored device with its live Checkmk state, and a panel per device with its checks and CPU and memory history. Checkmk is read through a read-only user, and the check text is cleaned before it reaches the browser: no MAC addresses or account IDs, and no log text at all.
 
<img width="1892" height="908" alt="26 Iroh console dashboard" src="https://github.com/user-attachments/assets/8024c765-aca9-466b-8437-a26c6f80251d" />
 
▶ **[Watch the dashboard demo on YouTube](https://youtu.be/-fkYrk66xiY)**
 
#### Lab map
 
This is my favorite part. The whole lab drawn as one picture: hosts, networks, which log source feeds which stream, backups, and recent alerts. A coverage mode shows which parts of the lab have a detection and which don't. It reads Graylog and Proxmox with read-only keys of its own.
 
<img width="2553" height="1222" alt="27 Iroh lab map" src="https://github.com/user-attachments/assets/6af55656-e130-48f7-92f8-de35de3938ab" />
 
▶ **[Watch the lab map demo on YouTube](https://youtu.be/6ZnImictXFs)**
 
**What the console taught me:**
 
- **A test bench is only as good as its fakes.** Graylog's API returns times without a time zone (they're UTC). My fake returned proper ones, so the bench passed. A read-only check against the real API caught it before I deployed.
- **And the fakes have to match the same way, too.** Graylog matches keyword fields on the whole value: searching `ALERT` finds nothing where the field says `SERVICE ALERT`. My fake matched loosely, so one feed on the Lab map passed every test and is empty in real use (fix planned). Now every query gets run once against real data.
 
## 7. Detections
 
The detection work lives in its own repo: **[BaSingSe-Detections](https://github.com/yossefhabib/BaSingSe-Detections)**.
 
The first one is password guessing against RDP (MITRE ATT&CK T1110): three Graylog alerts for brute force, password spray and a successful logon from an unexpected source, each fired on two separate test days. Next is an alert for a monitoring agent being switched off while its host stays up, built on the Checkmk stream above.
 
## Roadmap
 
1. Let Iroh read Checkmk directly, read-only (today it can search Checkmk's history in Graylog).
2. Fix the two noisy Checkmk checks.
3. TLS on Graylog, Checkmk and the console; off-box backups.
4. Put my Linux mini server behind the lab firewall too.
 
## Lessons learned
 
- **Know the bigger picture before committing to a plan** After setting up OPNsense on my laptop I realized I wanted to do a lot more and the laptop wouldn't be the best option. So REBUILD! 
- **Where there's a will, there's a way** Instead of using my old laptop or buying a new piece for a separate firewall box I was able to route the Prox traffic through its own VM 🤯.
- **Prove which layer blocked it.** A failed ping is not evidence. A hit on a named firewall rule is.
- **A firewall rule does nothing until you click Apply.** Learned twice 🙃.
- **Test against the real thing, not only a mock.** Both console bugs passed a test bench and failed on real data.
 
## Stack
 
Proxmox VE 9.2 · OPNsense 26.7 · Graylog 7.2 (Data Node, MongoDB, Docker on Ubuntu) · Graylog Sidecar + Winlogbeat · Filebeat · Checkmk 2.5 · Hermes Agent + Ollama · Windows Server 2022 · Windows 11 · Kali Linux · Hyper-V · Netgear GS108
 
---
 
More of my work: [BaSingSe-Detections](https://github.com/yossefhabib/BaSingSe-Detections) · [github.com/yossefhabib](https://github.com/yossefhabib) · [JuiceBot](https://github.com/yossefhabib/JuiceBot-AI)
