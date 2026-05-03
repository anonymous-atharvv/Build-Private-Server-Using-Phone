# Android Phone as a remote Server
In this Project I am converting an old android phone into a robust web server. I will use this server to host personal projects in Future!

## Design 
We will instal Ubuntu (Cause I like it) on the Android Device.
While there are many apps that can emulate linux OS on android, I will go with termux its safe and easy to get started with !
Make sure to use the F-Droid version not the one available on PlayStore because its not maintained there!

Requrements : 
SSH accesiblility 
Robustness against power outage
- The Deivce has a inbuilt battery and we will keep it pulugged in so it wont shut down. 
- If we use a sim card then we can use developer's option to turn on mobile network when wifi goes down due to power issue. 
- But I won't be using a sim card as then I will have to maintain it as well, and power outage is rare. So we will let the server go offilne when there is no connection but we will use a script which constantly checks for connection and when connection comes back the server will come online on its own!


## 🛠️ Tech Stack & Requirements
* **Hardware:** Old Android device (Battery acts as a built-in UPS).
* **Environment:** [Termux](https://termux.dev/en/) (F-Droid Version).
* **OS:** Ubuntu (via `proot-distro`).
* **Access:** OpenSSH.
* **Automation:** Bash scripts for connectivity persistence.


## Steps 
- Intall termux from F-Droid on the andriod device 
- Open Termux and update all the pakages 
  ```
  pkg update && pkg upgrade -y
  ```
- Install proot-distro (Proot-distro is a bash script for Termux that allows you to install and manage Linux distributions within a PRoot environment without requiring root access. It handles the downloading, extraction, and execution of guest systems like Ubuntu or Fedora, enabling you to run a full Linux CLI on Android.)
  ```
  pkg install proot-distro
  ```
- Install ubutnu using proot-distro
  ```
  proot-distro install ubuntu
  ```
- Login to ubuntu using 
  ```
  proot-distro login ubuntu
  ```
- Update apt pachages
  ```
  apt update && apt upgrade -y
  ```
- go back in termux (log out from ubuntu use ctrl + D) 
  ```
  pkg install openssh
  ```
- get username for loging in remotely 
  ```
  whoami
  ```
- get ip address 
  ```
  ifconfig
  ```
- start ssh server 
  ```
  sshd
  ```
- go to any remote desktop and ssh into our machine ( the android phone ) ! 
  ```
  ssh username@ip -p 8022
  ```
- now to user linux login with the same command which we used before !
  ```
  proot-distro login ubuntu
  ```

## Making our server accesible from anywhere in the world 
- right now our server is accesible only if we login it from a device on same wifi network as that of our server 
- We will use tailscale which uses tailnet
```
A tailnet is the private network created and managed by Tailscale.

In simple terms

Think of a tailnet as your own secure virtual LAN over the internet.
All the devices you connect to Tailscale (phone, laptop, server, etc.) join the same tailnet and can talk to each other securely as if they were on the same local Wi-Fi — even if they’re in different cities or countries.

What makes a tailnet special

🔐 Encrypted by default — devices communicate using end-to-end encryption

🌍 Works anywhere — across different networks, NATs, and firewalls

👤 Identity-based — devices are tied to your login (Google, GitHub, etc.)

🧩 Zero-config VPN — no port forwarding or complex setup

Example

If you:

Install Tailscale on your PC

Install Tailscale on your Android phone

Both devices join your tailnet and get Tailscale IPs (like 100.x.x.x).
Now you can SSH, ping, or access services between them securely from anywhere.
```
- we need to download tailscale android app from playstore and signin with an email
- now we will have a ip ( see in tailscale app for the android device) 
- we can SSH from anywhere between devices in the same tailnet
- install tailscale on any device which you are going to login 


