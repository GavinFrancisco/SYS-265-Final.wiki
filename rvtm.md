<- [SYS‐265 Final Project](home)

|Requirement | Description | Test |
|------------|-------------|------|
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.| [1](#Task-1) |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1 | [3](#Task-3) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [6](#Task-6), [6.1](#Task-61)|
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook.| [6.4](#Task-64)|
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems.| [2](#Task-2) |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [4](#Task-4) |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) |[7](#Task-7) |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [5](#Task-5) |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.| [5.1](#Task-51) |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [5.2](#Task-52) |
| 11 | Use Ansible to install an apt-package | [6.3](#Task-63)|
| 12 | Use Ansible to install a yum package. | [6.4](#Task-64)|
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [6.1](#Task-61)|
| 14 | Use Ansible to add a new Windows domain user. | [6.2](#Task-62)|

### Task 1
(Dylan put the forest instructions here). Next, we need to promote DC02 to a domain controller. Under server manager, select manage and add roles and features. Select DC02, and install the following services:

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/7075f86f-c11c-4909-ae99-9e35b1ea8a6d)

Once the installation finishes, there will be a notification flag asking to promote DC to a domain controller. Do this, and you should have DC02 as a domain controller

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/00c44607-0cae-404c-86e9-906ef3e3a735)

With this, you will have redundant AD and DNS. Try turning off dc1 and pinging a few things

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/7914604b-83ce-4d27-8a2c-953ae23efd37)
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/5e1eee81-ed12-44b0-b480-342e0d851a08)


***


### Task 2
Here is our AD infrastructure so far, we have our domain `kapital.local` highlighted below.
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/dc5136c5-4271-424b-a837-f7e7f030ae26)


***

### Task 3

- Start by doing `ipconfig /all` to ensure that we have our DHCP server running and giving IP addresses.
- As we can see our DHCP Address is 172.16.1.11 which is DHCP2

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/113852568/4edf9f98-7623-4564-9efe-6c839c2123c0)

- Now do `ipconfig /release` and `ipconfig /renew`. This will give us a new address along with changing our DHCP server to 172.16.1.10 or DHCP1

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/113852568/e352013f-163c-4409-9c1e-72f2046ffe3e)


***

### Task 4
- Created linux admins group in AD.  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/f79b5b79-fd56-42e7-bad3-86fc7980ddb8)

- Below is a test of the user we added into the group logging into our linux box and sudo -i to root.
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/7ac0ccc5-0489-4f24-977d-dc0d850e9a27)

- Below is a test of a user who is **NOT** in the group attempting to sudo -i.  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/2f0a6b98-f166-44af-afa6-2978e742f045)

***

### Task 5
- On mgmt1 go to group policy manager
- Create new GPO and name it Remote Desktop w1 w2
- Right click new GPO, click edit, now navigate to Computer Configuration -> Administrative Templates -> Windows Components -> Remote Desktop services -> Remote Desktop Session Host -> Connections
- Click on `Allow users to connect remotely`, it should say Edit Policy Setting in the left box, after opening on the left side select enable and then apply.
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/72de1a8d-7a50-4a1b-8f08-fff35ea60183)  
- Afterwards right click on the GPO and select **Enable** and make sure **Link enforced** is also on.
- Below where it says `Security Filtering` Remove user it adds, then click `Add`
- In the box that appears, click `Object Types` and select `Computers`  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/5681d387-2420-4b51-9f00-c92677d1f2f9)
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/1207184b-15a8-4240-932d-95d0567c9fd5)
- Once you have checked off Computers, type in your wks1 and wks2 in the field at the bottom and click `Check names` (You have to do them one at a time, if it gives you an error the second time make sure computers is checked off)
- Now go to wks1 and wks2 and open up the firewall settings, advanced settings, inbound rules, scroll down until you see `Remote Desktop-user mode (TCP-IN) right click and enable.  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/46335b78-d648-4b38-9c24-047fa15f59df)


Now go ahead and test that it works  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/9f92495b-c97b-442d-a78f-5bbc14d96d7d)  

Here a test of running `hostname` on wks1 while on wks2  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/9b060965-f462-419b-bae7-7fb1bf4c8916)  

Vice Versa  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/87b52b20-9248-43a7-9230-4263a49b2442)

***

### Task 5.1

- We started creating a new GPO called Desktop background
- Then going into desktop desktop in User Configuration, we can force a desktop background.  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/113852568/258df62d-1b1d-42d1-9402-1114ad8f5527)

- Then do a `gpupdate /force` and restart the system. This will apply the background to all trusted users in the domain

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/113852568/740830ac-d227-48ea-9e33-d5b9db7b1298)

***

## Task 5.2
### Install DFS Share
1. Install the DFS management tools feature on mgmt1
2. Add DFS1 and DFS2 as servers in the server manager and add DFS Replication server role to both DFS1 and DFS2.
3. Add DFS Namespace and DFS Replication for file and storage services on mgmt1 
4. Open computer management on mgmt1, then open `Shared Folders` -> `Shares` -> create new shared folder named **dfs** and set the path to C:\dfs1 and allow Admins full access & others read only access  
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/e628a466-ce7b-4748-a20d-8bd748c22f05)
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/8a1e3aad-1aa0-4605-b39e-62c3121e42e4)

Create a new GPO,
- Edit -> Computer Configuration -> Policies -> Administrative Templates -> System -> User Profiles -> `Set Roaming Path for all users logging onto this computer` -> Edit Policy -> Enable it and set the destination to C:\DFSRoots\dfsshare\your_shared_file

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/6e687c86-596c-4df9-a198-52874d5f4e3e) 
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/c7c6ab27-f1eb-4473-8b4e-50152cfd13f5)  

Add WKS1 and WKS2 as the filtering
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/38fea704-6820-4035-8908-1e47b005c428)


Now whenever you log into workstations you can access the share folder.
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/112408682/edd950c2-3609-459e-8fd9-390bc486e558)

***

### Task 6
Setting up the ansible is very similar to the lab. We need to make deployer accounts on all boxes with the same password, run `sudo apt install ansible sshpass python3-paramiko` on mgmt02, create the folder(s) ansible/roles from the home/deployer directory, and then create this file on all boxes:
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/140f4cf5-2db4-409c-9358-dcb80e749f2d)

We next have to make an ssh key using `ssh-keygen`, and then create the file inventory.txt:
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/3a1193ac-6bc0-42c6-aae6-a8e1d09d6cbf)

We also need a webmin role for this next part. For our purposes, we used avery-luther.rockywebmin. Run the command `ansible-galaxy install avery-luther.rockywebmin -p roles/`, and create the file webmin.yml under the roles folder. Aside from the first part, the rest is copied from [the author's Github](https://github.com/Avery-Luther/Rocky_ansible_webmin_role/blob/main/tasks/webmin.yml)
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/8ba393f1-700e-433c-8b6d-6c0f31f8460b)

Finally, we run `ansible-playbook -i inventory.txt roles/webmin.yml`
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/9612206e-72be-4627-98d2-b8fd82bf3086)

(failed messages are normal, result of the fact I've already run this and was rerunning it for the screenshot)

***

### Task 6.1
Now that our controller is set up and connected to the ansible boxes, we can make a playbook for adding new local users. The below YAML file creates a new user called marx-loc on all our webmin grouped boxes. 
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/84b939c0-13e4-4bac-8639-47c8665b3ca6)

With the file ready, it's a simple matter of running the playbook, and new users will be installed on the listed machines
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/83200ac7-faac-4a8b-9989-e96b6e3ef1df)

Screenshot from docker01 showing the new user in the /etc/passwd file
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/113852568/c1c1908b-87e5-4322-872f-7913b862dac7)

***

### Task 6.2
Next, we're going to install a Windows domain admin. To start with, we need to install the microsoft ad module using `ansible-galaxy collection install microsoft.ad`. After adding new lines to inventory.txt for a group called windows, and adding mgmt01-kapital to the group, we should open tcp port 22 on MGTM01, and install OpenSSH. We may need to enable windows update service from services.msc as well, turning it back off when we're done. We next will create a new playbook for this: 

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/7c2cb704-1dda-4eb8-ab89-980222dff2f1)

When running ansible-playbook, append `-u [domain admin]@[domain] --ask-pass` to run the command as the domain admin, since deployer is not on windows.

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/09b646bf-5dba-45d9-a626-91c67df2015b)
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/ff346d07-ffe2-4341-a212-3b424821bf42)

***

### Task 6.3
Let's install some new packages with yum and apt-get. For complexity's sake, we're going to just make a playbook for this. The file will read like this: the apt-get will run on the Debian box, docker.
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/68bf327c-377e-4365-a1e4-fb94138d59bf)

Now, we simply run the playbook. 
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/b979c309-905f-4417-b4f9-b8d4b5189970)

And on docker, traceroute works
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/b10072ac-76d2-4505-aa7a-e071619a1b22)

NOTE: This was a highly inefficient way of doing this, a much easier method is to run `ansible webmin -m shell -a 'sudo apt-get install traceroute'`

***

### Task 6.4
Our next step will be to install a package using Yum. This will be on our centos boxes, including Util. We will make this yml file
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/aab1082c-304b-40a3-a457-a9ef6cca8017)

and then run it
![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/115021814/de8b11df-d16f-47d7-abbd-73b5ff1b4e9e)

Just like that, we have wget on all our centos boxes, including util-kapital

***

### Task 7
First create our 'docker-compose.yaml' and then run the command `docker-compose up -d`. This will run the .yaml file and pull any docker boxes

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/113852568/4a46ab53-8a37-46ff-a2fc-00c225a23d28)

Now that we passed the .yaml file checks, we can go to http://172.16.1.5:8080 which will pull up our wiki.

![image](https://github.com/GavinFrancisco/SYS-265-Final/assets/113852568/a2ea3626-17e7-461e-9717-5ce62fd51b0d)
