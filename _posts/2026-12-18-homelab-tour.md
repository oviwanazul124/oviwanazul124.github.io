---
title: "My Homelab: Proxmox, Docker and Self-Hosted Services"
date: 2026-12-18 18:00:00 +0100
categories: [Homelab, Overview]
tags: [homelab, proxmox, docker, jellyfin, pihole, wireguard, self-hosting]
description: A tour of my homelab, a Proxmox Host running Docker services
pin: true
mermaid: true
image:
  path: /assets/homelab-tour/icon.png
  alt: My Homelab Setup
---

First, before showing about my own homelab I would want to talk the why of it, it all started because I used a e-book reader, and had a bunch of ebooks that I wanted to read, but it was a pain for me managin to pass from one to another, that's why I started this project that has been chaning for almost 3 years.

This post is an overview, in future post. I'll go deeper into each piece.

## Hardware

This is where almost all of my Services are running:

| Components         | Details                                          |
|:-------------------|--------------------------------------------------|
| Machine            | Mini PC                                          |
| CPU                | AMD Ryzen 3 4300U                                |
| RAM                | 16 GB (Expecting Future upgrade of 32GB)         |
| Storage            | WD Red 500GB NVme SSD (I burnt the original one) |
| External Storage   | 3x HDD of a total sum 8TB (Generic Disks)        |
| Router             | TP-Link Archer                                   |

Later we encounter the RasbperryPi where it lives the critical services:

| Components | Details                                     |
|------------|---------------------------------------------|
| Machine    | Raspberry Pi 4 Model B                      |
| Storage    | MicroSD 256GB                               |
| RAM        | 4 GB                                        |

## Architecture

### Logic

The host runs on **Proxmox VE** as the hypervisor. Instead of installing services on the host, I run three LXC containers, which keeps the hypervisor cleans and enables me to control the hardware I pass and his own settings.

```mermaid
flowchart TD
  A[Proxmox VE host] --> B["LXC: Immich"]
  A[Proxmox VE host] --> C["LXC: Docker Services"]
  A[Proxmox VE host] --> D["LXC: Jellyfin"]
  B --> E[Immich]
  C --> F[Scrutiny]
  C --> G[Homarr]
  C --> H[OpenWebUI]
  C --> I[Flaresolverr]
  C --> J[Komf + Komga]
  C --> K[Navidrome]
  D --> L[Jellyfin]
```

> Why a LXC for Docker?. I implemented it this way after having a major break on the VM I used for all the services as the passthrough
> started failing and Jellyfin needed it, I did the migration to LXC
{: .prompt-info }

I also have a RasbperryPi, running the most essential services. They are services that always have to be accesible and that's why it on a different hardware to be aislated to the max.


```mermaid
flowchart TD

A[RasbperryPi] --> B[UptimeKuma]
A[RasbperryPi] --> C[WireGuard]
A[RasbperryPi] --> D[PiHole + Unbound]

```

> Why run the critical services on Rasbperry Pi?. Well, mostly is because I heredated the Rasbperry Pi, so to have it taking dust
> I decided to implement it on the work itself
{: .prompt-info}

### Network

The structure of the network is really simple on the future I want to implement **OPNsense**, and make a division on VLAN, to aislate the servers.

```mermaid
flowchart LR

A[ISP Router] -->|Bridge Mode| B[TP-Link Archer]
B[TP-Link Archer] --> C[TP-Link Unmanaged Switch]
C[TP-Link Unmanaged Switch] --> D[Mini PC]
C[TP-Link Unmanaged Switch] --> E[Rasbperry Pi]

```

## Services

### Immich

![Immich Web Page](/assets/homelab-tour/immich-homepage.png)
_Main Page of Immich_

I started using Immich first on a Rasbperry Pi, and when the hardware started to become a bottleneck, I migrated it to my **MiniPC**. At the moment, I used it only myself, but I plan on expanding it to use it alongside my family.

The first time I implemented it I have major problems with the **HTTPs** and also the mobile App, but I worked out with them. The HTTPs in the end I used a workaround to make it work and later on I configured my own HTTPs certificate via Let's Encrypt. On the other hand the mobile app problem, worked out because a mismatch between the Immich Server and it own App.

I would recommend this service to almost anyone, is a good alternative to paid photo services if you want something to save and visualize photos yourself. But in the other hand it may take a bit to configure and more if you want it everywhere.

> Want more info about it?. You could check his own webpage to get about how to install or the minimum specs.
> [Click Here!](https://immich.app/)
{: .prompt-info}

### Scrutiny

![Scrutiny GitHub](/assets/homelab-tour/scrutiny-github.png)
_Scrutiny GitHub_

After the last time I burnt the SSD because of a Docker fail, I started to take more seriously checking on the disk, that's why I installed Scrutiny, put it simply it read the S.M.A.R.T information of the disk that are connected, at first and becuase of the older VMs infraestructure I didn't quite work as I mentioned before the passthrough wasn't really supported, but after the migration it works great.

It comes with a simple dashboard that you can check almost everything, I really like it but you may have to learn what really means all of the parameters itself.

> Want more info about it?. You could check his GitHub Repo for more info.
> [Click Here!](https://github.com/AnalogJ/scrutiny)
{: .prompt-info}

### Homarr

![Hommar Web Page](/assets/homelab-tour/homarr-homepage.png)
_Homarr web page_

Homarr is as it names shows as homepage for all of my service, in there I can find a carrousel of my photos with friends or family, the RSS for the webpages I tipically read, and also direct links to almost all of the services I'm running. It is a nice addition, and it has more complexity as it seem from my configured state.

> Want more info about it?. You could check his webpage for more info.
> [Click Here!](https://homarr.dev/)
{: .prompt-info}

### OpenWebUI

![OpenWebUI GitHub](/assets/homelab-tour/openwebui-github.png)
_OpenWebUI GitHub_

Then we have OpenWebUI, I use it mostly to interact with the AI that I have on my work desktop, it works really well, and for me I really like the privacy of knowning that my data is going anywhere.

I tend to use the memory banks, to upload my markdown notes of my college or school, to explain it to me or prepare test (Although you should also check the recommended material!).

> Want more info about it?. You could check his GitHub for more info.
> [Click Here!](https://github.com/open-webui/open-webui)
{: .prompt-info}

### Flaresolverr

![FlareSolverr GitHub](/assets/homelab-tour/FlareSolverr-github.png)
_FlareSolverr GitHub_

Now Flaresolverr, this wouldn't give you too much funcionality for you, but maybe for some of the other docker you use!. It is oriented to response correctly to the cloudflare challenges and other challenges you encounter on the web (The ones that end up as "¿Are you a bot?"). It is a good adition if you have app that are going to be accessing website that uses it.

> Want more info about it?. You could check his GitHub for more info.
> [Click Here!](https://github.com/FlareSolverr/FlareSolverr)
{: .prompt-info}

### Komf + Komga

![Komga Page](/assets/homelab-tour/komga-page.png)

Then we have Komga and Komf, they work together, Komga is the solution I found for my ebook problems, work great on my ebook hardware and I can do page streaming (So I don't have to install anything locally on the device). In the other hand Komf, is the one in charge of managing the metada of the ebooks and check if there is something that is missing

> Want more info about it?. You could check his webpage for more info.
> [Click Here!](https://komga.org/)
{: .prompt-info}

### Navidrome

![Navidrome Page](/assets/homelab-tour/navidrome-page.png)

We also have Navidrome, navidrome is an Open Source alternative for your music library that works on the browser (but you can use also clients, I use Aonsoku for PC and Synfonium on phone). It's really good if you have music that for example isn't available in all streaming websites, as it in my case.

> Want more info about it?. You could check his webpage for more info.
> [Click Here!](https://www.navidrome.org/)
{: .prompt-info}

### Jellyfin

![Jellyfin Page](/assets/homelab-tour/jellyfin-page.png)

I also use Jellyfin and his V.2.0.0 beta desktop app, I use it almost all the time on my old TV, even so that I ended up configuring another server for my family. It's a great application to have your media, and for me I don't any bad things to tell for the moment

> Want more info about it?. You could check his webpage for more info.
> [Click Here!](https://jellyfin.org/)
{: .prompt-info}

### UptimeKuma

![UptimeKuma Page](/assets/homelab-tour/uptimekuma-page.png)

I use UptimeKuma mostly to notify me when some of my services goes down even though some of them send me messages for when they have some config problems, UptimeKuma works great for detecting when the system itself goes down, I check the WiFi Connection, the WireGuard VPN and more, it is great addition in my opinion if you start to have more services and you always want it 24/7.

> Want more info about it?. You could check his webpage for more info.
> [Click Here!](https://uptimekuma.co/)
{: .prompt-info}

### WireGuard

![WireGuard](/assets/homelab-tour/wireguard-page.png)

> Want more info about it?. You could check his page for more info.
> [Click Here!](https://www.wireguard.com/)
{: .prompt-info}

Who wouldn't want to connect to his homelab everywhere?. That's why it here, WireGuard comes handy as for example I'm on college or other place and some server goes down, I can rapidly connect to my home network and solve it even before I go home, for me it came with some debugging but when you really set it up correctly is 100% worth it believe me.

### PiHole + Unbound

Pi-hole is a network-wide ad blocking it works great, on blocking not only the ads itself but also almost any tracker. As for example my phone is almost on the top always because of the tracker of the developer. If you really care for the privacy, I recommend you using it.

I also use it with Unbound, it is a recursive DNS (If you don't know it thinking it as someone that ask. This url what IP have?), I quite like to have my own recursive DNS configured, as I really care for privacy and also a bit more independent on the all global network itself, at the moment I didn't have any problem, even on on-line games.

![PiHole](/assets/homelab-tour/pi-hole-page.png)

> Want more info about it?. You could check his page for more info,
> [Click Here!](https://pi-hole.net/)
{: .prompt-info}