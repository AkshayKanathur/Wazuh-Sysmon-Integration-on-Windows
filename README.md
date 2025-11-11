# 🧠 Wazuh + Sysmon Integration on Windows

A cybersecurity project focused on **endpoint monitoring and log collection** by integrating a **Windows 10 machine** as a **Wazuh Agent** and enabling **Sysmon** for advanced event visibility.  
This lab demonstrates how to collect, analyze, and visualize Windows event logs and Sysmon telemetry using **Wazuh SIEM** running on **Kali Linux** — a critical setup for SOC operations and threat detection.

---

## 🎯 Objective  
To onboard a **Windows 10 system** as a **Wazuh agent**, install and configure **Sysmon** for detailed system monitoring, and verify that event logs are successfully ingested into **Wazuh SIEM**.

---

## 🧩 Lab Setup  
- **Wazuh Server:** Kali Linux  
- **Agent Machine:** Windows 10  
- **Monitoring Tool:** Wazuh SIEM  
- **Log Source:** Sysmon (with SwiftOnSecurity configuration)  
- **Goal:** Collect and analyze Windows logs for process and event monitoring  

---

## ⚙️ Task 1: Deploy Wazuh Agent on Windows  

### 🔹 Install and Connect Agent
1. Access the Wazuh Dashboard → **Agents Management → Deploy New Agent**  
2. Select **Windows → MSI 64-bit**  
3. Enter your **Wazuh Server IP address**  
4. Copy the generated PowerShell installation command and run it  
5. Start the agent:  
   ```powershell
   NET START Wazuh
   ```

**Result:** The Windows agent appeared as *Active* in the Wazuh Dashboard.

---

## ⚙️ Task 2: Install and Configure Sysmon  

### 🔹 Download Sysmon and Config Files  
- [Sysmon Download](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)  
- [SwiftOnSecurity Sysmon Config](https://github.com/SwiftOnSecurity/sysmon-config)  

### 🔹 Install Sysmon with Config  
```powershell
sysmon.exe -accepteula -i sysmonconfig-export.xml
```

### 🔹 Verify Sysmon Installation  
```powershell
sysmon -c
```

**Result:** Sysmon started successfully and began logging detailed process and network events.

---

## ⚙️ Task 3: Configure Wazuh Agent to Collect Sysmon Logs  

### 🔹 Edit Configuration File  
Path:  
```
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Add the following lines:
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>System</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Restart the Wazuh Agent:
```powershell
net stop wazuh
net start wazuh
```

**Result:** Sysmon and Windows event logs were successfully forwarded to the Wazuh Server.

---

## ⚙️ Task 4: Verify Log Ingestion in Wazuh Dashboard  

### 🔹 Search Query
```
data.win.system.eventID:13
```

**Result:** Sysmon event logs appeared under **Security Events → Eventchannel Logs**, confirming successful integration.

---

## 🖼 Screenshots  

**Task 1 - Agent Connection**
<img width="1920" height="1020" alt="Screenshot 2025-11-11 131622" src="https://github.com/user-attachments/assets/d91b7b66-08ec-4c3f-bfc6-cc9460a8ea41" />

**Task 2 - Log Verification**
<img width="1920" height="1020" alt="Screenshot 2025-11-11 130521" src="https://github.com/user-attachments/assets/eb93b61a-2f2c-4da3-8eca-4337e8396fe2" />

---

## 🙌 Acknowledgment  
Special thanks to **Wazuh** and **SwiftOnSecurity** for providing open-source tools and configurations that enhance Windows visibility for security monitoring and detection.

---

## 🏁 Conclusion  
This project helped me:  
- Understand **Windows event collection and log forwarding**  
- Integrate **Sysmon** with **Wazuh SIEM** for endpoint visibility  
- Analyze and verify **real-time event ingestion**  
- Strengthen my foundation in **SOC monitoring** and **endpoint security**

---

## 🔖 Tags  
`#Wazuh` `#Sysmon` `#SIEM` `#ThreatDetection` `#WindowsSecurity` `#BlueTeam` `#PurpleTeam` `#SOC` `#CyberSecurity` `#HandsOnLearning`
