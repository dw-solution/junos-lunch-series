SSR 7.2.3 Install Notes for the Week 2 Lab

Built: 26 October 2026, GNS3 server 2.2.59, project LunchLab-W02-Juniper-SSR
Image: SSR-7.2.3-8.r2.el9.x86_64.ibu-v1.iso
Template: Juniper-SSR-7.2.3 (16 GB RAM, 6 vCPU, six virtio-net-pci adapters, empty100G.qcow2, boot order CD then disk)

Install

The installer runs on the serial console with no interaction needed. It shows the install options (FIPS 140-3 disabled, cloud-init enabled), counts down 30 seconds, writes the image to the 100 GB disk, and offers Esc to reboot or Enter to shut down; left alone it shuts down after 30 seconds. About three minutes per node. Do not press Esc at that prompt: with the CD first in the boot order, a reboot starts the installer again.

After the install, stop the node, set its boot priority to disk only, and remove the CD image (node properties boot_priority c, cdrom_image empty), then start it.

First Boot

The node boots Oracle Linux Server 9.8 with the SSR 7.2.3 package already installed. Default shell login t128 / 128tRoutes; the Linux admin account, whose shell is the PCLI, is admin / 128Tadmin.

An un-initialized 7.2 node starts in Mist-managed mode: it renames the NICs ge-0-0 to ge-0-5, builds a br-128 bridge with 192.168.128.1/24 on ge-0-1, and logs DEVICE REGISTERED WITH MIST CLOUD: Attempting to connect every ten seconds. Nothing in the lab depends on that address; the initializer replaces this mode.

Interface Identity

GNS3 3.0 attaches every adapter behind a PCI bridge, so the addresses differ from the 2.2 build. On GNS3 3.0.6, adapter EthernetN is 0000:02:0N.0 (Ethernet1 is 0000:02:01.0, Ethernet2 is 0000:02:02.0) and the kernel still names it ge-0-N. A configuration carrying the 2.2 addresses leaves highway stuck in starting with "Device 0000:00:05.0 is not a network interface" in highway.log. The table below is the 2.2.59 layout, kept for anyone still on 2.2.

| GNS3 adapter | Kernel name | PCI address | MAC (pinned in the project) |
| Ethernet0 | ge-0-0 | 0000:00:03.0 | 52:54:00:02:<node>0:00 |
| Ethernet1 | ge-0-1 | 0000:00:04.0 | 52:54:00:02:<node>0:01 |
| Ethernet2 | ge-0-2 | 0000:00:05.0 | 52:54:00:02:<node>0:02 |
| Ethernet3 to Ethernet5 | ge-0-3 to ge-0-5 | 0000:00:06.0 to 0000:00:08.0 | 52:54:00:02:<node>0:03 to :05 |

<node> is 1 for the conductor, 2 for SSR1, 3 for SSR2. Identical on all three nodes.

Management Addressing

Set from the t128 shell on ge-0-0 before initializing (the conductor's address ends .17, SSR1 .18, SSR2 .19):

    sudo nmcli con mod 'System ge-0-0' ipv4.method manual ipv4.addresses 203.0.113.17/28 ipv6.method disabled connection.autoconnect yes
    sudo ip addr add 203.0.113.17/28 dev ge-0-0

The nmcli change writes /etc/sysconfig/network-scripts/ifcfg-ge-0-0, which carries the address across reboots.

Initialize

Stop the SSR service first (sudo systemctl stop 128T); the initializer refuses to run while it is up. The admin-password value must be a SHA-512 crypt hash, not a plain password. The lab hash is the one for Juniper123.

Conductor:

    sudo initialize128t -p '{"node-role": "conductor", "node-name": "node1", "router-name": "Conductor", "admin-password": "<hash>"}'

SSR1 and SSR2 (router-name SSR1 or SSR2):

    sudo initialize128t -p '{"node-role": "combo", "node-name": "node1", "router-name": "SSR1", "admin-password": "<hash>", "conductor": {"primary": {"ip": "203.0.113.17"}}}'

Then sudo systemctl enable --now 128T. The initializer did not change the Linux admin password; admin / 128Tadmin still opens the PCLI.

On the conductor, also run sudo systemctl disable --now 128T-mist-agent. It keeps retrying the Mist cloud and floods the console.

Conductor Firewall

The conductor's firewalld zone t128 allows salt-master (4505 and 4506), SSH on 930, and HTTPS, but at boot ge-0-0 lands in the drop zone, so routers cannot reach the conductor. Move it at runtime and permanently:

    sudo firewall-cmd --zone=drop --remove-interface=ge-0-0
    sudo firewall-cmd --zone=t128 --add-interface=ge-0-0
    sudo firewall-cmd --permanent --zone=t128 --change-interface=ge-0-0

Conductor Configuration

The conductor's factory default carries a Mist-style router with forwarding device interfaces and an internet service route, which a conductor node rejects. In the PCLI: restore config factory-default, load conductor.pcli, delete device interfaces bootstrapper and ge-0-0 to ge-0-5 and service route internet-route-ge-0-0 from router Conductor, validate, commit. Do not give the conductor node an asset-id; it pulls in that asset's hardware interfaces.

Peering

A neighborhood's topology defaults to spoke, and two spokes never form an adjacency, so the WAN neighborhood is set to mesh on both routers. Once the routers peer, the conductor generates peer service routes and refuses the commit until each service names a security policy; both services use internal.

Verified on GNS3 3.0.6, 21 December 2026: peer SSR1 to SSR2 up on wan-intf, and H1 (203.0.113.74) pings H2 (203.0.113.106) with TTL 62.

Outside Access

No step needed internet access. The routers onboarded to the conductor over the isolated 203.0.113.16/28 segment with no repository, license, or Mist reachability. The validate warnings about missing software-access credentials only matter for upgrades.

Assets

| Router | Asset ID |
| Conductor | SN1f347d76-ab95-44fb-80f6-34498c945c83 |
| SSR1 | f76b6a5c-aac9-4210-8fd8-cc6c6e4598e7 |
| SSR2 | aa50b5a4-dbd9-476f-b7fe-85b2a1c99bf8 |

These are fixed by the installed disks in the base images below; a fresh install from the ISO produces new ones, which replace the asset-id values for SSR1 and SSR2 in the conductor configuration.

Base Images

The lab ships as three base images, one per SSR node, so the installation and initialization above happen once per GNS3 server rather than once per engineer. The published project carries no SSR software; each node is a linked clone of its image, so every engineer who imports it gets a private copy that boots at the start state.

To make the images: bring the installed lab to the start state (configs/start/conductor.pcli), shut each SSR down from its own shell with sudo shutdown -h now so the disks are clean, then flatten each node's disk, which GNS3 keeps as a layer over empty100G.qcow2, into a standalone compressed image:

    qemu-img convert -c -p -O qcow2 <node disk>/hda_disk.qcow2 SSR-7.2.3-W02-SSR1.qcow2

Upload the three images to the server and make three templates, each a copy of Juniper-SSR-7.2.3 with its own image as the disk, no CD image, boot priority disk only, and linked clones on. The week 2 project's three SSR nodes use those templates.

Built 21 December 2026 from the October disks, on GNS3 3.0.6:

| Image | Size | SHA-256 |
| SSR-7.2.3-W02-Conductor.qcow2 | 4,375,445,504 bytes | df147fc615e75a1554bf62077bad21e25db23231b11f519b555e765dfecb4967 |
| SSR-7.2.3-W02-SSR1.qcow2 | 5,162,270,720 bytes | 72b41792487f7dcafbb871f6b6a5a24e34dede722322bbd92c91075aa13461f1 |
| SSR-7.2.3-W02-SSR2.qcow2 | 5,236,129,792 bytes | 50fd0bc10c581de2217e6193fda4c60f692d0aaa95aec646983ae05d8c7ad6c8 |

Verified: the published project (11 KB, no images) imported as a new project booted to the start state with both routers Synchronized three minutes after start, and the runbook's 25 lines brought the peer up and let H1 reach H2. A second server can take these three files as they are, or build its own from the ISO; a fresh install gets new asset IDs, which replace the asset-id values for SSR1 and SSR2 in the conductor configuration.
