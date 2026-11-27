# BaSingSe SOC

A home security operations lab I built to practise the whole loop: collect the logs, watch the hosts, attack my own machines, write the detection, prove it fires, and write down what it misses.

It runs on a $180 used mini PC with a firewall, a SIEM, host monitoring and a local AI assistant that can query the logs, all as VMs. The attack lab runs on my desktop.

*Status: November 2026. My detailed build notes and configs are in a private repo. This page is the summary.*

---

## At a glance

| | |
|-|-|
| **Hypervisor** | Lenovo ThinkCentre M920q (i7-8700T, 32 GB, 1 TB NVMe) running **Proxmox VE 9.2** |
| **Firewall** | **OPNsense 26.7** as a VM. Every lab connection to the internet goes through it and is logged |
| **SIEM** | **Graylog 7.2** as a VM, on 24/7 |
| **Monitoring** | **Checkmk 2.5** as a VM, watching 7 hosts |
| **AI assistant** | **Hermes Agent** ("Iroh") as a VM. It queries Graylog read-only, using a model that runs locally on my desktop's GPU |
| **Attack lab** | Hyper-V on my desktop: a Windows Server 2022 domain controller, a Windows 11 target, Kali |
| **First detection** | Password guessing against RDP (MITRE ATT&CK T1110). Three detections, each tested **2 of 2** |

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

**About 90% of the raw firewall log was noise:** blocked multicast and broadcast chatter from the house network. A four-stage pipeline splits each firewall line into fields (action, interface, zone, addresses, ports) and drops the noise, which kept the real blocked traffic visible and the disk small.

<img width="2482" height="1185" alt="16 So much noise from WAN" src="https://github.com/user-attachments/assets/99a6f9e9-c0f9-4229-a567-f4a3531e395b" />

<img width="2513" height="1130" alt="17 Greylog pipeline stages" src="https://github.com/user-attachments/assets/dcdb9494-1c54-4f5c-8262-97bbc1e7049e" />

<img width="2532" height="847" alt="18 First graylog agents up and running" src="https://github.com/user-attachments/assets/4903e6a6-4402-4aac-9402-222072d51adf" />

## 5. Checkmk and backups

- **Checkmk Community 2.5** watches **7 hosts**: Proxmox through a read-only API user, OPNsense over SNMPv3 (MON only, Checkmk only), and agents on the Graylog, Checkmk and Iroh VMs, my desktop and my Linux mini server.
- **Proxmox backups run nightly in two jobs:** one for the firewall and Graylog, one for Checkmk and Iroh. They're on the same disk for now, so they protect against my mistakes, not against the disk failing. An off-box copy is on the roadmap.

<img width="2546" height="1073" alt="19 all 7 hosts are up and running on checkmk" src="https://github.com/user-attachments/assets/301c2815-34c7-4ac9-8554-ae4d3f018ac3" />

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

I honestly vibe coded the console. It keeps it personal for me, and it isn't exposed to the internet: it's only reachable from two machines on my home network.

<img width="2524" height="1160" alt="23 Pausing hermes test" src="https://github.com/user-attachments/assets/d9ff1dbd-7b15-4ed3-aaf3-495a97804252" />

## 7. First detection: password guessing against RDP (T1110)

Kali brute-forces and sprays RDP on the Windows 11 target. Graylog has to say who attacked, which account, which machine, and whether the attacker got in.

| | Detection | Logic |
|-|-|-|
| **A** | Brute force (T1110.001) | 10 or more failed logons for one account from one source in 10 minutes |
| **B** | Password spray (T1110.003) | One source failing against 5 or more different accounts in 20 minutes |
| **C** | Follow-up | A successful network or RDP logon to the target from any source not on a baseline allowlist |

Before building anything, I wrote down what I expected each attack to leave behind, and tested each prediction.

### Getting the evidence first

- **Default Windows audit policy hid half the evidence.** Out of the box, neither the DC nor the target logged failed NTLM or Kerberos checks. I turned failure auditing on, on both.
- **The first failed logon from Kali** confirmed my first two predictions: logon type 3 (not 10), and the source IP and workstation name present on the event.

<img width="1377" height="873" alt="24 Turning on failed logins audits on dc and did the same with win target" src="https://github.com/user-attachments/assets/da9d7960-b6b4-4faa-ae82-f71d62856147" />

<img width="2527" height="1181" alt="25 used xfreerdp3 to send a failed signin attempt to windows target" src="https://github.com/user-attachments/assets/a0a4a76e-f64c-4356-b6d4-3d7f0f165546" />

### Building the detection

Each detection is a scheduled Graylog event definition, grouped by attacker IP, account and target host, so the alert says who, against whom, and where.

<img width="1898" height="903" alt="26 Event definition summery" src="https://github.com/user-attachments/assets/78e35989-e520-4f00-9636-f047b1190a45" />

### Running the attacks

Hydra against a local account, nxc against a domain account, and an nxc spray across seven names. The real password was the last entry on each list, so detection C gets a success to catch. (Passwords are blacked out; both accounts were rotated after the runs.)

<img width="1492" height="598" alt="27 ran a lil brute force test to see the logs in graylog" src="https://github.com/user-attachments/assets/aa6cb75d-d814-4185-b871-5c6f747d2537" />

<img width="1351" height="502" alt="28 Sent a brute force attack in call to my target pc using nxc" src="https://github.com/user-attachments/assets/e0f209d2-207e-4a38-9e0c-315e54a81795" />

### Results

Every test ran on two separate days (two passes).

| Test | Expected | Result |
|-|-|-|
| Brute force, local account (Hydra) | A, then C on the success | **A 2 of 2**, **C 1 of 1** |
| Brute force, domain account (nxc) | A, then C on the success | **2 of 2** |
| Password spray, 7 names (nxc) | B | **B 2 of 2** |
| B during the brute-force runs | silent | silent |
| Baseline, normal activity | all silent | highest failed-logon group was 3, well under 10 |
| Account lockout | none (lab has no lockout policy) | none |

- **Time to alert:** A from 46 s to about 4.5 minutes, B from about 2.5 to 9 minutes, C within one 5-minute cycle. The spread comes from where the attack lands in each alert's schedule.
- **119 failed logons** across both passes, all from Kali. The dashboard counts matched my run log exactly.
- **88% "wrong password", 12% "no such user"**, which is what you'd expect from a focused attack plus a spray of made-up names.
- **Threshold edges** (9 failures stays silent, 10 fires) are confirmed from the alert configuration. My test runs for those overlapped, so I don't count them as tested.

<img width="2545" height="1136" alt="29 Brute force detected" src="https://github.com/user-attachments/assets/2e7808fc-0381-4051-a96f-c538000f10a2" />

<img width="2531" height="1018" alt="30 Brute force alerts in graylog" src="https://github.com/user-attachments/assets/e72d83fb-276a-471b-968a-92b637c42700" />

<img width="2550" height="1243" alt="31 Created a mini widget dashboard page" src="https://github.com/user-attachments/assets/5ae72cc8-85cc-4a96-9925-f0e243b41fa9" />

### What I found along the way

- **Failed RDP logons are logon type 3, not type 10.** With Network Level Authentication the password is checked before a desktop session exists. Rules that filter on type 10 miss these attacks.
- **Log shipping lag decides how an alert must be scheduled.** Events arrived ~1–15 s late on a warm VM and ~70 s late right after boot. Each alert searches a window twice as long as its interval, so nothing falls between checks. The cost is that each attack raises two events.
- **Windows writes the username exactly as the attacker typed it.** `JDOE` and `jdoe` count as different accounts, which splits a brute-force count. The fix is to lower-case usernames in the pipeline (not built yet).
- **Tools leave their own noise.** nxc added a failed logon as `user` on every run, so I count attempts from the logs, not the wordlist.
- **4625 on the target beats 4776 on the DC as the main signal.** 4625 carries the source IP. For these attempts the DC's 4776 had an empty workstation field.

### What these detections don't cover

- Slow guessing that stays under the threshold.
- One account attacked from many changing sources.
- **Password guessing over Kerberos**, which writes events on the DC and no failed logon on the target. This is the biggest gap.
- Any machine that isn't shipping logs. Nothing alerts yet when a source goes quiet.

## 8. In progress: Checkmk → Graylog

Checkmk sees host and agent problems, but Graylog and Iroh can't see Checkmk yet. Next:

1. Send Checkmk state changes into Graylog, plus one detection: an agent going quiet while its host is still up.
2. Ship Checkmk's audit log into Graylog.
3. Let Iroh read Checkmk directly, read-only.

## Roadmap

1. Checkmk → Graylog (above).
2. Second detection: Kerberos password guessing on the domain controller.
3. Alert when a log source stops sending.
4. TLS on Graylog, Checkmk and the console; off-box backups.

## Lessons learned

- **Check the hardware before committing to a plan.** Reading the laptop's memory layout changed the whole design.
- **Build beside the old system, not on top of it.** The old firewall was one cable away until the new one proved itself.
- **Prove which layer blocked it.** A failed ping is not evidence. A hit on a named firewall rule is.
- **A firewall rule does nothing until you click Apply.** Learned twice.
- **Predict the evidence before running the test.** A wrong prediction is a finding. With no prediction, it's just a demo.
- **Baseline before choosing a threshold.** The allowlist and thresholds came from what normal days looked like.
- **Read the config back before saving it.** Two look-alike field names would have made an alert that never fires.
- **Silence only counts after the alert has run over the attack.** An empty alerts page five seconds after an attack proves nothing.

## Stack

Proxmox VE 9.2 · OPNsense 26.7 · Graylog 7.2 (Data Node, MongoDB, Docker on Ubuntu) · Graylog Sidecar + Winlogbeat · Filebeat · Checkmk 2.5 · Hermes Agent + Ollama · Windows Server 2022 · Windows 11 · Kali Linux · Hyper-V · Netgear GS108

---

More of my work: [github.com/yossefhabib](https://github.com/yossefhabib) · [JuiceBot](https://github.com/yossefhabib/JuiceBot-AI)
