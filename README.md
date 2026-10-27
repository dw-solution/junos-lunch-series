Junos Lunch Series

Hands-on labs from a working lunch series for network engineers, one hour a day. Each week is a self-contained Graphical Network Simulator-3 (GNS3) lab with a runbook that walks every step and shows the output you should expect, so you can rebuild the whole thing on your own.

Weeks

| Week | Topic | Folder | Project file |
|---|---|---|---|
| 1 | Junos Operations: CLI, changing safely, interfaces, switching with IRB, static routing | [week-01-junos-operations](week-01-junos-operations) | [Release week-01](https://github.com/dw-solution/junos-lunch-series/releases/tag/week-01) |

Further weeks are added as they are taught.

What You Need

- GNS3 2.2 (built and tested on 2.2.59) with a server that can run QEMU virtual machines. Each Junos node wants about 5 GB of memory; week 1 runs five of them.
- The Juniper images vJunos-router-25.4R1.12.qcow2 and vJunos-switch-25.4R1.12.qcow2, downloaded from Juniper. They are not included here.
- GNS3 templates named exactly vJunos-router 25.4R1.12 and vJunos-switch-25.4R1.12, so the project finds them on import.

Getting a Lab Running

1. Download the week's .gns3project file from its release.
2. In GNS3, choose File, Import portable project, and select it.
3. Start all nodes, then wait about five minutes before logging in; the login prompt appears before the forwarding plane is ready.
4. Open the runbook in the week's folder and follow it from day 1.

Every Junos node logs in as lab with password Juniper123. That login exists only in these labs. Every address comes from the documentation ranges (192.0.2.0/24, 198.51.100.0/24), and no node connects to anything outside the lab, so nothing here can collide with a real network.

In Each Week's Folder

- runbook.pdf and runbook.docx: every step, with expected output.
- handout.pdf and handout.docx: a one-page command reference.
- diagram/: the lab diagram as PNG, PDF, and draw.io, with its register spreadsheet, which records every interface, address, and hardware address in the lab. When the diagram and your memory disagree, the register wins.
- configs/dayN/start and configs/dayN/solution: each node's configuration at the start and end of every day, as set commands. To jump to any day, paste that day's start file into each node with load set terminal, as the runbook shows.

Prepared by Doug Webb. Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0); see LICENSE. You may share and adapt this material with credit.
