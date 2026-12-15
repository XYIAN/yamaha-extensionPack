<p align="center">
  <a href=https://www.yamahamotorsports.com>
    <img src='./images/y2.jpg' alt='yamaha logo blue'/>
  </a>
</p>

[![All Contributors](https://img.shields.io/badge/all_contributors-1-blue.svg?style=flat-square)](https://marketplace.visualstudio.com/items?itemName=YAMAHA.yamaha-extensionPack#contributors-:~:text=Motor%20Corporation%20USA-,Contributors,-%E2%9C%A8) ![Yamaha team extensions (2023-24)](https://img.shields.io/badge/Yamaha_team_extensions-2023--24-blue.svg?style=flat-square) ![Status](https://img.shields.io/badge/status-no_longer_maintained-lightgrey.svg?style=flat-square) ![Extensions](https://img.shields.io/badge/Extensions-33-green.svg?style=flat-square) ![Custom Extensions](https://img.shields.io/badge/Custom_Extensions-3-orange.svg?style=flat-square)

# YDS Extension Pack for VSC

> **Time capsule (no longer maintained).** This VS Code extension pack was built between December 2023 and February 2024 (first commit 2023-12-15, last 2024-02-20) while contracting for the YDS development team, and published to the VS Code Marketplace as [`YAMAHA.yamaha-extensionPack`](https://marketplace.visualstudio.com/items?itemName=YAMAHA.yamaha-extensionPack). It is no longer maintained and this repository is frozen: it is kept as a record, with no further code or dependency changes. The companion extension is [XYIAN/yds-core](https://github.com/XYIAN/yds-core). The maintained successor lives under XYIANSoftware: [XYIANSoftware/XYIAN_toolkit](https://github.com/XYIANSoftware/XYIAN_toolkit).
>
> **Known issues (left as-is, not fixed):**
>
> - `package.json` points its snippets contribution at `./snippets/yamaha-general.code-snippets`, which is not in this repository.
> - `src/extension.ts` is never built: `package.json` has no `main` entry or build scripts, so the `yds-core.welcome` command it declares does nothing from this package.
> - `engines.vscode` is `^1.6.0`, a very old floor that was lowered on purpose for one teammate (see the changelog).

Created for the YDS Development Team. Contains useful extensions for typescript development.
![Download Yamaha Extension Pack](images/downloadYamaha.gif)

## Introduction

Welcome to YDS Core Extension Pack which consists of three key contributions: Extensions, snippets (YDS & Typescript) keybindings, and settings. All of which are geared to optimize development and improve quality of life for typescript development.

### YDS TEAM - FOLLOW THESE STEPS

1. Sync up business connect extensions.json
2. Uninstall all extensions (they will be reinstalled via extension pack, so it can maintain them for you)
3. Click the install button above or search YAMAHA in vsc extensions tab and click install.
4. Once installed, a reload is required to apply the new changes.

## For more information

- [Extension Pack Repository](https://github.com/XYIAN/yamaha-extensionPack)

### Note to open source users

- list of extensions may change at any given time but will likely always have important packs such as prettier.
- this pack is made for typescript development
- this is not a Yamaha product but is maintained externally by Yamaha developers.

#### Privacy

All images and branding belong to Yamaha Motor Corporation USA

## Contributors ✨

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tr>
    <td align="center"><a href=https://www.linkedin.com/in/kxdilbeck/><img src=https://github.com/XYIAN.png?size=100 width="100px;" alt="B2D1"/><br /><sub><b>Kyle Dilbeck</b></sub></a><br /><a href=https://github.com/XYIAN/yamaha-extensionPack/issues title="Developer">⚡</a></td>
   
    
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

## Thank you!

<a href=https://www.yamaha.com/><img src=https://yamaha-motor.com/images/mock-homepage/homepage_accessories_desktop_bkg_C.png /></a>
