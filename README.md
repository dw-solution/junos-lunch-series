Junos Lunch Series

Hands-on labs from a working lunch series for network engineers, one hour a day. Each week is a self-contained Graphical Network Simulator-3 (GNS3) lab with a runbook that walks every step and shows the output you should expect, so you can rebuild the whole thing on your own. The weeks build on each other and are meant to be taken in order; they carry no fixed dates, so work through them at whatever pace suits you.

Weeks

| Week | Topic | Folder | Project file |
|---|---|---|---|
| 1 | Junos Operations: CLI, changing safely, interfaces, switching with IRB, static routing | [week-01-junos-operations](week-01-junos-operations) | [Release week-01](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-01) |
| 2 | IS-IS: adjacencies, the link-state database, an MTU mismatch, steering with metrics | [week-02-is-is](week-02-is-is) | [Release week-02](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-02) |
| 3 | MPLS, part 1 of 2: family mpls, LDP labels and inet.3, an RSVP-TE LSP on a strict path, a path that cannot exist | [week-03-mpls-part-1](week-03-mpls-part-1) | [Release week-03](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-03) |
| 4 | MPLS, part 2 of 2: Segment Routing on IS-IS, labels from the SRGB, removing LDP and RSVP, TI-LFA backups, a link that fails under load | [week-04-mpls-part-2](week-04-mpls-part-2) | [Release week-04](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-04) |
| 5 | MP-BGP, part 1 of 2: a route reflector, a VRF per customer, RD and RT, the two-label stack over Segment Routing, a route target that does not match | [week-05-mp-bgp-part-1](week-05-mp-bgp-part-1) | [Release week-05](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-05) |
| 6 | MP-BGP, part 2 of 2: route targets as policy, two customers on one prefix, hub and spoke, an extranet, a route target that leaks and strands at once | [week-06-mp-bgp-part-2](week-06-mp-bgp-part-2) | [Release week-06](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-06) |
| 7 | Segment Routing in depth: node and adjacency SIDs, segment lists, Flexible Algorithm, steering a customer by color onto the lowest delay path, TI-LFA repair labels | [week-07-segment-routing](week-07-segment-routing) | [Release week-07](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-07) |
| 8 | QoS over Segment Routing: classes at the edge, EXP marks across the core, real applications from host to host, an untrusted mark, and a capstone with no hints | [week-08-qos-over-sr-mpls](week-08-qos-over-sr-mpls) | [Release week-08](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-08) |

The Juniper Session Smart Router lab was once week 2 of this series. It is a different product that no other week builds on, so it now has its own repository, [juniper-ssr-lab](https://github.com/dw-solution/juniper-ssr-lab), and on 2026-12-24 the later weeks moved down by one to close the gap. If you downloaded a project or runbook before that date, IS-IS was week 3 and QoS over Segment Routing was week 9; take one off any number from 3 to 9 to find it here.

Every week's lab was built and every check in it passed before its folder and release were published. Two further sessions in the series are taught on site with real equipment and have no lab here. If you want Segment Routing as one standalone lab instead, on its own topology, see [junos-sr-mpls-training](https://github.com/dw-solution/junos-sr-mpls-training).

What You Need

GNS3 3.0 (built and tested on 3.0.6), server and client, on a Linux server or the GNS3 VM that can run QEMU virtual machines under Kernel-based Virtual Machine (KVM) acceleration. The projects are GNS3 3.0 exports and will not import into GNS3 2.2; upgrade both the server and the client before importing. The Juniper nodes start with -cpu host, so a GNS3 VM needs nested virtualization turned on in its hypervisor.

Images. Download the vJunos images from Juniper with a Juniper account; they are licensed by Juniper and are not included here. Rocky Linux is a free download. Place each one on the GNS3 server under exactly the filename shown, because an imported project finds its disks by filename and will not start a node whose image is missing or renamed.

| Image file | Weeks | Notes |
|---|---|---|
| vJunos-router-25.4R1.12.qcow2 | 1 to 8 | Every router in the Junos weeks |
| vJunos-switch-25.4R1.12.qcow2 | 1 | The switch on the week 1 switching day |
| [Rocky-9-GenericCloud-Base-9.3-20231113.0.x86_64.qcow2](https://dl.rockylinux.org/vault/rocky/9.3/images/x86_64/Rocky-9-GenericCloud-Base-9.3-20231113.0.x86_64.qcow2) | 8 | The two Linux hosts on customer B's sites; SHA-256 7713278c37f29b0341b0a841ca3ec5c3724df86b4d97e7ee4a2a85def9b2e651 |

The other hosts are GNS3's built-in Virtual PC Simulator (VPCS), which needs no image.

Templates. Create these before importing, named exactly as shown, so the nodes match your server's templates:

| Template name | Image | Memory | vCPUs | Adapters | Adapter type | QEMU options |
|---|---|---|---|---|---|---|
| vJunos-router 25.4R1.12 | vJunos-router-25.4R1.12.qcow2 | 5120 MB | 4 | 17 | virtio-net-pci | -serial mon:stdio -nographic -smbios type=1,product=VM-VMX,family=lab -cpu host |
| vJunos-switch-25.4R1.12 | vJunos-switch-25.4R1.12.qcow2 | 5120 MB | 4 | 11 | virtio-net-pci | -serial mon:stdio -nographic -smbios type=1,product=VM-VEX -cpu host |
| RockyLinux 9.3 | Rocky-9-GenericCloud-Base-9.3-20231113.0.x86_64.qcow2 | 2048 MB | 2 | 1 | virtio-net-pci | -nographic -cpu host |

On every template set the disk interface to virtio, the console to telnet, and the action on close to power off.

Server size. Every node in a week runs at once. Plan for at least this much free memory and these processor threads on the GNS3 server, plus headroom for the host itself. On the validated builds each vJunos router held about two host threads even when idle. The core weeks therefore need a server of about 24 threads; on a smaller one, boots and commits are slower but still finish:

| Week | Nodes | Memory for the Juniper nodes | Host threads, roughly |
|---|---|---|---|
| 1 | 4 vJunos-router, 1 vJunos-switch, 3 VPCS | 25 GB | 10 |
| 2 to 5 | 10 vJunos-router, 4 VPCS | 50 GB | 20 |
| 6 and 7 | 11 vJunos-router, 5 VPCS | 55 GB | 22 |
| 8 | 11 vJunos-router, 2 Rocky Linux, 3 VPCS | 55 GB, plus 4 GB for the Linux hosts | 22 |

Getting a Lab Running

1. Download the week's .gns3project file from its release.
2. In GNS3, choose File, Import portable project, and select it.
3. Start the nodes and wait before logging in; the login prompt appears before the forwarding plane is ready. Week 1 takes about five minutes. The core weeks take longer, up to twenty minutes for eleven routers, and are easier on the server when you start the routers in groups of four.
4. Open the runbook in the week's folder and follow it from day 1.

Logins

These logins exist only in these labs, which never connect to anything outside themselves.

| Node | Where | Username | Password |
|---|---|---|---|
| vJunos-router and vJunos-switch | Console | lab | Juniper123 |
| vJunos-router and vJunos-switch | Console, root | root | Juniper123 |
| Rocky Linux hosts (week 8) | Console | lab | Juniper123 |
| VPCS hosts | Console | none | none |

Addressing

Every address comes from the documentation ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) or the benchmarking range (198.18.0.0/15), and no node has a management interface on anything outside the lab, so nothing here can collide with a real network.

In Each Week's Folder

- runbook.pdf and runbook.docx: every step, with expected output.
- handout.pdf and handout.docx: a short command reference.
- diagram/: the lab diagram as PNG, PDF, and draw.io, with its register spreadsheet, which records every interface, address, and hardware address in the lab. When the diagram and your memory disagree, the register wins.
- configs: each node's configuration as set commands. Weeks 1, 7, and 8 have configs/dayN/start and configs/dayN/solution for every day, except that week 8's capstone, day 5, has only a start; the one-session weeks have configs/start and configs/solution. To jump to a starting point, paste the start file into each node with load set terminal, as the runbook shows.
- apps (week 8): the small Python programs that send and receive traffic between the Linux hosts. They are already on the hosts in the project; the copies here are for reading.

Prepared by Doug Webb. Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0); see LICENSE. You may share and adapt this material with credit.
