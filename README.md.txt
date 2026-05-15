🔐 AWS Linux Server Security Hardening

This project demonstrates how to secure a production-like AWS EC2 Ubuntu server using real-world Linux security practices.

🎯 Project Goal

Protect a cloud server from unauthorized access and brute-force attacks.

🧱 Architecture

User → SSH → AWS EC2 Ubuntu Server → Firewall + Fail2Ban Protection

🔐 Security Improvements Implemented
👤 1. Created Non-Root Sudo User
Removed daily usage of default ubuntu/root account
Followed least-privilege security principle

🔑 2. Disabled Password Authentication
Enabled SSH key-based login only
Industry standard secure access method

🚪 3. Changed Default SSH Port
Port changed from 22 → 2222
Helps reduce automated bot attacks

🔥 4. Configured UFW Firewall

Allowed only required ports:

Port	Purpose
2222	SSH
80	HTTP
443	HTTPS

🚫 5. Installed Fail2Ban
Automatically blocks brute-force attackers
Monitors failed login attempts

🧠 What I Learned
Linux server hardening techniques
Cloud security best practices
Firewall configuration
SSH security and remote access
Brute-force attack prevention

🛠️ Technologies Used

AWS EC2 | Ubuntu Linux | SSH | UFW Firewall | Fail2Ban | Networking | Cloud Security

🚀 Why This Project Matters

This project simulates real production server security used in companies.

📬 Author

Abdullah Bin Sajid
Cloud & DevOps Enthusiast

LinkedIn: https://www.linkedin.com/in/abdullah-sajid-azure