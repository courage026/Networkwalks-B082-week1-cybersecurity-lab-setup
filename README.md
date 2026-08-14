# Networkwalks-B082-week1-cybersecurity-lab-setup
cybersecurity lab setup
what is the use of this?

which 

Step 1. Download & install 7-zip: https://7-zip.org/download.html
Step 2. Download & install Virtualbox on your laptop/PC: https://virtualbox.org/wiki/Downloads
Step 3. Configure the network settings on your Virtualbox (create NATNetwork in 10.0.0.0/24)
Step 4. Download & import Kali Linux Virtual Machine in your Virtualbox: https://kali.org/get-kali
Step 5. Setup the IP configuration of Kali Linux
Step 6. Take snapshot of the VM


🎯purpose of the lab

the main purpose of the lab is set up a separate secure and safe environment for cybersecurity using oracle virtuebox and kali linux.
having a well set up and dedicated cybersecurity environment for testing and practicing cybersecurity  without direct unauthourized organizations and webs, reduce the risk of violeting the law.
# the lab will be used for the foundation of:
1. networking
2. linux
3. automation
4. vapt
5. penetratiion testing

💻lab environment 
in this environment we have Component	Details such as 
1. Host Operating System	(Windows 11)
2. Processor	Intel Core  i5
3. RAM	8 GB 
4. Storage	256 GB ssd
5. Virtualization Platform	Oracle VirtualBox 7.2.14
6. VirtualBox Package	Platform Packages
7. Guest Operating System	Kali Linux 2026.2
8 .Network Type	NAT Network
9. Network CIDR	10.0.0.0/24
10. Kali Linux IP	10.0.0.2/24
11. Gateway	10.0.0.1
12. DNS	8.8.8.8


    🛠️tools and resources
    1. 7-zip:https://7-zip.org/download.html
    2. oracle virtue box:https://virtualbox.org/wiki/Downloads
    3. kali linux : https://kali.org/get-kali
   

    📝steps 1/5
1. 7-Zip
2. Oracle VirtualBox
3. Kali Linux
4. NAT Network
5. Linux Networking


🛡️lab setup 
The Networkwalks Phase 1 workflow consists of five setup steps:

1. Install 7-Zip
2. Install Oracle VirtualBox
3. Configure the VirtualBox NAT Network
4. Download and import Kali Linux
5. Configure Kali Linux IP settings


#step one- lab setup 
1️⃣ 7 zip installation 
i installed 7-zip to manage vritue machine set and extraction 

#why 
The Kali Linux VM files need to be extracted and prepared before importing them into the virtualization environment.

#screenshot
<img width="1738" height="962" alt="Screenshot 2026-08-12 095045_082556" src="https://github.com/user-attachments/assets/9451b58a-2599-4935-8287-1f5a4fed560d" />

2️⃣install oracle virtue box
What I Did
Installed and configured Oracle VirtualBox as the virtualization platform for the cybersecurity laboratory and was able to turn it on .

Why
VirtualBox provides the virtualized environment required to run Kali Linux as a separate virtual machine.

Results
<img width="627" height="430" alt="linux turning on_082629" src="https://github.com/user-attachments/assets/b29a2285-5212-4c72-ad81-ce5b43223ab6" />


3️⃣NAT network configuration
What I Did
Created the NAT Network in Oracle VirtualBox for a cybersecurity lab.

Why
The NAT Network provides a controlled virtual networking environment for the laboratory machines.

Network Type : NAT Network
Network CIDR : 10.0.0.0/24
DHCP         : Enabled

#screenshot 



4️⃣kali linux VM setup 
What I Did
Downloaded and imported the Kali Linux virtual machine into Oracle VirtualBox and connected the VM to the configured NatNetwork.

Why
Kali Linux is used as the primary cybersecurity operating environment for practical security learning, laboratory exercises, and authorized security testing.

VM Configuration
Operating System : Kali Linux Version : 2026.2 Virtualization : Oracle VirtualBox Network : NatNetwork

Status worked

5️⃣kali linux network configuration 
What I Did
Configured the Kali Linux network interface with the required IP address, subnet, gateway, and DNS settings.

Why
Proper IP configuration is required for Kali Linux to communicate with the configured NAT Network and access network resources.

IP Address : 10.0.0.2/24
Gateway    : 10.0.0.1
DNS        : 8.8.8.8
<img width="701" height="558" alt="Screenshot 2026-08-12 150831_082624" src="https://github.com/user-attachments/assets/8ee9725b-f361-45c3-8b8f-6505ed44bbcc" />
<img width="1168" height="783" alt="Screenshot 2026-08-12 120902_082631" src="https://github.com/user-attachments/assets/ad135b8a-3280-4aec-9391-369053679883" /> 


🏗️LAB architecture 
Host Machine
     │
     ▼
Oracle VirtualBox
     │
     ▼
NAT Network
10.0.0.0/24
     │
     ▼
Kali Linux VM
10.0.0.2/24
     │
     ▼
Cybersecurity Labs


🧠key learnings 
During this phase, I gained practical experience with:

1. Virtual machine deployment
2. VirtualBox configuration
3. Kali Linux setup
4. IPv4 and subnet configuration
5. NAT networking
6. Linux network configuration
7. Routing and connectivity verification
