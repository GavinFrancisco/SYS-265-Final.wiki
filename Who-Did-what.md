# 4/2/2024

Dylan
- Set up firewall LAN IP, created hostname and configured IP for DC01, set passwords for Administrator on DC01 and MGMT, Created Domain Forest on DC01 - "Kapital.local"

Gavin
- Working on Plant Text document for network. Created hostname, kapital sudo user, and set ips for dhcp01 & dhcp02 

```
@startuml

title DDOS Kapital's network map

nwdiag {
  TheWeb [shape = cloud];
  TheWeb -- fw01  
  network Lan-Connections{
    group stations{
      color = "orange"
      fw01 [shape = square, address=172.16.1.2]
      wks01 [shape = square, address= .101,description = "172.16.1.101\nwks01-kapital\nWindows 10"]
      wks02 [shape = square, address= .102,description = "172.16.1.102\nwks02-kapital\nWindows 10"] 
      mgmt01 [shape = square, address = .14,description = "172.16.1.14\nmgmt01-kapital\nWindows Server 2019"]
      dc01 [shape = square, address = .12,description = "172.16.1.12\dc01-kapital\nWindows Server 2019"]
      dc02 [shape = square, address = .13,description = "172.16.1.13\dc02-kapital\nWindows Server 2019"]
      dhcp01 [shape = square, address = .10,description = "172.16.1.10\dhcp01-kapital\nCentOS 7"]
      dhcp02 [shape = square, address = .11,description = "172.16.1.11\dhcp02-kapital\nCentOS 7"]
    }
  }
}

@enduml
```

Tim
- Created hostnames, local admins, and configured the temporary IPs for MGMT, WKS01, WKS02, and DC02

***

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
```
@startuml

title DDOS Kapital's network map

nwdiag {
  TheWeb [shape = cloud];
  TheWeb -- fw01  
  network Active-Directory{
    group stations{
      color = "orange"
      fw01 [address=172.16.1.2]
      mgmt01 [description = "172.16.1.14\nmgmt01-kapital\nWindows Server 2019"]
      dc01 [description = "172.16.1.12\ndc01-kapital\nWindows Server 2019"]
      dc02 [description = "172.16.1.13\ndc02-kapital\nWindows Server 2019"]
      DFS1 []
      DFS2 []
    }
  }
  network DHCP{
    mgmt01 []
    group dhcp{
      color = "lightblue"
      dhcp01 [shape = square,description = "172.16.1.10\ndhcp01-kapital\nCentOS 7"]
      dhcp02 [shape = square,description = "172.16.1.11\ndhcp02-kapital\nCentOS 7"]
    }
  }
  network Work-stations{
    dhcp01 []
    dhcp02 []
    group workstations{
      color = "lightgreen"
      wks01 [shape = square,description = "172.16.1.101\nwks01-kapital\nWindows 10"]
      wks02 [shape = square,description = "172.16.1.102\nwks02-kapital\nWindows 10"] 
    }
  }
}

@enduml
```

Tim
- Configured DNS servers on DC01 and 02
- Installed remote server administration tools on management and added DC boxes to managed servers
- Created domain admin and user
- Configured dfs01

# 4/7/2024

```
@startuml

title DDOS Kapital's network map

nwdiag {
  TheWeb [shape = cloud];
  TheWeb -- fw01  
  network Active-Directory{
    group stations{
      color = "orange"
      fw01 [address=172.16.1.2]
      mgmt01 [description = "172.16.1.14\nmgmt01-kapital\nWindows Server 2019"]
      mgmt02 []
      dc01 [description = "172.16.1.12\ndc01-kapital\nWindows Server 2019"]
      dc02 [description = "172.16.1.13\ndc02-kapital\nWindows Server 2019"]
      DFS1 [description = "172.16.1.16\ndfs01-kapital\nWindows Server 2019"]
      DFS2 [description = "172.16.1.17\ndfs02-kapital\nWindows Server 2019"]
    }
  }
  network Programs{
    mgmt02 []
    group program{
      util []
      docker []
    }
  }
  network DHCP{
    mgmt01 []
    group dhcp{
      color = "lightblue"
      dhcp01 [shape = square,description = "172.16.1.10\ndhcp01-kapital\nCentOS 7"]
      dhcp02 [shape = square,description = "172.16.1.11\ndhcp02-kapital\nCentOS 7"]
    }
  }
  
  network Work-stations{
    dhcp01 []
    dhcp02 []
    group workstations{
      color = "lightgreen"
      wks01 [shape = square,description = "172.16.1.101\nwks01-kapital\nWindows 10"]
      wks02 [shape = square,description = "172.16.1.102\nwks02-kapital\nWindows 10"] 
    }
  }
}

@enduml
```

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
```
@startuml

title DDOS Kapital's network map

nwdiag {
  TheWeb [shape = cloud];
  TheWeb -- fw01  
  network Active-Directory{
    group stations{
      color = "orange"
      fw01 [description="LAN IP: 172.16.1.2\nWAN IP: 10.0.17.25\nHostName: fw01.Kapital.local"]
      mgmt01 [description = "IP: 172.16.1.14\nHostName: mgmt01-kapital\nOSWindows Server 2019"]
      mgmt02 [description = "IP: 172.16.1.151\nHostName: mgmt02-kapital\nUbuntu Linux"]
      dc01 [description = "IP: 172.16.1.12\nHostName: dc01-kapital\nWindows Server 2019"]
      dc02 [description = "IP: 172.16.1.13\nHostName: dc02-kapital\nWindows Server 2019"]
    }
  }
  network Programs{
    mgmt02 []
    group program{
      color = "gray"
      util [description = "IP: 172.16.1.15\nHostName: util-kapital\nCentOS 7"]
      docker [description = "IP: 172.16.1.5\nHostName: docker01-kapital\nCentOS 7\nServices: Docker"]
    }
  }
  network DHCP{
    mgmt02 []
    group dhcp{
      color = "lightblue"
      dhcp01 [shape = square,description = "IP: 172.16.1.10\nHostName: dhcp01-kapital\nCentOS 7\nServices: DHCP"]
      dhcp02 [shape = square,description = "IP: 172.16.1.11\nHostName: dhcp02-kapital\nCentOS 7\nServices: DHCP"]
    }
  }
  
  network FileServers{
    mgmt01 []
    group FileServer{
      color = "DarkGreen"
      DFS1 [description = "IP: 172.16.1.16\nHostName: dfs01-kapital\nWindows Server 2019"]
      DFS2 [description = "IP: 172.16.1.17\nHostName: dfs02-kapital\nWindows Server 2019"]
    }
  }
  
  network Work-stations{
    dhcp01 []
    dhcp02 []
    group workstations{
      color = "lightgreen"
      wks01 [shape = square,description = "IP: 172.16.1.103 (DHCP)\nHostName: wks01-kapital\nWindows 10"]
      wks02 [shape = square,description = "IP: 172.16.1.100 (DHCP)\nHostName: wks02-kapital\nWindows 10"] 
    }
  }
}

@enduml
```

Tim
- Set up deployer users on dhcp boxes and mgmt02.
- Created sshkeys for the mgmt02 box and set up passwordless ssh and elevation
- Started working on ansible galaxy. I installed a webmin from https://galaxy.ansible.com/ui/standalone/roles/AlbanAndrieu/webmin/install/, but I'm getting a lot of syntax errors from the yml file. May have to pick a different webmin to install

# 4/14/24

Dylan
- 

Gavin
- Fixed up mind map and added pictures
- Created group policy to enforce a screensaver on mgmt01, wks01, and wks02

Tim
- 