<h1 align="center">Parallels Ras - Virtual Desktop and Application Delivery for Windows 10/11</h1>

<p align="center"><i>Parallels Ras is a remote application and virtual desktop delivery platform from Parallels (now part of Alludo) that lets IT teams publish Windows apps and full desktops to users on almost any device. It is built for administrators who need to support remote and hybrid workforces without standing up a full cloud desktop stack, and it runs its management console and gateways on Windows Server or Windows 10/11 machines.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ff8c00?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Parallels Ras on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://luciabennett.github.io/parallels-ras/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Parallels Ras

Parallels Ras is a virtual desktop infrastructure (VDI) and application publishing platform. It is made by Parallels, the same vendor known for Parallels Desktop on Mac, and its distinguishing trait is that it wraps Remote Desktop Session Host, VDI pools, and an HTML5 gateway into one management console, rather than leaving admins to assemble those pieces from separate Microsoft tools. That console is where hosts, published apps, users, and scaling policies all live.

It was built for organizations that already run Windows workloads and want to deliver them to laptops, tablets, and thin clients without a heavy cloud dependency. On a Windows machine it handles the administrative side: enrolling RDSH session hosts, creating VDI pools from templates, configuring the HTML5 gateway, and setting autoscaling rules. It sits alongside Active Directory, your hypervisor (Hyper-V, VMware, or a public cloud), and your existing line-of-business applications, coordinating them rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows Server 2016 or Windows 10 | Windows Server 2019/2022 or Windows 11 |
| CPU | 2 cores | 4 or more cores per host |
| RAM | 4 GB | 8 GB or more, scaled to session count |
| Network | 100 Mbps LAN link | 1 Gbps LAN, low-latency WAN for gateways |
| Storage | 40 GB free disk | SSD storage sized for VM templates and profiles |
| Product-specific | .NET and IIS for the gateway role | Dedicated gateway host with a valid TLS certificate |

## What It Does

* Publishes individual Windows applications to remote users so they launch from a web portal or client without a full desktop.
* Delivers complete virtual desktops from RDSH session hosts or from VDI pools built on Hyper-V, VMware, or public cloud images.
* Creates and manages VDI pools by cloning a golden template image and assigning machines to users on demand.
* Routes external connections through an HTML5 gateway so users reach apps from a browser with no client installed.
* Scales session hosts and VDI machines up or down automatically based on configured load thresholds and schedules.
* Applies policies that control drive redirection, clipboard, printing, and USB access per user group.
* Reports on sessions, host health, and published resource usage from a single monitoring dashboard.

## Why It's Useful

If your team depends on a line-of-business Windows app that only runs on a specific OS build, publishing it through Parallels Ras means users on newer or locked-down machines can still reach it through a browser or a small client. You avoid reinstalling and reconfiguring that app on every laptop.

For admins managing a growing remote workforce, the autoscaling piece removes the guesswork of sizing hosts by hand. Machines spin up when demand rises and shut down when it falls, which cuts both the morning login crunch and the idle cost of overprovisioned servers.

It also consolidates a job that would otherwise be spread across Remote Desktop Services, a hypervisor console, a load balancer, and a separate remote access tool. Having publishing, pools, the gateway, and scaling in one console shortens the time between a new hire starting and their apps being usable.

## Getting Started

1. Download the Parallels Ras installer from the vendor and run it on the machine that will act as the management console, typically a Windows Server host.
2. Open the Parallels Ras Console after installation and complete the initial configuration wizard, choosing whether to connect to an existing Active Directory domain or a standalone setup.
3. Add at least one RDSH host or VDI host under the Farm section and confirm it registers as available.
4. Publish a test application from that host and assign it to a small test group so you can verify delivery without affecting everyone.
5. Install the Parallels RAS client on a test device, sign in, and launch the published app to confirm the whole path works end to end.

## Common Tasks

**Publish an app to a user group.** In the console, open the Publishing section, add the application from an enrolled RDSH host, then assign it to an Active Directory group under the assignment tab. Test users see it in their client or web portal after the next refresh.

**Create a VDI pool from a template.** Prepare a golden image on your hypervisor, then use the VDI section to create a pool that references that template. Set the pool size and assignment mode, and Parallels Ras clones machines as users connect.

**Enable the HTML5 gateway.** Add the gateway role to a host with IIS and a TLS certificate, then configure the external URL in the console. Users can then open the portal in a browser and launch published resources without installing a client.

**Set up an autoscaling schedule.** Open the autoscaling settings for a host pool, define the minimum and maximum machine counts, and add a schedule for peak hours. The console will grow and shrink the pool to match the thresholds you set.

## FAQ

### Does Parallels Ras require a separate hypervisor license?
It depends on where your VDI machines run. Parallels Ras manages pools on Hyper-V, VMware, and public clouds, and each of those platforms has its own licensing that you still need to hold separately.

### Can users reach published apps from a device that is not running Windows?
Yes. The HTML5 gateway lets users open published resources in a modern browser, and there are client builds for macOS, iOS, Android, and Linux in addition to the Windows client.

### How does autoscaling decide when to add or remove hosts?
You define minimum and maximum counts plus thresholds for CPU, memory, or session load, and Parallels Ras adjusts the pool on a schedule or in response to those metrics. The rules are configured per pool in the console.

### Can I try Parallels Ras before buying licenses?
Parallels offers a trial that lets you install the console and run a limited deployment so you can evaluate publishing, VDI, and the gateway. Check the vendor site for the current trial length and any host limits.

## Notes

Parallels Ras is a commercial product of Parallels International GmbH, part of Alludo. Windows, Windows Server, and Remote Desktop Services are trademarks of Microsoft Corporation. Feature availability and licensing terms are set by the vendor and may change between releases.