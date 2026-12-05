# AD Lab Part 1: Domain, Workstation, and Telemetry

**Status:** Done (Dec 2026) · **Next:** attack and detect against the domain

I already finished a Metasploitable 3 attack-and-detect lab. The next step was Active Directory, since that's what most real company networks run on. Before I can attack a domain and practice detecting it, the domain has to exist, a workstation has to be joined to it, and both machines have to send useful logs to my SIEM. This writeup covers that build, including the parts that broke.

---

## What I built

| Host | Role | OS | IP |
|---|---|---|---|
| `fw01` | Firewall / gateway, Suricata IDS | OPNsense | 192.168.100.1 (labnet), 192.168.10.1 (attacker net) |
| `DC01` | Domain controller + DNS for `corp.bluelab.internal` | Windows Server 2022 (eval) | 192.168.100.10 |
| `WS01` | Domain-joined workstation | Windows 11 Education | 192.168.100.40 |
| `wazuh-server` | SIEM / HIDS | Wazuh 4.14.6 (OVA) | 192.168.100.20 |
| `lab-kali` | Attacker | Kali Linux | 192.168.10.102 |

Everything runs on a two-node Proxmox cluster (two HP EliteDesk 705 G5 minis). The lab network, `labnet`, is a Proxmox SDN VXLAN VNet that spans both nodes, so VMs on either node share the same 192.168.100.0/24 subnet. Kali sits on its own network, and OPNsense controls what can cross between the two.

```mermaid
flowchart LR
    subgraph attacker["Attacker net 192.168.10.0/24 (pve02)"]
        KALI[lab-kali<br/>.10.102]
    end
    FW[fw01 OPNsense<br/>.10.1 / .100.1<br/>Suricata]
    subgraph labnet["labnet VXLAN 192.168.100.0/24 (spans pve + pve02)"]
        DC[DC01<br/>.100.10<br/>AD DS + DNS]
        WS[WS01<br/>.100.40<br/>Win 11]
        WZ[wazuh-server<br/>.100.20]
        MS3[Metasploitable 3<br/>.100.30]
    end
    KALI --- FW --- labnet
    DC -. Sysmon + Security logs .-> WZ
    WS -. Sysmon + Security logs .-> WZ
    FW -. syslog / Suricata .-> WZ
```

<!-- TODO: screenshot of the Proxmox cluster view showing VMs 200, 210, 220 on pve02 -->

---

## 1. The domain controller

<!-- TODO: double-check this section against what I actually did in November -->

DC01 is Windows Server 2022 (evaluation) on pve02:

1. Static IP 192.168.100.10, gateway 192.168.100.1, DNS pointed at itself.
2. Installed the **AD DS** role and promoted the server to a domain controller for a new forest: `corp.bluelab.internal` (NetBIOS `CORP`). DNS was installed along with it.
3. Confirmed the core services were running:

```powershell
Get-Service DNS, NTDS, Netlogon
```

**Note:** the evaluation license runs out after 180 days, and a domain controller **can't** be converted to a full edition. `slmgr /dlv` shows the days left and the rearm count. `slmgr /rearm` resets the clock to 180 days, and you can do that several times.

---

## 2. The workstation (WS01)

### VM

```bash
qm create 220 --name WS01 --ostype win11 \
  --machine q35 --bios ovmf \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=1 \
  --tpmstate0 local-lvm:1,version=v2.0 \
  --scsihw virtio-scsi-single \
  --scsi0 local-lvm:60,discard=on,ssd=1,iothread=1 \
  --cpu host --cores 2 \
  --memory 4096 --balloon 2048 \
  --net0 virtio,bridge=labnet \
  --ide2 local:iso/win11-edu.iso,media=cdrom \
  --ide0 local:iso/virtio-win.iso,media=cdrom \
  --agent enabled=1
```

Windows 11 needs UEFI, Secure Boot keys and a TPM, so the VM has OVMF, a pre-enrolled EFI disk and a virtual TPM 2.0. The disk and NIC use VirtIO for performance. That means Windows Setup can't see the disk until you load the `vioscsi` driver from the virtio ISO.

### Install
- Booted the Windows 11 ISO and loaded `vioscsi\w11\amd64` and `NetKVM\w11\amd64` on the disk selection page.
- Installed virtio guest tools after first boot so the QEMU guest agent and memory ballooning work.

### Network

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.100.40 -PrefixLength 24 -DefaultGateway 192.168.100.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.100.10
Disable-NetAdapterBinding -Name "Ethernet" -ComponentID ms_tcpip6
```

DNS points **only** at DC01. A domain-joined machine finds its domain controller through DNS SRV records, so if it ever asks a public resolver instead, the domain join and logons break. I turned off IPv6 on the adapter because Windows kept sending queries to the IPv6 placeholder DNS servers (`fec0::ffff`) instead of DC01.

Checks before joining:

```powershell
nslookup corp.bluelab.internal
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.bluelab.internal
```

Both returned DC01 (192.168.100.10), and the SRV record pointed to `dc01.corp.bluelab.internal` on port 389.

### Domain join

```powershell
$cred = Get-Credential administrator@corp.bluelab.internal
Add-Computer -DomainName corp.bluelab.internal -Credential $cred -Restart
```

Verified on DC01:

```powershell
Get-ADComputer WS01
# DistinguishedName : CN=WS01,CN=Computers,DC=corp,DC=bluelab,DC=internal
# DNSHostName       : WS01.corp.bluelab.internal
# Enabled           : True
```

<!-- TODO: screenshot of Get-ADComputer WS01 output -->

---

## 3. Telemetry: Sysmon, Wazuh agents, audit policy

A domain doesn't help a detection lab if nothing records what happens on it. I set up three layers.

### Sysmon (WS01 and DC01)
Sysmon v15.22 with the [SwiftOnSecurity config](https://github.com/SwiftOnSecurity/sysmon-config), a well-known baseline that keeps noise down:

```powershell
$z = "https://download.sysinternals.com/files/Sysmon.zip"
iwr $z -OutFile Sysmon.zip
Expand-Archive Sysmon.zip . -Force
$c = "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml"
iwr $c -OutFile sysmonconfig.xml
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

Confirmed with `Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5` (event IDs 1, 4 and 16 showed up).

### Wazuh agent 4.14.6 (WS01 and DC01)
The agent version can't be newer than the manager, so I checked the manager first:

```bash
sudo /var/ossec/bin/wazuh-control info   # WAZUH_VERSION="v4.14.6"
```

Install on Windows:

```powershell
$a = "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.6-1.msi"
iwr $a -OutFile C:\Tools\wazuh-agent.msi
$m = "WAZUH_MANAGER=192.168.100.20"
$n = "WAZUH_AGENT_NAME=DC01"
msiexec /i C:\Tools\wazuh-agent.msi /q $m $n
```

Windows agents **don't collect Sysmon events by default**, so I added this to `C:\Program Files (x86)\ossec-agent\ossec.conf`, just above `</ossec_config>`:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Then `Restart-Service WazuhSvc`, and checked on the manager with `sudo /var/ossec/bin/agent_control -l`. WS01 and DC01 both show as **Active**.

### Advanced audit policy (DC01)
Sysmon covers processes and network connections, but most AD attacks (Kerberoasting, AS-REP roasting, password spraying, DCSync) show up in the **Security** log. Windows doesn't record many of those events by default:

```powershell
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable /failure:enable
auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable
auditpol /set /subcategory:"Directory Service Access" /success:enable /failure:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Process Creation" /success:enable
```

Wazuh already collects the Security log, so these events go straight to the SIEM.

<!-- TODO: screenshot of Wazuh dashboard showing WS01 + DC01 active, and a Sysmon event from WS01 -->

---

## 4. Troubleshooting (the real work)

### Expired evaluation ISO
**Symptom:** after install, WS01 went into "Notification mode" and shut itself down every hour.
**Cause:** the Windows 11 Enterprise *Evaluation* build I used had passed its expiry date, and evaluation editions can't take a product key.
**Fix:** rebuilt WS01 on the same VM from the standard multi-edition x64 ISO, using an Education key from my school's Azure Education portal. Lesson: check the evaluation build's expiry date before using it.

### Activation timed out, but DNS worked
**Symptom:** `slmgr /ato` failed with `0x80072EE2` (timeout). `nslookup microsoft.com` resolved fine, which made it look like the internet was working.
**Investigation:**
- `Test-NetConnection 1.1.1.1 -Port 443` failed, and so did ping. `curl` couldn't connect.
- `ipconfig` showed the right gateway, but **pinging the gateway (OPNsense) failed**.
- `arp -a` showed OPNsense's MAC address, so the two were connected at layer 2. That meant OPNsense was receiving the packets and **dropping them**.
- OPNsense **Firewall → Log Files → Live View**, filtered on 192.168.100.40, showed every packet blocked by my own rule, **"Lab default deny"**.

**Cause:** I'd added a pass rule for labnet traffic going out, but it sat *below* the default deny rule. OPNsense uses the first rule that matches, so the deny caught everything first. DNS only looked fine because WS01 asked DC01, and DC01 sent the lookup on to the internet itself.
**Fix:** moved the `labnet outbound` pass rule above "Lab default deny". Ping, HTTPS and activation all worked after that.

**Takeaway:** "DNS resolves" doesn't prove "the host has internet access." Check each layer separately (gateway, ARP, firewall logs) instead of guessing.

### The domain join went through under the wrong name
**Symptom:** I could sign in with `CORP\Administrator`, but `Get-ADComputer WS01` on DC01 returned "cannot find an object."
**Investigation:** `Get-ADComputer -Filter * | Select Name` showed a computer named `DESKTOP-RUMVNE4`.
**Cause:** Windows Setup gave the PC an automatic name, and I joined the domain before renaming it.
**Fix:** `Rename-Computer -NewName WS01 -DomainCredential $cred -Restart`. AD renamed the existing computer account instead of creating a new one.

### Wazuh agent installed but never started
**Symptom:** the agent didn't show up on the manager, and `ossec.log` didn't exist.
**Cause:** my `msiexec` line got split when I pasted it, so the manager address was never applied, and the service never started.
**Fix:** set `<address>192.168.100.20</address>` in `ossec.conf` and ran `Start-Service WazuhSvc`. On DC01 I put the MSI settings into variables first (`$m`, `$n`) to keep the command short.

### Commands breaking when pasted into the console
This came up about six times. Long PowerShell commands copied into the Proxmox noVNC console got split across lines: `- PrefixLength` with a space, a cut-off `-Credential`, `iwr` prompting for a URI, and Sysmon printing its help text instead of installing. **Fix:** put long values in variables first (`$cred = ...`, `$z = "url"`) so every command is short, and check that each `-` is attached to its parameter name.

### DC01 and MS3 weren't reporting to Wazuh
While checking the agent list I noticed that DC01 and Metasploitable 3 weren't connected, even though I thought they were. I installed a fresh agent on DC01 (above). Getting MS3 back is still on my list.

---

## What I'd do differently
- Rename the workstation **before** joining the domain.
- Check firewall rule order whenever I add a pass rule. Live View should be the first thing I check, not the last.
- Run commands over SSH or with a script instead of pasting into a VNC console.
- Check the agent list on the manager after every agent install instead of assuming it worked.

## Next
- Re-enroll Metasploitable 3's Wazuh agent.
- Attack and detect: password spraying, Kerberoasting and AS-REP roasting from Kali against `corp.bluelab.internal`, then build and tune Wazuh detections for each one.
- Change the default credentials on the Wazuh OVA before any attacks start.
