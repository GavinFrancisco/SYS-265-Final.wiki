# 4/2/24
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

# 4/6/24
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

# 4/7/24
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
# 4/13/24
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

# 4/14/24
```
@startuml

title DDOS Kapital's network map

!include <office/Servers/application_server>
!include <office/Servers/database_server>

nwdiag {
  TheWeb [shape = cloud];
  TheWeb -- fw01  
  network Active-Directory{
    group stations{
      color = "orange"
      fw01 [description = "LAN IP: 172.16.1.2\nWAN IP: 10.0.17.25\nHostName: fw01.Kapital.local"]
      mgmt01 [description = "<$database_server>\nIP: 172.16.1.14\nHostName: mgmt01-kapital\nOSWindows Server 2019"]
      mgmt02 [description = "<$database_server>\nIP: 172.16.1.151\nHostName: mgmt02-kapital\nUbuntu Linux"]
      dc01 [description = "<$database_server>\nIP: 172.16.1.12\nHostName: dc01-kapital\nWindows Server 2019"]
      dc02 [description = "<$database_server>\nIP: 172.16.1.13\nHostName: dc02-kapital\nWindows Server 2019"]
    }
  }
  network Programs{
    mgmt02 []
    group program{
      color = "gray"
      util [description = "<$application_server>\nIP: 172.16.1.15\nHostName: util-kapital\nCentOS 7"]
      docker [description = "<$application_server>\nIP: 172.16.1.5\nHostName: docker01-kapital\nCentOS 7\nServices: Docker"]
    }
  }
  network DHCP{
    mgmt02 []
    group dhcp{
      color = "lightblue"
      dhcp01 [shape = square,description = "<$database_server>\nIP: 172.16.1.10\nHostName: dhcp01-kapital\nCentOS 7\nServices: DHCP"]
      dhcp02 [shape = square,description = "<$database_server>\nIP: 172.16.1.11\nHostName: dhcp02-kapital\nCentOS 7\nServices: DHCP"]
    }
  }
  
  network FileServers{
    mgmt01 []
    group FileServer{
      color = "DarkGreen"
      DFS1 [description = "<$database_server>\nIP: 172.16.1.16\nHostName: dfs01-kapital\nWindows Server 2019"]
      DFS2 [description = "<$database_server>\nIP: 172.16.1.17\nHostName: dfs02-kapital\nWindows Server 2019"]
    }
  }
  
  network Work-stations{
    dhcp01 []
    dhcp02 []
    group workstations{
      color = "lightgreen"
      wks01 [shape = square,description = "<$application_server>\nIP: 172.16.1.103 (DHCP)\nHostName: wks01-kapital\nWindows 10"]
      wks02 [shape = square,description = "<$application_server>\nIP: 172.16.1.100 (DHCP)\nHostName: wks02-kapital\nWindows 10"] 
    }
  }
}

@enduml
```

# 4/22/24
```
@startuml

title DDOS Kapital's network map


!include <office/Servers/application_server>
!include <office/Servers/database_server>

nwdiag {
  TheWeb [shape = cloud];
  TheWeb -- fw01  
  network Active-Directory{
    group stations{
      color = "orange"
      fw01 [description = "LAN IP: 172.16.1.2\nWAN IP: 10.0.17.25\nHostName: fw01.Kapital.local\nServices: pfSense"]
      mgmt01 [description = "<$database_server>\nIP: 172.16.1.14\nHostName: mgmt01-kapital\nOSWindows Server 2019\nServices: Window's server manager"]
      mgmt02 [description = "<$database_server>\nIP: 172.16.1.151\nHostName: mgmt02-kapital\nUbuntu Linux\nServices: Ansible"]
      dc01 [description = "<$database_server>\nIP: 172.16.1.12\nHostName: dc01-kapital\nWindows Server 2019"]
      dc02 [description = "<$database_server>\nIP: 172.16.1.13\nHostName: dc02-kapital\nWindows Server 2019"]
    }
  }
  network Programs{
    mgmt02 []
    group program{
      color = "gray"
      util [description = "<$application_server>\nIP: 172.16.1.15\nHostName: util-kapital\nCentOS 7\nServices: Ansible"]
      docker [description = "<$application_server>\nIP: 172.16.1.5\nHostName: docker01-kapital\nCentOS 7\nServices: Docker = Dokuwiki"]
    }
  }
  network DHCP{
    mgmt01 []
    mgmt02 []
    group dhcp{
      color = "lightblue"
      dhcp01 [shape = square,description = "<$database_server>\nIP: 172.16.1.10\nHostName: dhcp01-kapital\nCentOS 7\nServices: DHCP"]
      dhcp02 [shape = square,description = "<$database_server>\nIP: 172.16.1.11\nHostName: dhcp02-kapital\nCentOS 7\nServices: DHCP"]
    }
  }
  
  network FileServers{
    mgmt01 []
    group FileServer{
      color = "DarkGreen"
      DFS1 [description = "<$database_server>\nIP: 172.16.1.16\nHostName: dfs01-kapital\nWindows Server 2019\nServices: Window's File sharing"]
      DFS2 [description = "<$database_server>\nIP: 172.16.1.17\nHostName: dfs02-kapital\nWindows Server 2019\nServices: Window's File sharing"]
    }
  }
  
  network Work-stations{
    dhcp01 []
    dhcp02 []
    group workstations{
      color = "lightgreen"
      wks01 [shape = square,description = "<$application_server>\nIP: 172.16.1.103 (DHCP)\nHostName: wks01-kapital\nWindows 10"]
      wks02 [shape = square,description = "<$application_server>\nIP: 172.16.1.100 (DHCP)\nHostName: wks02-kapital\nWindows 10"] 
    }
  }
}

@enduml
```

# 4/25/2024
```
@startuml

title DDOS Kapital's network map


!include <office/Servers/application_server>
!include <office/Servers/database_server>

nwdiag {
  TheWeb [shape = cloud];
  TheWeb -- fw01  
  network Active-Directory{
    group stations{
      color = "orange"
      fw01 [description = "<$database_server>\nLAN IP: 172.16.1.2\nWAN IP: 10.0.17.25\nHostName: fw01.Kapital.local\nServices: pfSense"]
      mgmt01 [description = "<$database_server>\nIP: 172.16.1.14\nHostName: mgmt01-kapital\nOSWindows Server 2019\nServices: Window's server manager"]
      mgmt02 [description = "<$database_server>\nIP: 172.16.1.151\nHostName: mgmt02-kapital\nUbuntu Linux\nServices: Ansible"]
      dc01 [description = "<$database_server>\nIP: 172.16.1.12\nHostName: dc01-kapital\nWindows Server 2019"]
      dc02 [description = "<$database_server>\nIP: 172.16.1.13\nHostName: dc02-kapital\nWindows Server 2019"]
    }
  }
  network Programs{
    mgmt02 []
    group program{
      color = "gray"
      util [description = "<$application_server>\nIP: 172.16.1.15\nHostName: util-kapital\nCentOS 7\nServices: Ansible"]
      docker [description = "<$application_server>\nIP: 172.16.1.5\nHostName: docker01-kapital\nCentOS 7\nServices: Docker/ Ansible"]
    }
  }
  network DHCP{
    mgmt01 []
    mgmt02 []
    group dhcp{
      color = "lightblue"
      dhcp01 [shape = square,description = "<$database_server>\nIP: 172.16.1.10\nHostName: dhcp01-kapital\nCentOS 7\nServices: DHCP / Ansible"]
      dhcp02 [shape = square,description = "<$database_server>\nIP: 172.16.1.11\nHostName: dhcp02-kapital\nCentOS 7\nServices: DHCP / Ansible"]
    }
  }
  
  network FileServers{
    mgmt01 []
    group FileServer{
      color = "DarkGreen"
      DFS1 [description = "<$database_server>\nIP: 172.16.1.16\nHostName: dfs01-kapital\nWindows Server 2019\nServices: Window's File sharing"]
      DFS2 [description = "<$database_server>\nIP: 172.16.1.17\nHostName: dfs02-kapital\nWindows Server 2019\nServices: Window's File sharing"]
    }
  }
  
  network Work-stations{
    dhcp01 []
    dhcp02 []
    group workstations{
      color = "lightgreen"
      wks01 [shape = square,description = "<$application_server>\nIP: 172.16.1.103 (DHCP)\nHostName: wks01-kapital\nWindows 10"]
      wks02 [shape = square,description = "<$application_server>\nIP: 172.16.1.100 (DHCP)\nHostName: wks02-kapital\nWindows 10"] 
    }
  }
}

@enduml
```