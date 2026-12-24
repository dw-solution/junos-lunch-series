Junos Lunch Series

Hands-on labs from a working lunch series for network engineers, one hour a day. Each week is a self-contained Graphical Network Simulator-3 (GNS3) lab with a runbook that walks every step and shows the output you should expect, so you can rebuild the whole thing on your own. The weeks build on each other and are meant to be taken in order; they carry no fixed dates, so work through them at whatever pace suits you.

Weeks

| Week | Topic | Folder | Project file |
|---|---|---|---|
| 1 | Junos Operations: CLI, changing safely, interfaces, switching with IRB, static routing | [week-01-junos-operations](week-01-junos-operations) | [Release week-01](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-01) |
| 2 | Juniper Session Smart Router (SSR): conductor, tenants, services, service routes, reading sessions, a missing policy | [week-02-juniper-ssr](week-02-juniper-ssr) | [Release week-02](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-02) |
| 3 | IS-IS: adjacencies, the link-state database, an MTU mismatch, steering with metrics | [week-03-is-is](week-03-is-is) | [Release week-03](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-03) |
| 4 | MPLS, part 1 of 2: family mpls, LDP labels and inet.3, an RSVP-TE LSP on a strict path, a path that cannot exist | [week-04-mpls-part-1](week-04-mpls-part-1) | [Release week-04](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-04) |
| 5 | MPLS, part 2 of 2: Segment Routing on IS-IS, labels from the SRGB, removing LDP and RSVP, TI-LFA backups, a link that fails under load | [week-05-mpls-part-2](week-05-mpls-part-2) | [Release week-05](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-05) |
| 6 | MP-BGP, part 1 of 2: a route reflector, a VRF per customer, RD and RT, the two-label stack over Segment Routing, a route target that does not match | [week-06-mp-bgp-part-1](week-06-mp-bgp-part-1) | [Release week-06](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-06) |
| 7 | MP-BGP, part 2 of 2: route targets as policy, two customers on one prefix, hub and spoke, an extranet, a route target that leaks and strands at once | [week-07-mp-bgp-part-2](week-07-mp-bgp-part-2) | [Release week-07](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-07) |
| 8 | Segment Routing in depth: node and adjacency SIDs, segment lists, Flexible Algorithm, steering a customer by color onto the lowest delay path, TI-LFA repair labels | [week-08-segment-routing](week-08-segment-routing) | [Release week-08](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-08) |

Every week's lab was built and every check in it passed before its folder and release were published. Two further sessions in the series are taught on site with real equipment and have no lab here.

What You Need

GNS3 3.0 (built and tested on 3.0.6), server and client, on a Linux server or the GNS3 VM that can run QEMU virtual machines under Kernel-based Virtual Machine (KVM) acceleration. The projects are GNS3 3.0 exports and will not import into GNS3 2.2; upgrade both the server and the client before importing. The Juniper nodes start with -cpu host, so a GNS3 VM needs nested virtualization turned on in its hypervisor.

Images. Download these from Juniper with a Juniper account; they are licensed by Juniper and are not included here. Place each one on the GNS3 server under exactly the filename shown, because an imported project finds its disks by filename and will not start a node whose image is missing or renamed.

| Image file | Weeks | Notes |
|---|---|---|
| vJunos-router-25.4R1.12.qcow2 | 1, 3 to 8 | Every router in the Junos weeks |
| vJunos-switch-25.4R1.12.qcow2 | 1 | The switch on the week 1 switching day |
| SSR-7.2.3-W02-Conductor.qcow2, SSR-7.2.3-W02-SSR1.qcow2, SSR-7.2.3-W02-SSR2.qcow2 | 2 | Not a download: SSR 7.2.3 installed and initialized at the week 2 start state, built once per GNS3 server (see Week 2 images below) |
| SSR-7.2.3-8.r2.el9.x86_64.ibu-v1.iso | 2 | The SSR 7.2.3 installer, needed once to build the three week 2 images |
| empty100G.qcow2 | 2 | Blank 100 GB disk the SSR installer writes to; create it with qemu-img create -f qcow2 empty100G.qcow2 100G |

The hosts in every lab are GNS3's built-in Virtual PC Simulator (VPCS), and week 2 also uses the built-in Ethernet switch; neither needs an image.

Templates. Create these before importing, named exactly as shown, so the nodes match your server's templates:

| Template name | Image | Memory | vCPUs | Adapters | Adapter type | QEMU options |
|---|---|---|---|---|---|---|
| vJunos-router 25.4R1.12 | vJunos-router-25.4R1.12.qcow2 | 5120 MB | 4 | 17 | virtio-net-pci | -serial mon:stdio -nographic -smbios type=1,product=VM-VMX,family=lab -cpu host |
| vJunos-switch-25.4R1.12 | vJunos-switch-25.4R1.12.qcow2 | 5120 MB | 4 | 11 | virtio-net-pci | -serial mon:stdio -nographic -smbios type=1,product=VM-VEX -cpu host |
| Juniper-SSR-7.2.3 | empty100G.qcow2 | 16384 MB | 6 | 6 | virtio-net-pci | -cpu host |
| Juniper-SSR-7.2.3-W02-Conductor | SSR-7.2.3-W02-Conductor.qcow2 | 16384 MB | 6 | 6 | virtio-net-pci | -cpu host |
| Juniper-SSR-7.2.3-W02-SSR1 | SSR-7.2.3-W02-SSR1.qcow2 | 16384 MB | 6 | 6 | virtio-net-pci | -cpu host |
| Juniper-SSR-7.2.3-W02-SSR2 | SSR-7.2.3-W02-SSR2.qcow2 | 16384 MB | 6 | 6 | virtio-net-pci | -cpu host |

On every template set the disk interface to virtio, the console to telnet, and the action on close to power off. The Juniper-SSR-7.2.3 template is only for building the week 2 images: attach the SSR ISO as its CD and set the boot order to CD then disk. The three W02 templates have no CD, boot from disk only, and use linked clones, so every engineer who imports week 2 gets a private copy of each router layered over the shared image. The week 2 configuration names each SSR network interface by its Peripheral Component Interconnect (PCI) address, and GNS3 3.0 places the adapters behind a PCI bridge (adapter N at 0000:02:0N.0) where 2.2 did not, which is one more reason week 2 needs GNS3 3.0.

Week 2 images. Juniper's SSR software cannot be published here, and installing and initializing three SSR nodes takes time no lunch session has, so week 2 runs on three images built once per GNS3 server and shared by everyone who uses it. Build them from the SSR ISO by following [week-02-juniper-ssr/install-notes.md](week-02-juniper-ssr/install-notes.md): install SSR on three nodes from the Juniper-SSR-7.2.3 template, initialize them as the conductor, SSR1, and SSR2, load the start configuration, shut each one down cleanly, and flatten each disk into its image. If your team already has a server with the images, copy the three files from it instead; they are the same for every engineer.

Server size. Every node in a week runs at once. Plan for at least this much free memory and these processor threads on the GNS3 server, plus headroom for the host itself. On the validated builds each vJunos router held about two host threads even when idle, and each SSR router about three and a half, because its forwarding plane polls its interfaces. The core weeks therefore need a server of about 24 threads; on a smaller one, boots and commits are slower but still finish:

| Week | Nodes | Memory for the Juniper nodes | Host threads, roughly |
|---|---|---|---|
| 1 | 4 vJunos-router, 1 vJunos-switch, 3 VPCS | 25 GB | 10 |
| 2 | 3 SSR, 2 VPCS, 1 Ethernet switch | 48 GB | 8 |
| 3 to 6 | 10 vJunos-router, 4 VPCS | 50 GB | 20 |
| 7 and 8 | 11 vJunos-router, 5 VPCS | 55 GB | 22 |

Getting a Lab Running

1. Download the week's .gns3project file from its release.
2. In GNS3, choose File, Import portable project, and select it.
3. Start all nodes, then wait about five minutes before logging in; the login prompt appears before the forwarding plane is ready. SSR nodes take longer to bring their services up.
4. Open the runbook in the week's folder and follow it from day 1.

Logins

These logins exist only in these labs, which never connect to anything outside themselves.

| Node | Where | Username | Password |
|---|---|---|---|
| vJunos-router and vJunos-switch | Console | lab | Juniper123 |
| vJunos-router and vJunos-switch | Console, root | root | Juniper123 |
| SSR conductor and routers | Linux shell | t128 | 128tRoutes |
| SSR conductor and routers | Programmable Command Line Interface (PCLI) | admin | 128Tadmin |
| VPCS hosts | Console | none | none |

The SSR logins are the factory defaults and are left that way on purpose, so nothing in week 2 depends on a password you were not given.

Addressing

Every address comes from the documentation ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) or the benchmarking range (198.18.0.0/15), and no node has a management interface on anything outside the lab, so nothing here can collide with a real network.

In Each Week's Folder

- runbook.pdf and runbook.docx: every step, with expected output.
- handout.pdf and handout.docx: a one-page command reference.
- diagram/: the lab diagram as PNG, PDF, and draw.io, with its register spreadsheet, which records every interface, address, and hardware address in the lab. When the diagram and your memory disagree, the register wins.
- configs: each node's configuration as set commands. Week 1 has configs/dayN/start and configs/dayN/solution for every day; the one-session weeks have configs/start and configs/solution. To jump to a starting point, paste the start file into each node with load set terminal, as the runbook shows.

Prepared by Doug Webb. Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0); see LICENSE. You may share and adapt this material with credit.
