# I build tools and tinker with Linux.

Sometimes there’s a soldering iron involved.

Here’s a selection of my work on GitHub. Some of my Linux kernel work lives on [GitLab](https://gitlab.com/Leuca).

![Circuit diagram connecting @Leuca to the VPN console, Orion O6N, and CIE RPMs](project-map.svg)

[**Build**](#build-a-vpn-console) · [**Port**](#port-centos-stream-to-orion) · [**Package**](#package-cie-for-fedora)

## Build a VPN console

I built a browser-based console for **SoftEther VPN Server** using PatternFly and the server’s JSON-RPC API. It ships as an integrated frontend for SoftEther’s web server and as a managed build with a separate gateway.

[Console source](https://github.com/Leuca/softethervpn-console) · [Release downloads](https://github.com/Leuca/softethervpn-console/releases)

## Port CentOS Stream to Orion

I spent five weeks getting **CentOS Stream 10** onto a **Radxa Orion O6N**. I adapted the kernel and firmware, packaged the board support as RPMs, and built bootable images with KIWI.

**The TPM was supposed to be the easy part.** I ended up at sheet 31 of the schematic with a soldering iron.[^u37]

```diff
@@  ORION O6N / SHEET 31  @@

    TPM 2.0
    │
    ├── 40-pin header
-   │   Held in reset at boot
    │
    └── U37 · vacant pads
+       Infineon SLB9672
+       Soldered in place
```

[Bring-up notes](https://github.com/Leuca/Leuca.github.io/blob/main/_posts/2026-10-22-orion-o6n.md) · [Kernel packages](https://copr.fedorainfracloud.org/coprs/lucamagrone/el10-sky1/) · [KIWI image definitions](https://github.com/Leuca/el10-images/tree/c10s-sky1)

## Package CIE for Fedora

I package the middleware for **Italy’s electronic ID card** as Fedora RPMs and publish the builds through Copr.

[RPM packaging source](https://github.com/Leuca/CIE-Middleware-RPM-Package) · [Copr builds](https://copr.fedorainfracloud.org/coprs/lucamagrone/CIE-Middleware/)

[^u37]: **Why the soldering iron?** The header-mounted TPM only answered after Linux brought up the GPIO block. Firmware was holding its reset line low, which kept it out of measured boot. While chasing the fault, I found an empty TPM footprint marked `U37` and decided to populate it.

    For my first go at surface-mount soldering, the solder already on the pads wouldn’t melt and my first capacitors were too big. Low-temperature paste got the chip onto the board. Once the reset line was sorted out, the firmware could do measured boot with either TPM.
