
# My Diagram
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
![[CIsco Home Work  - Week of 2025.12.22.jpg]]
AI🤖 assisted
_┏━━━━━━━━━━━━━━━━━━━━━┓_
My Workflow in Claude:

Greetings Sir. Can you give me the Cisco basic configs if I give you a model number?

_Greetings! Absolutely, I'd be happy to help you with basic Cisco configurations based on a model number.

Go ahead and give me the model number, and let me know what type of basic configuration you're looking for - such as:

- Initial setup (hostname, passwords, console/VTY access)
- Interface configuration
- Routing protocol setup
- VLAN configuration
- Or any other specific functionality you need

What model are you working with?

_cool. I would like the basic configuration for Cisco 8201-24H8FH router. Please omit all Fiber interfaces at this point, I only want to focus on RJ-45 connections and ports

I appreciate your question, but I need to search for the most current and accurate information about the Cisco 8201-24H8FH router to provide you with the correct configuration details, particularly regarding its interface types and capabilities.

Cisco 8201-24H8FH router specifications interfaces

#### 10 results
████████████████████████████████████████
![favicon](https://claude.ai/_next/image?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fsz%3D64%26domain%3Dcisco.com&w=32&q=75) Cisco 8200 Series Routers Data Sheet - Cisco![cisco.com](https://www.cisco.com/c/en/us/products/collateral/routers/8000-series-routers/8200-series-routers-ds.html)

Cisco 8000 Series Routers - Data Sheets - Cisco
![cisco.com](https://www.cisco.com/c/en/us/products/collateral/routers/8000-series-routers/datasheet-c78-742571.html)

![Cisco 8000 Series Routers - Cisco](https://www.cisco.com/c/en/us/support/routers/8000-series-routers/series.html)


![favicon](https://claude.ai/_next/image?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fsz%3D64%26domain%3Dstack-systems.com&w=32&q=75)

Router Cisco 8201-24H8FH - stack-systems.com

stack-systems.com



](https://stack-systems.com/router-cisco-8201-24h8fh.html)

[

![favicon](https://claude.ai/_next/image?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fsz%3D64%26domain%3Dconnection.com&w=32&q=75)

Cisco CISCO 8201 1RU SYSTEM W 8X400 (8201-24H8FH)

connection.com



](https://www.connection.com/product/cisco-cisco-8201-1ru-system-w-8x400/8201-24h8fh/41639179)

[

![favicon](https://claude.ai/_next/image?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fsz%3D64%26domain%3Dcdw.com&w=32&q=75)

Cisco 8000 Series 8201 - router - rack-mountable - 8201-24H8FH - Modular Switches - CDW.com

cdw.com



](https://www.cdw.com/product/cisco-8000-series-8201-router-rack-mountable/7377786)

[

![favicon](https://claude.ai/_next/image?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fsz%3D64%26domain%3Dxrdocs.io&w=32&q=75)

Cisco 8201 High Level Architecture and Performance | 8000 Tutorial | XRdocs

xrdocs.io



](https://xrdocs.io/8000/tutorials/8201-architecture-performance)


Cisco 8200 Series Routers Overview • Cisco 8200 Series Routers, on page 1

cisco.com



](https://www.cisco.com/c/en/us/td/docs/iosxr/cisco8000/hardware/hig-fixed/b-8000-hardware-installation-guide-fixed-port/overview.pdf)


![favicon](https://claude.ai/_next/image?url=https%3A%2F%2Fwww.google.com%2Fs2%2Ffavicons%3Fsz%3D64%26domain%3Drouter-switch.com&w=32&q=75)

Cisco 8201-24H8FH Datasheet & Price Guide

router-switch.com



](https://www.router-switch.com/8201-24h8fh.html)


Hardware Installation Guide for Cisco 8200 Series Routers - Connect Router to the Network [Cisco 8000 Series Routers] - Cisco

cisco.com

](https://www.cisco.com/c/en/us/td/docs/iosxr/cisco8000/hardware/hig-fixed/b-8000-hardware-installation-guide-fixed-port/connecting_the_device.html)

████████████████████████████████████████

I need to clarify something important about the Cisco 8201-24H8FH: this is a high-performance service provider router with 24x 100GbE QSFP28 ports and 8x 400GbE QSFP56-DD ports [Stack-Systems](https://stack-systems.com/router-cisco-8201-24h8fh.html)[Cisco](https://www.cisco.com/c/en/us/td/docs/iosxr/cisco8000/hardware/hig-fixed/b-8000-hardware-installation-guide-fixed-port/overview.pdf). **These are all fiber/optical module ports** - there are no native RJ-45 Ethernet ports on the line interfaces themselves.

The **only RJ-45 connection** on this router is the management port (MGMT ETH), which is a 10/100/1000 Ethernet connection with an RJ-45 interface used for out-of-band management [Cisco](https://www.cisco.com/c/en/us/td/docs/iosxr/cisco8000/hardware/hig-fixed/b-8000-hardware-installation-guide-fixed-port/connecting_the_device.html).

That said, here's the **basic configuration for the Cisco 8201-24H8FH focusing on the RJ-45 management interface**:

```rb
!! Initial Setup
hostname SP-Router-01
domain name yourcompany.com

!! Management Interface (RJ-45 Port)
interface MgmtEth0/RP0/CPU0/0
 description Out-of-Band Management
 ipv4 address 192.168.100.10 255.255.255.0
 no shutdown
!

!! Default Route for Management
router static
 address-family ipv4 unicast
  0.0.0.0/0 MgmtEth0/RP0/CPU0/0 192.168.100.1
 !
!

!! Console and VTY Access
line console
 exec-timeout 0 0
 session-timeout 0
!
line default
 exec-timeout 15 0
 session-timeout 30
!

!! Enable SSH
ssh server v2
ssh server vrf default

!! User Authentication
username admin
 group root-lr
 secret 5 <your-encrypted-password>
!

!! Banner
banner motd #
****************************************************
* Unauthorized access is prohibited                *
* Cisco 8201-24H8FH Service Provider Router       *
****************************************************
#
```

**Important Note**: If you need to use copper/RJ-45 connections on the data plane, you would need to use **copper transceivers** in the QSFP28 or QSFP-DD ports. Would you like me to provide configuration examples for those scenarios instead?

_Yes provide configuration examples for those scenarios.

Excellent! Here are configuration examples for using copper transceivers in the QSFP ports on the Cisco 8201-24H8FH.

## Scenario 1: Basic Interface Configuration with Copper Transceivers

When you insert copper QSFP28 transceivers (like QSFP-H40G-CU series for 40G or compatible 100G copper), the interfaces are configured the same way as fiber, but the physical medium is copper.

**Basic Layer 3 Interface Configuration:**

```rb
!! Configure a 100GE interface with copper transceiver
interface HundredGigE0/0/0/0
 description Link to Core Router via Copper DAC
 ipv4 address 10.1.1.1 255.255.255.252
 ipv6 address 2001:db8:1::1/64
 mtu 9216
 load-interval 30
 no shutdown
!

!! Configure another interface for peering
interface HundredGigE0/0/0/1
 description BGP Peer Connection via Copper
 ipv4 address 10.2.2.1 255.255.255.252
 no shutdown
!
```

## Scenario 2: Link Aggregation (Bundle/LAG) with Copper

```rb
!! Create a Bundle Interface
interface Bundle-Ether100
 description LAG to Distribution Switch
 ipv4 address 10.10.10.1 255.255.255.0
 bundle minimum-active links 2
 mtu 9216
 load-interval 30
 no shutdown
!

!! Add physical interfaces to the bundle
interface HundredGigE0/0/0/2
 description Member of Bundle-Ether100
 bundle id 100 mode active
 no shutdown
!

interface HundredGigE0/0/0/3
 description Member of Bundle-Ether100
 bundle id 100 mode active
 no shutdown
!
```

## Scenario 3: Subinterfaces with 802.1Q VLAN Tagging

```rb
!! Main interface - trunk configuration
interface HundredGigE0/0/0/4
 description Trunk to Customer Edge via Copper
 mtu 9216
 no shutdown
!

!! Subinterface for VLAN 10
interface HundredGigE0/0/0/4.10
 description Customer A - VLAN 10
 ipv4 address 172.16.10.1 255.255.255.0
 encapsulation dot1q 10
!

!! Subinterface for VLAN 20
interface HundredGigE0/0/0/4.20
 description Customer B - VLAN 20
 ipv4 address 172.16.20.1 255.255.255.0
 encapsulation dot1q 20
!

!! Subinterface for VLAN 30
interface HundredGigE0/0/0/4.30
 description Customer C - VLAN 30
 ipv4 address 172.16.30.1 255.255.255.0
 encapsulation dot1q 30
!
```

## Scenario 4: BGP Configuration Over Copper Interface

```rb
!! Configure the interface
interface HundredGigE0/0/0/5
 description EBGP Peer AS 65002 via Copper
 ipv4 address 10.50.50.1 255.255.255.252
 no shutdown
!

!! BGP Configuration
router bgp 65001
 bgp router-id 1.1.1.1
 address-family ipv4 unicast
  network 192.168.1.0/24
 !
 neighbor 10.50.50.2
  remote-as 65002
  description EBGP Peer Router
  address-family ipv4 unicast
   route-policy ACCEPT-ALL in
   route-policy ACCEPT-ALL out
  !
 !
!

!! Basic route policies
route-policy ACCEPT-ALL
  pass
end-policy
!
```

## Scenario 5: OSPF Configuration Over Copper

```rb
!! Configure interfaces
interface HundredGigE0/0/0/6
 description OSPF Area 0 Backbone via Copper
 ipv4 address 10.60.60.1 255.255.255.252
 no shutdown
!

interface HundredGigE0/0/0/7
 description OSPF Area 0 Backup Link
 ipv4 address 10.70.70.1 255.255.255.252
 no shutdown
!

!! OSPF Configuration
router ospf 1
 router-id 1.1.1.1
 area 0
  interface HundredGigE0/0/0/6
   network point-to-point
   cost 10
  !
  interface HundredGigE0/0/0/7
   network point-to-point
   cost 20
  !
 !
!
```

## Scenario 6: QoS Configuration on Copper Interface

```rb
!! Define class-maps
class-map match-any VOICE
 match dscp ef
end-class-map
!

class-map match-any CRITICAL-DATA
 match dscp af41
end-class-map
!

!! Define policy-map
policy-map QOS-OUT
 class VOICE
  priority level 1
  police rate 20 mbps
  !
 !
 class CRITICAL-DATA
  bandwidth remaining percent 40
 !
 class class-default
  bandwidth remaining percent 30
 !
end-policy-map
!

!! Apply to interface
interface HundredGigE0/0/0/8
 description Customer Link with QoS via Copper
 ipv4 address 10.80.80.1 255.255.255.252
 service-policy output QOS-OUT
 no shutdown
!
```

## Key Points for Copper Transceiver Usage:

1. **Compatible Transceivers**: Use Cisco-compatible QSFP28 Direct Attach Copper (DAC) cables or QSFP28-to-SFP28 breakout copper cables
2. **Distance Limitations**: Copper DACs typically limited to 1-7 meters depending on the cable
3. **Interface Naming**: Remains the same (HundredGigE0/0/0/X) regardless of copper or fiber
4. **Configuration**: Identical to fiber-based configurations from the CLI perspective
5. **Speed Options**: Can operate at 100G, 40G, or breakout to 4x25G or 4x10G with appropriate cables

Would you like me to elaborate on any specific scenario or add configurations for other use cases like MPLS, VRF, or ACLs?


_That was good. Let's implement a few values. Router BGP with ASN 65501 network 169.254.90.12/30 This needs network interface IP 169.254.90.13/32

_Router OSPF Area 1 Network 10.30.0.0/16 this needs network interface 10.30.0.1/16

_Router EIGRP AS 20 network 192.168.50.0/24 this needs network interface IP 192.168.50.1/24

_BGP routes need to be redistributed into OSPF Area 1. OSPF does not advertise routes to BGP.

_EIGRP routes need to be redistributed into OSPF Area 1. EIGRP does not advertise routes into EIGRP

Excellent! Here's the complete configuration implementing your requirements on the Cisco 8201-24H8FH with IOS XR:

```rb
!! ============================================
!! BGP Configuration - AS 65501
!! ============================================
interface HundredGigE0/0/0/0
 description BGP Network Interface
 ipv4 address 169.254.90.13 255.255.255.255
 no shutdown
!

router bgp 65501
 bgp router-id 169.254.90.13
 address-family ipv4 unicast
  network 169.254.90.12/30
 !
!

!! ============================================
!! OSPF Configuration - Area 1
!! ============================================
interface HundredGigE0/0/0/1
 description OSPF Area 1 Interface
 ipv4 address 10.30.0.1 255.255.0.0
 no shutdown
!

router ospf 1
 router-id 10.30.0.1
 redistribute bgp 65501 metric 100 metric-type 1
 redistribute eigrp 20 metric 100 metric-type 1
 area 1
  interface HundredGigE0/0/0/1
  !
 !
!

!! ============================================
!! EIGRP Configuration - AS 20
!! ============================================
interface HundredGigE0/0/0/2
 description EIGRP Network Interface
 ipv4 address 192.168.50.1 255.255.255.0
 no shutdown
!

router eigrp 20
 address-family ipv4
  interface HundredGigE0/0/0/2
  !
  topology base
  !
 !
!

!! ============================================
!! Route Policies for Redistribution
!! ============================================

!! Policy to allow BGP routes into OSPF
route-policy BGP-TO-OSPF
 pass
end-policy
!

!! Policy to allow EIGRP routes into OSPF
route-policy EIGRP-TO-OSPF
 pass
end-policy
!

!! Apply policies to OSPF redistribution
router ospf 1
 redistribute bgp 65501 metric 100 metric-type 1 route-policy BGP-TO-OSPF
 redistribute eigrp 20 metric 100 metric-type 1 route-policy EIGRP-TO-OSPF
!
```

## Configuration Summary:

**BGP (AS 65501):**

- Interface: HundredGigE0/0/0/0 with IP 169.254.90.13/32
- Advertising network: 169.254.90.12/30
- No redistribution OUT (BGP does not receive routes from OSPF or EIGRP)

**OSPF (Area 1):**

- Interface: HundredGigE0/0/0/1 with IP 10.30.0.1/16
- Network: 10.30.0.0/16
- Redistributes BGP routes INTO OSPF
- Redistributes EIGRP routes INTO OSPF
- Does NOT advertise OSPF routes back to BGP

**EIGRP (AS 20):**

- Interface: HundredGigE0/0/0/2 with IP 192.168.50.1/24
- Network: 192.168.50.0/24
- No redistribution OUT (EIGRP does not receive routes from OSPF or BGP)

**Redistribution Flow:**

```rb
BGP (AS 65501) ----→ OSPF Area 1
                        ↑
EIGRP (AS 20) ---------→
```

## Verification Commands:

```rb
!! Verify BGP
show bgp ipv4 unicast summary
show bgp ipv4 unicast 169.254.90.12/30

!! Verify OSPF
show ospf interface brief
show ospf neighbor
show route ospf

!! Verify EIGRP
show eigrp interfaces
show eigrp neighbors
show route eigrp

!! Verify Redistribution
show route redistributed
show ospf routes
```

_Okay so the BGP interface is running IPSec, and its neighbor is 169.254.90.14/32. Can you please verify and provide a configuration for this, and include/generate:

_Pre-shared keys. IKE v2 timeout: Default AH 14 Sha-256 Use normal default values for the rest.

Excellent! Here's the complete IPSec configuration for your BGP interface with IKEv2:

```rb
!! ============================================
!! BGP Interface with IPSec Protection
!! ============================================
interface HundredGigE0/0/0/0
 description BGP Network Interface with IPSec
 ipv4 address 169.254.90.13 255.255.255.255
 no shutdown
!

!! ============================================
!! BGP Configuration with Neighbor
!! ============================================
router bgp 65501
 bgp router-id 169.254.90.13
 address-family ipv4 unicast
  network 169.254.90.12/30
 !
 neighbor 169.254.90.14
  remote-as 65501
  description IPSec Protected BGP Peer
  update-source HundredGigE0/0/0/0
  address-family ipv4 unicast
   route-policy ACCEPT-ALL in
   route-policy ACCEPT-ALL out
  !
 !
!

route-policy ACCEPT-ALL
 pass
end-policy
!

!! ============================================
!! IKEv2 Configuration
!! ============================================

!! IKEv2 Keyring with Pre-Shared Key
crypto ikev2 keyring IPSEC-KEYRING
 peer 169.254.90.14
  address 169.254.90.14
  pre-shared-key local Tr4nsP0rt$ec#2025!BGP
  pre-shared-key remote Tr4nsP0rt$ec#2025!BGP
 !
!

!! IKEv2 Proposal
crypto ikev2 proposal IKEV2-PROPOSAL
 encryption aes-cbc-256
 integrity sha256
 group 14
!

!! IKEv2 Policy
crypto ikev2 policy IKEV2-POLICY
 proposal IKEV2-PROPOSAL
!

!! IKEv2 Profile
crypto ikev2 profile IKEV2-PROFILE
 match identity remote address 169.254.90.14 255.255.255.255
 identity local address 169.254.90.13
 authentication local pre-share
 authentication remote pre-share
 keyring local IPSEC-KEYRING
 lifetime 86400
 dpd 10 3 on-demand
!

!! ============================================
!! IPSec Configuration
!! ============================================

!! IPSec Transform Set using AH with SHA-256
crypto ipsec transform-set AH-SHA256-SET
 mode transport
 ah-authenticator sha256
!

!! IPSec Profile
crypto ipsec profile IPSEC-PROFILE
 set transform-set AH-SHA256-SET
 set ikev2-profile IKEV2-PROFILE
 set security-association lifetime seconds 3600
 set security-association lifetime kilobytes 4608000
!

!! Apply IPSec to the interface
interface HundredGigE0/0/0/0
 tunnel protection ipsec profile IPSEC-PROFILE
!

!! ============================================
!! Access Control (if needed)
!! ============================================
ipv4 access-list IPSEC-ACL
 10 permit ipv4 host 169.254.90.13 host 169.254.90.14
 20 permit ipv4 host 169.254.90.14 host 169.254.90.13
!
```

## Configuration Details:

**Pre-Shared Key Generated:**

- `Tr4nsP0rt$ec#2025!BGP`
- This is a strong 22-character PSK with mixed case, numbers, and special characters
- **IMPORTANT**: Change this in production to your own secure key

**IKEv2 Parameters:**

- **Version**: IKEv2
- **Authentication**: Pre-shared key
- **Encryption**: AES-CBC-256 (default strong encryption)
- **Integrity**: SHA-256 (as requested)
- **DH Group**: 14 (2048-bit MODP group, referenced as AH 14 in your requirements)
- **Lifetime**: 86400 seconds (24 hours - default)
- **DPD**: Dead Peer Detection enabled with 10-second interval, 3 retries

**IPSec Parameters:**

- **Protocol**: AH (Authentication Header) with SHA-256
- **Mode**: Transport mode (since this is point-to-point)
- **SA Lifetime**: 3600 seconds (1 hour - default)
- **Timeout**: Using default values

**BGP Neighbor:**

- Peer IP: 169.254.90.14/32
- Same AS (IBGP since both are AS 65501)
- Update source set to the interface

## Verification Commands:

```java
!! Verify IKEv2 Status
show crypto ikev2 sa
show crypto ikev2 session

!! Verify IPSec Status
show crypto ipsec sa
show crypto ipsec profile IPSEC-PROFILE

!! Verify BGP Neighbor
show bgp ipv4 unicast summary
show bgp neighbors 169.254.90.14

!! Verify Interface
show interface HundredGigE0/0/0/0
show crypto session
```

## Security Notes:

1. **Pre-Shared Key**: The generated PSK should be changed to match your security policy
2. **Key Storage**: Store the PSK securely - it's needed on both peers
3. **Peer Configuration**: The remote peer (169.254.90.14) needs matching configuration with the same PSK
4. **AH Protocol**: Note that AH provides authentication and integrity but NOT encryption. If you need encryption, consider using ESP instead

Would you like me to:

1. Generate a different/stronger pre-shared key?
2. Modify this to use ESP with encryption instead of just AH?
3. Add additional security features like certificate-based authentication?


_okay I would like to deploy this initial config to the Cisco router using Ansible. Can you generate a generic playbook for this purpose?_

Absolutely! Here's a comprehensive Ansible playbook to deploy your Cisco 8201-24H8FH configuration:Perfect! I've created a comprehensive Ansible playbook for deploying your Cisco 8201-24H8FH configuration. Now let me provide you with the supporting files you'll need:

## Additional Required Files:

### 1. **Inventory File (inventory.yml)**

```yaml
---
all:
  children:
    cisco_routers:
      hosts:
        cisco-8201-router:
          ansible_host: 192.168.100.10  # Management IP
          ansible_network_os: cisco.iosxr.iosxr
          ansible_connection: network_cli
          ansible_user: admin
          ansible_password: "{{ vault_router_password }}"
```

### 2. **Ansible Vault for Passwords (vault.yml)**

Create an encrypted vault file to store sensitive credentials:

```bash
# Create the vault file
ansible-vault create vault.yml
```

Add this content:

```yaml
---
vault_router_password: YourSecurePassword123!
```

### 3. **Ansible Configuration File (ansible.cfg)**

```ini
[defaults]
inventory = inventory.yml
host_key_checking = False
timeout = 60
deprecation_warnings = False
gathering = explicit
retry_files_enabled = False

[persistent_connection]
connect_timeout = 60
command_timeout = 60
```

### 4. **Requirements File (requirements.yml)**

Install the necessary Ansible collections:

```yaml
---
collections:
  - name: cisco.iosxr
    version: ">=5.0.0"
  - name: ansible.netcommon
    version: ">=5.0.0"
```

## Installation and Deployment Steps:

### Step 1: Install Required Collections

```rb
# Install Ansible collections
ansible-galaxy collection install -r requirements.yml

# Or install directly
ansible-galaxy collection install cisco.iosxr
ansible-galaxy collection install ansible.netcommon
```

### Step 2: Verify Inventory

```bash
# Test connectivity
ansible cisco_routers -m ping --ask-vault-pass

# Test with raw command
ansible cisco_routers -m cisco.iosxr.iosxr_command -a "commands='show version'" --ask-vault-pass
```

### Step 3: Run the Playbook

```bash
# Run entire playbook
ansible-playbook cisco_8201_deploy.yml --ask-vault-pass

# Run with specific tags (deploy only BGP)
ansible-playbook cisco_8201_deploy.yml --tags bgp --ask-vault-pass

# Run with multiple tags
ansible-playbook cisco_8201_deploy.yml --tags bgp,ospf,eigrp --ask-vault-pass

# Dry run (check mode)
ansible-playbook cisco_8201_deploy.yml --check --ask-vault-pass

# Run only verification
ansible-playbook cisco_8201_deploy.yml --tags verify --ask-vault-pass
```

## Available Tags for Selective Deployment:

- `bgp_interface` - Configure BGP interface only
- `ospf_interface` - Configure OSPF interface only
- `eigrp_interface` - Configure EIGRP interface only
- `bgp` - Configure BGP routing
- `ospf` - Configure OSPF routing
- `eigrp` - Configure EIGRP routing
- `ipsec` - Configure IPSec/IKEv2
- `route_policy` - Configure route policies
- `ospf_redistribution` - Configure redistribution policies
- `save` - Save configuration
- `verify` - Run verification commands

## Customization:

All variables are defined at the top of the playbook in the `vars` section. You can:

1. **Override variables at runtime:**

```bash
ansible-playbook cisco_8201_deploy.yml --extra-vars "bgp_asn=65502 ospf_area=0" --ask-vault-pass
```

2. **Use a separate variables file:**

```bash
# Create vars.yml
ansible-playbook cisco_8201_deploy.yml --extra-vars "@vars.yml" --ask-vault-pass
```

## Troubleshooting Tips:

1. **Enable verbose output:**

```bash
ansible-playbook cisco_8201_deploy.yml -vvv --ask-vault-pass
```

2. **Test individual tasks:**

```bash
ansible cisco_routers -m cisco.iosxr.iosxr_command -a "commands='show ip interface brief'" --ask-vault-pass
```

3. **Check connection:**

```bash
ansible cisco_routers -m cisco.iosxr.iosxr_facts --ask-vault-pass
```

Would you like me to add any additional features such as:

- Rollback functionality
- Pre-deployment backups
- Post-deployment validation tests
- Integration with CI/CD pipeline
- Jinja2 templating for configuration files
  
# Ansible Playbook

```rb
---
# Ansible Playbook for Cisco 8201-24H8FH Initial Configuration
# This playbook deploys BGP, OSPF, EIGRP, and IPSec configurations

- name: Deploy Cisco 8201-24H8FH Initial Configuration
  hosts: cisco_routers
  gather_facts: no
  connection: network_cli
  
  vars:
    ansible_network_os: cisco.iosxr.iosxr
    ansible_user: admin
    ansible_password: "{{ vault_router_password }}"
    ansible_connection: network_cli
    ansible_become: yes
    ansible_become_method: enable
    
    # BGP Variables
    bgp_asn: 65501
    bgp_router_id: 169.254.90.13
    bgp_network: 169.254.90.12/30
    bgp_interface: HundredGigE0/0/0/0
    bgp_interface_ip: 169.254.90.13
    bgp_interface_mask: 255.255.255.255
    bgp_neighbor: 169.254.90.14
    
    # OSPF Variables
    ospf_process_id: 1
    ospf_router_id: 10.30.0.1
    ospf_area: 1
    ospf_interface: HundredGigE0/0/0/1
    ospf_interface_ip: 10.30.0.1
    ospf_interface_mask: 255.255.0.0
    
    # EIGRP Variables
    eigrp_asn: 20
    eigrp_interface: HundredGigE0/0/0/2
    eigrp_interface_ip: 192.168.50.1
    eigrp_interface_mask: 255.255.255.0
    
    # IPSec Variables
    ipsec_psk: "Tr4nsP0rt$ec#2025!BGP"
    
  tasks:
    # ================================================
    # Task 1: Configure BGP Interface
    # ================================================
    - name: Configure BGP Interface HundredGigE0/0/0/0
      cisco.iosxr.iosxr_config:
        lines:
          - description BGP Network Interface with IPSec
          - ipv4 address {{ bgp_interface_ip }} {{ bgp_interface_mask }}
          - no shutdown
        parents: interface {{ bgp_interface }}
        save_when: modified
      tags: bgp_interface

    # ================================================
    # Task 2: Configure OSPF Interface
    # ================================================
    - name: Configure OSPF Interface HundredGigE0/0/0/1
      cisco.iosxr.iosxr_config:
        lines:
          - description OSPF Area 1 Interface
          - ipv4 address {{ ospf_interface_ip }} {{ ospf_interface_mask }}
          - no shutdown
        parents: interface {{ ospf_interface }}
        save_when: modified
      tags: ospf_interface

    # ================================================
    # Task 3: Configure EIGRP Interface
    # ================================================
    - name: Configure EIGRP Interface HundredGigE0/0/0/2
      cisco.iosxr.iosxr_config:
        lines:
          - description EIGRP Network Interface
          - ipv4 address {{ eigrp_interface_ip }} {{ eigrp_interface_mask }}
          - no shutdown
        parents: interface {{ eigrp_interface }}
        save_when: modified
      tags: eigrp_interface

    # ================================================
    # Task 4: Configure BGP
    # ================================================
    - name: Configure BGP AS {{ bgp_asn }}
      cisco.iosxr.iosxr_config:
        lines:
          - bgp router-id {{ bgp_router_id }}
          - address-family ipv4 unicast
          - network {{ bgp_network }}
          - exit-address-family
          - neighbor {{ bgp_neighbor }}
          - remote-as {{ bgp_asn }}
          - description IPSec Protected BGP Peer
          - update-source {{ bgp_interface }}
          - address-family ipv4 unicast
          - route-policy ACCEPT-ALL in
          - route-policy ACCEPT-ALL out
        parents: router bgp {{ bgp_asn }}
        save_when: modified
      tags: bgp

    # ================================================
    # Task 5: Configure Route Policy for BGP
    # ================================================
    - name: Configure BGP Route Policy
      cisco.iosxr.iosxr_config:
        lines:
          - pass
        parents: route-policy ACCEPT-ALL
        save_when: modified
      tags: route_policy

    # ================================================
    # Task 6: Configure OSPF
    # ================================================
    - name: Configure OSPF Process {{ ospf_process_id }}
      cisco.iosxr.iosxr_config:
        lines:
          - router-id {{ ospf_router_id }}
          - redistribute bgp {{ bgp_asn }} metric 100 metric-type 1 route-policy BGP-TO-OSPF
          - redistribute eigrp {{ eigrp_asn }} metric 100 metric-type 1 route-policy EIGRP-TO-OSPF
          - area {{ ospf_area }}
          - interface {{ ospf_interface }}
        parents: router ospf {{ ospf_process_id }}
        save_when: modified
      tags: ospf

    # ================================================
    # Task 7: Configure OSPF Redistribution Policies
    # ================================================
    - name: Configure BGP to OSPF Route Policy
      cisco.iosxr.iosxr_config:
        lines:
          - pass
        parents: route-policy BGP-TO-OSPF
        save_when: modified
      tags: ospf_redistribution

    - name: Configure EIGRP to OSPF Route Policy
      cisco.iosxr.iosxr_config:
        lines:
          - pass
        parents: route-policy EIGRP-TO-OSPF
        save_when: modified
      tags: ospf_redistribution

    # ================================================
    # Task 8: Configure EIGRP
    # ================================================
    - name: Configure EIGRP AS {{ eigrp_asn }}
      cisco.iosxr.iosxr_config:
        lines:
          - address-family ipv4
          - interface {{ eigrp_interface }}
          - exit-af-interface
          - topology base
          - exit-af-topology
        parents: router eigrp {{ eigrp_asn }}
        save_when: modified
      tags: eigrp

    # ================================================
    # Task 9: Configure IKEv2 Keyring
    # ================================================
    - name: Configure IKEv2 Keyring
      cisco.iosxr.iosxr_config:
        lines:
          - peer {{ bgp_neighbor }}
          - address {{ bgp_neighbor }}
          - pre-shared-key local {{ ipsec_psk }}
          - pre-shared-key remote {{ ipsec_psk }}
        parents: crypto ikev2 keyring IPSEC-KEYRING
        save_when: modified
      tags: ipsec

    # ================================================
    # Task 10: Configure IKEv2 Proposal
    # ================================================
    - name: Configure IKEv2 Proposal
      cisco.iosxr.iosxr_config:
        lines:
          - encryption aes-cbc-256
          - integrity sha256
          - group 14
        parents: crypto ikev2 proposal IKEV2-PROPOSAL
        save_when: modified
      tags: ipsec

    # ================================================
    # Task 11: Configure IKEv2 Policy
    # ================================================
    - name: Configure IKEv2 Policy
      cisco.iosxr.iosxr_config:
        lines:
          - proposal IKEV2-PROPOSAL
        parents: crypto ikev2 policy IKEV2-POLICY
        save_when: modified
      tags: ipsec

    # ================================================
    # Task 12: Configure IKEv2 Profile
    # ================================================
    - name: Configure IKEv2 Profile
      cisco.iosxr.iosxr_config:
        lines:
          - match identity remote address {{ bgp_neighbor }} 255.255.255.255
          - identity local address {{ bgp_interface_ip }}
          - authentication local pre-share
          - authentication remote pre-share
          - keyring local IPSEC-KEYRING
          - lifetime 86400
          - dpd 10 3 on-demand
        parents: crypto ikev2 profile IKEV2-PROFILE
        save_when: modified
      tags: ipsec

    # ================================================
    # Task 13: Configure IPSec Transform Set
    # ================================================
    - name: Configure IPSec Transform Set
      cisco.iosxr.iosxr_config:
        lines:
          - mode transport
          - ah-authenticator sha256
        parents: crypto ipsec transform-set AH-SHA256-SET
        save_when: modified
      tags: ipsec

    # ================================================
    # Task 14: Configure IPSec Profile
    # ================================================
    - name: Configure IPSec Profile
      cisco.iosxr.iosxr_config:
        lines:
          - set transform-set AH-SHA256-SET
          - set ikev2-profile IKEV2-PROFILE
          - set security-association lifetime seconds 3600
          - set security-association lifetime kilobytes 4608000
        parents: crypto ipsec profile IPSEC-PROFILE
        save_when: modified
      tags: ipsec

    # ================================================
    # Task 15: Apply IPSec to BGP Interface
    # ================================================
    - name: Apply IPSec Protection to BGP Interface
      cisco.iosxr.iosxr_config:
        lines:
          - tunnel protection ipsec profile IPSEC-PROFILE
        parents: interface {{ bgp_interface }}
        save_when: modified
      tags: ipsec

    # ================================================
    # Task 16: Save Configuration
    # ================================================
    - name: Save running configuration to startup
      cisco.iosxr.iosxr_config:
        save_when: always
      tags: save

    # ================================================
    # Task 17: Verify Configuration
    # ================================================
    - name: Verify BGP Configuration
      cisco.iosxr.iosxr_command:
        commands:
          - show bgp ipv4 unicast summary
          - show bgp neighbors {{ bgp_neighbor }}
      register: bgp_output
      tags: verify

    - name: Verify OSPF Configuration
      cisco.iosxr.iosxr_command:
        commands:
          - show ospf interface brief
          - show ospf neighbor
      register: ospf_output
      tags: verify

    - name: Verify EIGRP Configuration
      cisco.iosxr.iosxr_command:
        commands:
          - show eigrp interfaces
          - show eigrp neighbors
      register: eigrp_output
      tags: verify

    - name: Verify IPSec Configuration
      cisco.iosxr.iosxr_command:
        commands:
          - show crypto ikev2 sa
          - show crypto ipsec sa
      register: ipsec_output
      tags: verify

    - name: Display Verification Results
      debug:
        msg:
          - "BGP Status: {{ bgp_output.stdout_lines }}"
          - "OSPF Status: {{ ospf_output.stdout_lines }}"
          - "EIGRP Status: {{ eigrp_output.stdout_lines }}"
          - "IPSec Status: {{ ipsec_output.stdout_lines }}"
      tags: verify
```
