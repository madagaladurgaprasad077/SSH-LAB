#  SSH Configuration on Real Network Devices

![Cisco](https://img.shields.io/badge/Cisco-Networking-blue)
![CCNA](https://img.shields.io/badge/CCNA-Preparation-success)
![Security](https://img.shields.io/badge/Network-Security-critical)
![SSH](https://img.shields.io/badge/Protocol-SSH-informational)
![Status](https://img.shields.io/badge/Learning-Active-brightgreen)

---

##  Today’s Learning
**Topic:** Secure Shell (SSH)  
**Mode:** Real Network Devices (Hands-on Lab)

---

##  What is SSH?
**SSH (Secure Shell)** is a secure remote access protocol used to manage network devices such as **routers, switches, and servers**.

 SSH encrypts:
- Username
- Password
- Data traffic  

 This prevents **packet sniffing and unauthorized access**, unlike Telnet.

---

##  Concepts Covered
- Telnet vs SSH
- Device security basics
- Local user authentication
- Domain name configuration
- RSA key generation
- SSH version control
- VTY line security

---

##  SSH Configuration on Cisco Devices

### 1️⃣ Set Hostname
```bash
Router(config)# hostname R1

R1(config)# ip domain-name lab.local

R1(config)# username admin secret admin@123

R1(config)# crypto key generate rsa

R1(config)# ip ssh version 2
R1(config)# line vty 0 15
R1(config-line)# login local
R1(config-line)# transport input ssh

/images
  ├── ssh-config.png
  ├── ssh-login.png
  └── real-device-lab.jpg

## 📸 Lab Screenshots

![SSH Configuration](images/ssh-config.png)
![SSH Login Test](images/ssh-login.png)




