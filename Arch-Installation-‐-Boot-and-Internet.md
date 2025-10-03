# Boot and Connect to Internet

1. **Verify Boot**
   - You should see the Arch Linux live environment.
   - Run:
     ```bash
     uname -r
     ```
     to confirm you’re in the live ISO.

2. **Check Internet**
   - For wired: It usually works automatically.
   - For WiFi:
     ```bash
     iwctl
     station wlan0 connect YourWiFi
     exit
     ```
   - Test connection:
     ```bash
     ping archlinux.org
     ```
