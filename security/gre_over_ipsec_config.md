
# GRE Over IPSec configuration
Due to packet tracer limitations in configuring GRE over IPSec  ,in this lab we have configured a gre tunnel simulating a remote branch vpn connection from the head office.The steps below give a theoretical guide on how to configure GRE over IPSec on real cisco devices/GNS3/EVE-NG to ensure that our traffic is encrypeted

## WHY GRE over IPSec 

GRE can encapsulate several types of traffic such as unicast (eg some ospf traffic), multicast, broadcast, and MPLS. However, GRE does not provide any type of protection for the transmitted payload.
Internet Protocol Security (IPsec) provides confidentiality, integrity, and authentication to the payloads transmitted through IPsec tunnels. However, IPsec can function only with IP packets.
The GRE over IPsec feature allows for the flexibility of using GRE along with the security of IPsec. GRE
Encapsulates the packets. IPsec encrypts the packets and transports them through an IPsec tunnel.

## GRE over IPsec configuration

## 🚀 STEP 1 — Create GRE Tunnel Interface

### **HQ Router**

```
interface Tunnel0
 ip address 172.16.0.1 255.255.255.252
 tunnel source 10.0.0.1
 tunnel destination 10.0.0.2
```

### **Branch Router**

```
interface Tunnel0
 ip address 172.16.0.2 255.255.255.252
 tunnel source 10.0.0.2
 tunnel destination 10.0.0.1
```

---

## 🚀 STEP 2 — ISAKMP (Phase 1)

Both routers:

```
#create isakmp policy

crypto isakmp policy 10
 encr aes
 hash sha
 authentication pre-share
 group 2
 lifetime 86400

#Preshared key 
crypto isakmp key cisco123 address 10.0.0.0 255.255.255.252
```

---

## 🚀 STEP 3 — IPsec Transform Set (Phase 2)

Both routers:

```
crypto ipsec transform-set MYSET esp-aes esp-sha-hmac
 mode transport
```

GRE over IPSec **must be transport mode**, NOT tunnel mode.

---

## 🚀 STEP 4 — Crypto ACL: Protect GRE packets

HQ Router:

```
ip access-list extended CRYPTO
 permit gre host 10.0.0.1 host 10.0.0.2
```

Branch Router:

```
ip access-list extended CRYPTO
 permit gre host 10.0.0.2 host 10.0.0.1
```

VERY IMPORTANT:
We encrypt **GRE** packets, **NOT** LAN traffic.
(GRE handles LAN traffic, IPsec encrypts GRE.)

---

## 🚀 STEP 5 — Crypto Map

HQ Router:

```
crypto map CMAP 10 ipsec-isakmp
 set peer 10.0.0.2
 set transform-set MYSET
 match address CRYPTO
```

Branch Router:

```
crypto map CMAP 10 ipsec-isakmp
 set peer 10.0.0.1
 set transform-set MYSET
 match address CRYPTO
```

Apply crypto map to the WAN interface:

HQ:

```
interface g0/1
 crypto map CMAP
```

Branch:

```
interface g0/1
 crypto map CMAP
```

---

## 🚀 STEP 6 — Run OSPF over the tunnel


Run OSPF on the tunnel only (not the WAN (10.0.0.0/30)).

HQ Router:

```
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
```

Branch Router:

```
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
```

OSPF will now carry:

✔ All VLAN SVIs
✔ All branch networks
✔ All HQ networks
✔ Securely using GRE/IPsec

---

## 🚀 STEP 7 — Verification

#### Tunnel up?

```
show interface tunnel0
```

Expected:

```
Tunnel0 is up, line protocol is up
```

---

#### OSPF neighbor?

```
show ip ospf neighbor
```

Expected:

```
FULL/DR on Tunnel0
```

---

### IPsec Phase 1 SA?

```
show crypto isakmp sa
```

Expected:

```
QM_IDLE
```

---

### IPsec Phase 2 SA?

```
show crypto ipsec sa
```

Packet counters must increment as you ping through the tunnel.

---


We have created:

✔ GRE Tunnel
✔ IPsec Encryption
✔ OSPF passing through encrypted tunnel
✔ Full routing between HQ and Branch VLANs