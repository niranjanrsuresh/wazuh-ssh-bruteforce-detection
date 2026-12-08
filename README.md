# 🛡️ SOC Lab Project 1: SSH Brute-Force Detection & Automated Containment

## 📌 Executive Summary
This project demonstrates an end-to-end **Security Operations Center (SOC)** incident response workflow inside a private virtual lab. An unauthorized SSH brute-force attack was simulated against an Ubuntu Linux server, detected in real-time using **Wazuh SIEM**, and automatically mitigated using **Wazuh Active Response (`firewall-drop`)** without manual intervention.

---

## 🏗️ Lab Architecture & Environment

| Role | Operating System | IP Address | Tools / Agents |
| :--- | :--- | :--- | :--- |
| **Attacker Machine** | Kali Linux | `10.0.0.3` | Hydra, OpenSSH Client |
| **Target Server** | Ubuntu Linux (`Ubuntu-Target`) | `10.0.0.6` | OpenSSH Server, Wazuh Agent, `iptables` |
| **SIEM / SOAR Server** | Amazon Linux 2023 (`wazuh-server`) | `10.0.0.5` | Wazuh Manager & Dashboard (v4.14.11) |

---

## 🔍 Incident Details & MITRE ATT&CK Mapping
* **Incident Type:** SSH Brute-Force Attack (Credential Access)
* **MITRE ATT&CK Tactic:** Credential Access (`TA0006`)
* **MITRE ATT&CK Technique:** Brute Force (`T1110`)
* **Source IP (Attacker):** `10.0.0.3`
* **Destination IP (Target):** `10.0.0.6` (Target User: `root`, Port: `22/TCP`)
* **SIEM Alert Triggered:** 
  * **Rule ID `5760` (Level 5):** `sshd: authentication failed.`
  * **Rule ID `5763` (Level 10):** `sshd: brute force trying to get access to the system. Authentication failed.`

---

## 🚀 Step-by-Step Execution & Findings

### Phase 1: Attack Simulation (Red Team)
Using **Hydra** on the Kali Linux machine (`10.0.0.3`), a dictionary-based SSH brute-force attack was launched against the `root` account on the Ubuntu target (`10.0.0.6`):
```bash
hydra -l root -P pass.txt ssh://10.0.0.6 -t 4
```

### Phase 2: SIEM Detection & Log Analysis (Blue Team)
Wazuh Agent forwarded authentication logs (`/var/log/auth.log`) from `Ubuntu-Target` to the Wazuh Manager.
* Initial failed attempts triggered **Rule ID `5760`**.
* Repeated failures within a short timeframe correlated into a high-severity alert (**Rule ID `5763`**, Severity Level `10`), accurately identifying `10.0.0.3` as the malicious source IP.

<img width="1600" height="900" alt="1000414566" src="https://github.com/user-attachments/assets/0a8dee0a-be4d-4fd5-83bb-ece76ce90f9a" />


### Phase 3: Automated Containment (SOAR / Active Response)
To eliminate manual response delays, **Wazuh Active Response** was configured in `/var/ossec/etc/ossec.conf` on the Wazuh Manager (`10.0.0.5`) to trigger the `firewall-drop` script whenever **Rule `5763`** fires:

```xml
<ossec_config>
  <active-response>
    <command>firewall-drop</command>
    <location>local</location>
    <rules_id>5763</rules_id>
    <timeout>600</timeout>
  </active-response>
</ossec_config>
```

### Phase 4: Verification & Impact Assessment
Upon re-running the Hydra brute-force attack:
1. **Firewall Enforcement:** Wazuh automatically updated `iptables` on `Ubuntu-Target` (`10.0.0.6`) to drop all incoming and forwarded traffic from `10.0.0.3` for 600 seconds (10 minutes).
2. **Network Isolation Confirmed:** Connectivity tests (`ping -c 4 10.0.0.6`) from the attacker machine resulted in **100% packet loss**.

<img width="2348" height="1920" alt="1000414576" src="https://github.com/user-attachments/assets/4a29af12-2882-4a48-aff3-f81b9ebc8d76" />


---

## 🛡️ Remediation & Hardening Recommendations
1. **Disable Root SSH Login:** Set `PermitRootLogin no` in `/etc/ssh/sshd_config`.
2. **Enforce Key-Based Authentication:** Disable password authentication (`PasswordAuthentication no`) and use SSH key pairs.
3. **Restrict SSH Access & Rate Limiting:** Limit Port 22 access to trusted management IPs via firewall rules and implement rate limiting to mitigate brute-force attempts.

---

## 💡 Key Takeaways
* Gained hands-on experience analyzing Linux authentication logs and filtering SIEM alert noise in Wazuh.
* Configured automated threat containment using Wazuh Active Response and `iptables` to reduce Mean Time to Respond (MTTR) to near zero.
