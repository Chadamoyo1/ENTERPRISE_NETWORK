
# Addressing Sheet - VLANs,Subnets and SVIs 
## Head Office VLANS

### IT Support VLAN (Vlan10)
#### Subnet - 192.168.10.0/26
#### SVI - 192.168.10.1/26

### HR VLAN (Vlan20)
#### Subnet - 192.168.10.64/26
#### SVI - 192.168.10.65/26

### Staff VLAN (Vlan30)
#### Subnet - 192.168.10.128/26
#### SVI - 192.168.10.129 

## Branch office VLANs
### HR VLAN (Vlan10)
#### Subnet - 192.168.20.0/26
#### SVI - 192.168.10.1/26

### IT Support VLAN (Vlan20)
#### Subnet - 192.168.20.64/26
#### SVI - 192.168.10.65/26

### Staff VLAN (Vlan30)
#### Subnet - 192.168.20.128/26
#### SVI - 192.168.10.129 

## Point to Point links subnets

### Head office Router    Branch Office Router (GRE Tunnel)
* 172.16.0.0/30
### Head office Router   Branch Office Router
* 10.0.0.0/30
### Head office Router    Head office Layer 3 switch 
* 10.0.0.4/30
### Branch office Router t  Branch Office Layer 3 Switch
* 10.0.0.8/30
### Head office Layer 3 switch   ASA Firewall
* 10.0.0.12/30


