# Lab build notes — bridging real VMs into a GNS3 firewalled zone

The interesting engineering part of this lab is connecting **real Windows Server
virtual machines** (Active Directory + Certificate Authority, running in VMware
Workstation) into an **emulated GNS3 network**, in such a way that their traffic is
forced through the FortiGate firewall. This mirrors how a real datacenter puts its
servers in a dedicated, firewalled segment.

## The problem

- The GNS3 network (routers, switch, FortiGate) runs inside the **GNS3 VM** (a Linux
  appliance under VMware, using QEMU/KVM).
- The AD servers are **separate VMware VMs**.
- If the servers sit on the same virtual network as the GNS3 VM's management
  interface, their traffic **bypasses the firewall** — no segmentation.

## The design

A dedicated **host-only virtual switch** (VMnet) is used only for the SERVERS zone:

```
VMware host
 ├─ VMnet1  (management)  ── GNS3 VM  eth0  (10.10.10.254, out-of-band)
 ├─ (bridged)             ── GNS3 VM  eth1  (Internet uplink)
 └─ VMnet2  (SERVERS)     ── GNS3 VM  eth2
                          ── AD DS  (10.10.50.10)
                          ── AD CS  (10.10.50.11)
```

Inside GNS3, a **Cloud node** bound to the GNS3 VM's `eth2` interface is linked to
FortiGate **port3**. Result: anything on the SERVERS VMnet reaches the rest of the
lab **only** through FortiGate `port3` (10.10.50.1), where policies apply.

## Steps

1. **VMware** — move the AD DS and AD CS VMs to a dedicated host-only `VMnet2`.
2. **GNS3 VM** — add a third NIC on `VMnet2` (becomes `eth2`); keep `eth0` on the
   management net and `eth1` bridged for Internet. (Right-size the GNS3 VM RAM so the
   AD VMs also fit on a 16 GB host.)
3. **GNS3** — add a **Cloud** node *on the GNS3 VM server*, keep only `eth2`, and link
   it to FortiGate `port3`.
4. **FortiGate** — configure `port3` as the SERVERS gateway (`10.10.50.1/24`).
5. **Servers** — set static IPs on the SERVERS subnet, gateway = FortiGate `port3`.
6. **Policies** — allow `USERS → SERVERS` (NAT disabled, so the DC sees the real client
   IP for Kerberos) and `SERVERS → Internet` (NAT enabled). Everything else stays
   deny-by-default.

## Verification

- `PC (USERS) → PC (USERS)` — same-VLAN reachability: **OK**
- `PC → gateway → Internet` — full path through FortiGate + edge router PAT: **OK**
- `PC (USERS) → host in another VLAN` without a policy: **blocked** (segmentation proven)
- `PC (USERS) → AD DS (SERVERS)` — allowed only by the explicit policy, firewalled

## RAM budget (16 GB host)

| VM | RAM |
|----|-----|
| GNS3 VM (FortiGate + Cisco + switch + endpoints) | 6 GB |
| AD DS (Domain Controller) | 2 GB |
| AD CS (Certificate Authority) | 2 GB |
| Host OS + tools | ~4-6 GB |

Running one AD VM at a time keeps plenty of headroom; both together still fit.
