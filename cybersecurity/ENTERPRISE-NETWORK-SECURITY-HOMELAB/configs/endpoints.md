# Endpoint addressing

## VPCS (GNS3)
    PC1 (USERS):  ip 192.168.10.11/24 192.168.10.1
    PC2 (USERS):  ip 192.168.10.12/24 192.168.10.1
    AdminWS    :  ip 192.168.20.11/24 192.168.20.1

## Kali (RED-TEAM VLAN 30) - set statically inside Kali
    Address : 192.168.30.10/24
    Gateway : 192.168.30.1
    DNS     : 10.10.10.10   (only reachable when a policy allows it)

## Windows Server - AD DS (Domain Controller + DNS)
    Address : 10.10.10.10/24
    Gateway : 10.10.10.254
    DNS     : 127.0.0.1
    Domain  : lab.local

## Windows Server - AD CS (Enterprise CA)
    Address : 10.10.10.11/24
    Gateway : 10.10.10.254
    DNS     : 10.10.10.10
    Role    : AD Certificate Services (Enterprise Root CA)

## DMZ web server (Ubuntu + Docker)
    Address : 172.16.50.10/24
    Gateway : 172.16.50.1
    Apps    : DVWA (8080), OWASP Juice Shop (3000)
