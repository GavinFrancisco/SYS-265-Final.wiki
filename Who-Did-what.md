# 4/2/2024

Dylan
- Set up firewall LAN IP, created hostname and configured IP for DC01, set passwords for Administrator on DC01 and MGMT, Created Domain Forest on DC01 - "Kapital.local"

Gavin
- Working on Plant Text document for network. Created hostname, kapital sudo user, and set ips for dhcp01 & dhcp02 


# 4/5/24

Gavin
- Set up WAN connections and pfsense. Systems that are configured properly should have internet. 
- Starting getting systems on the domain, w1 w2 mgmt01 are all on the domain
- DC1 is signed in on mgmt01

# 4/6/24

Dylan
- Configured dfs02
- Set up DNS forward and reverse lookup zones

Gavin
- Added new pages for all the vmnames that will display their settings and system configurations
- Configured docker01
- Did more work on PlantText (code below)
- Configured DC1,DC2,DFS1, and DFS2 firewalls to allow pings and responses from other systems on the network.  

Tim
- Configured DNS servers on DC01 and 02
- Installed remote server administration tools on management and added DC boxes to managed servers
- Created domain admin and user
- Configured dfs01

# 4/9/24

Dylan
- Configured mgmt02 (ip, internet, hostname, user, etc)
- Added mgmt02 to lookup zones on mgmt01

Gavin
- Joined Util to the domain
- Assigned to work on DHCP and figure out how to set up a backup
- Configured DHCP and is running. Is working but need to fix failover

Tim
- Set up redundant domain controller on dc2
- Working on network configs for dfs2


# 4/13/24

Dylan
- Created deployer accounts on docker and util. Added sys265 file to both.

Gavin
- Redundant DHCP is set up and working, tested with ether or down and still produced IPs to systems
- Updates PlantText Map
- Started work on group policy for deliverable 7 and 8

Tim
- Set up deployer users on dhcp boxes and mgmt02.
- Created sshkeys for the mgmt02 box and set up passwordless ssh and elevation
- Started working on ansible galaxy. I installed a webmin from https://galaxy.ansible.com/ui/standalone/roles/AlbanAndrieu/webmin/install/, but I'm getting a lot of syntax errors from the yml file. May have to pick a different webmin to install

# 4/14/24

Dylan
- Created Linux-Admins Group

Gavin
- Fixed up mind map and added pictures
- Created group policy to enforce a screensaver on mgmt01, wks01, and wks02
- Docker has been installed

Tim
- Finally got ansible playbook to work, switched to Avery Luther's webmin role (yes, that took 2 hours)
- https://github.com/Avery-Luther/Rocky_ansible_webmin_role

# 4/15/24

Dylan
- Created linux admins group on AD
- Verified it works on util

Gavin
- Started creating mediawiki docker file. Is up and running however is not finding the database. 
- Will look into how to access the database in order to get the proper setup into it

Timothy
- Got Webmin open for Docker01

# 4/16/24

Dylan
- Created remote desktop GPO between wks1 and wks2
- Verified in works and updated the documentation in rvtm
- Created a dfs share folder to allow files to move whenever someone logs into wks
- GPO for dfs share is set up

Gavin
- Worked on docker

Timothy
- Attempted to install OpenSSH on Windows (attempted being the operative word)
- Created playbook for adding a new Linux user

# 4/20/24

Dylan
- Updated documentation on DFS share
- DFS is set up and working

Gavin
- Still trying to get docker to work

Timothy
- Ran playbook to install new users on webmin grouped boxes from mgmt02
- Cleaning up documentation

# 4/22/24

Gavin
- Dropped mediawiki and created a dokuwiki docker instead. Website is up and running along with some customization. 
- Fixed formatting errors in the rvtm page

Timothy
- Completed all requirements for installation of packages remotely via ansible

# 4/23/24

Timothy
- Added new domain admin via ansible-playbook

# 4/25/24

Gavin
- Added descriptions and did the last planttext map