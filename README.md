# wifi# WiFi Security Lab - WPA2 Handshake Learning Tool
**Purpose:** Educational Lab ONLY - For Learning How WiFi Security Works

> ⚠️ ETHICAL USE ONLY
> This project is for testing on YOUR OWN router / YOUR OWN hotspot in a controlled lab, with written permission.
> Do NOT use it on school WiFi, neighbour WiFi, public WiFi, or any network you do not own.
> Unauthorized use is illegal in Kenya under the Computer Misuse and Cybercrimes Act.

---

## 1. What Is This Project?

This is a Python lab tool that helps students understand how WPA2 WiFi security works.

Many students use WiFi every day but don't know:
- What is a handshake?
- Why does a weak password make WiFi weak?
- Why does WPA2 need a strong password?
- How do defenders detect attacks?

This lab answers those questions in a safe, legal way.

## 2. What You Will Learn

By running this lab on your OWN network, you will learn:

1.  **Monitor Mode:** How a WiFi adapter listens to wireless traffic
2.  **Network Discovery:** How to list nearby networks with BSSID, Channel, Signal
3.  **Handshake Capture:** What a 4-way handshake is and why it happens when a device connects
4.  **Offline Password Testing:** How to test if YOUR OWN password is weak using a wordlist
5.  **Defence:** How to make your WiFi strong - WPA3, long password, disable WPS

This is a **Blue Team / Defence** project. We learn attack to learn defence.

## 3. Lab Requirements

You must have ALL of these before you run it:

- [ ] Your OWN router / hotspot that you own
- [ ] Your OWN laptop with Kali Linux / Linux
- [ ] A WiFi adapter that supports monitor mode
- [ ] No other users on the test network


## 4. How The Lab Works (High Level)

1.  **Scan:** The tool scans and shows nearby networks in a list
2.  **Select:** User selects their OWN network by number
3.  **Capture:** The tool captures the handshake file for that network only
4.  **Test:** The tool tests the handshake against a wordlist to check if the lab password is weak
5.  **Cleanup:** The tool stops monitor mode automatically

All testing is done OFFLINE on a capture file from your own lab. No data is sent to the internet.

## 5. What This Project Is NOT

- ❌ NOT a tool to hack other people's WiFi
- ❌ NOT a tool to steal passwords
- ❌ NOT for school WiFi, cafe WiFi, or neighbour WiFi
- ❌ NOT for use without permission

Anyone who uses it outside a lab is misusing it.

## 6. Defence Lessons From This Lab

SKILL GAINED 
- Use a password of 16+ characters, not names / birthdays
- Use WPA3 if your router supports it, or WPA2-AES
- Disable WPS
- Change default router admin password
- Keep router firmware updated
- Use 2FA where possible

## 7. Tools Used

- Python 3
- Aircrack-ng Suite (airodump-ng, aireplay-ng, aircrack-ng) - industry standard for WiFi security testing
- Airmon-ng - for monitor mode management

## 8. For SECURITY RESEARCHERS 

This project was built to demonstrate:
- Understanding of wireless networking
- Understanding of Python subprocess, file handling, and automation
- Understanding of ethical hacking principles - authorization, scope, cleanup
- Ability to document a security tool responsiblity
- JOIN OUR WHATSUP GROUP FOR MORE CYBERSECURITY TIPS 
  https://chat.whatsapp.com/Ch9b4zVuv6YLYrUiegbwzI?s=cl&p=a&iam=2

---
*Built for learning defence, not for breaking the law.*_lab
