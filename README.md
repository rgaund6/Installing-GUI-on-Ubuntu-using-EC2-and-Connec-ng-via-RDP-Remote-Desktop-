# Installing-GUI-on-Ubuntu-using-EC2-and-Connec-ng-via-RDP-Remote-Desktop-
A Graphical User Interface (GUI) is a visual way of interacting with a  computer, where users can perform tasks by clicking on icons, buttons, menus,  and windows instead of typing commands.   Remote Desktop Protocol (RDP) is a technology developed by Microsoft that  allows a user to access and control another computer from a different location. 

1. Launch Ubuntu EC2 Instance

Open AWS Console → EC2

Click Launch Instance

Select:

Ubuntu Server 22.04 LTS

t2.medium or bigger (GUI needs more RAM)

Security Groups → Allow:

SSH (22)

RDP (3389)

Launch the instance.

 2. Connect to EC2 (SSH)
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP

🖥️ 3. Install Ubuntu Desktop GUI

You can install XFCE (lightweight & recommended for EC2).

Install XFCE:
sudo apt update
sudo apt install xfce4 xfce4-goodies -y

🔌 4. Install XRDP (Remote Desktop Server)
sudo apt install xrdp -y
sudo systemctl enable xrdp
sudo systemctl start xrdp

Add XRDP user to SSL group:
sudo adduser xrdp ssl-cert


Restart service:

sudo systemctl restart xrdp

🎨 5. Set XFCE as Default Desktop for XRDP
echo xfce4-session >~/.xsession


Restart:

sudo service xrdp restart

🔥 6. Open RDP Port (3389)
In AWS Security Group:

Allow:

RDP → TCP → 3389 → 0.0.0.0/0

🖥️ 7. Connect Using Remote Desktop (RDP)
From Windows:

Open Remote Desktop Connection (mstsc)

Enter:

YOUR_PUBLIC_IP


Username: ubuntu

Password: create one if not set:

sudo passwd ubuntu

🧠 8. Optional: Install Chrome Browser
sudo apt install wget -y
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install ./google-chrome-stable_current_amd64.deb -y

🛑 Troubleshooting
❌ Black screen after RDP?

Fix:

sudo sed -i 's/console/anybody/g' /etc/X11/Xwrapper.config
sudo systemctl restart xrdp

❌ Connection refused?

Check firewall:

sudo ufw allow 3389

✔️ Your GUI is Ready!

Now you can use your EC2 Ubuntu instance like a desktop computer using Remote Desktop.
