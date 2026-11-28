# I build tools and tinker with Linux.

Sometimes there’s a soldering iron involved.

Here’s a selection of my work on GitHub. Some of my Linux kernel work lives on [GitLab](https://gitlab.com/Leuca).

```mermaid
%%{init: {"fontFamily":"ui-monospace, Consolas, monospace","flowchart":{"htmlLabels":false,"curve":"stepBefore","nodeSpacing":18,"rankSpacing":42,"padding":11}}}%%
flowchart TB
    accTitle: Build, port, and package
    accDescr: Luca builds a SoftEther VPN console, ports CentOS Stream to the Orion O6N, and packages CIE middleware for Fedora.
    luca["@Leuca"] --- vpn["VPN console"]
    luca --- orion["Orion O6N"]
    luca --- cie["CIE RPMs"]

    classDef entry fill:#202830,stroke:#738b99,color:#f0f6fc,stroke-width:1.5px
    classDef build fill:#17342b,stroke:#6fac89,color:#e4f8e8,stroke-width:1.5px
    classDef port fill:#1c3047,stroke:#739aca,color:#e6f0ff,stroke-width:1.5px
    classDef package fill:#392d20,stroke:#b59463,color:#fff0cf,stroke-width:1.5px
    class luca entry
    class vpn build
    class orion port
    class cie package
    linkStyle default fill:none,stroke:#72868d,stroke-width:1.5px
```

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
