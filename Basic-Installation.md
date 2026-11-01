[![Support Server](https://img.shields.io/discord/862736286774198322.svg?label=Discord&logo=Discord&colorB=7289da&style=for-the-badge)](https://discord.com/invite/FKamccAEqz)

Before setting up fun-bots, you need to have a [Venice Unleashed](https://veniceunleashed.net/) server setup. [How do I setup a Venice Unleashed server?](https://docs.veniceunleashed.net/hosting/prereq/) Please note that we cannot help you with setting up your Venice Unleashed server.

Need even more help? [Ask the community on the Discord server](https://discord.com/invite/FKamccAEqz).

### 💻 Hardware Requirements
We recommend at least the following hardware:

| Type | Minimum requirements | Recommended requirements |
|---	|---	|---	|
| Operating System | Windows 7 or newer, Wine 5.0 or newer | - |
| CPU | 3 GHz | > 3 GHz |
| Memory (RAM) | 1 GB | 2 GB |

Note that the hardware requirements depend on the amount of bots you are going to activate on your server. Venice Unleashed is single-threaded on 32-bit. The higher the tickrate (GHz) of your CPU, the less lag you'll experience. The server is never going to use more than 4 GB of RAM because it's 32-bit.

## Installing fun-bots on your server
Before downloading fun-bots, read [the documentation on how to use mods](https://docs.veniceunleashed.net/hosting/mods/).

### 🌐 Downloading fun-bots

Download the version you'd like to use for fun-bots. We recommend to download a stable release if you plan on running it on a public server, but usually pre-releases are stable enough too.

| Type | URL | Description 
|---	|---	|---	|
| Releases (recommended) | [Download here](https://github.com/Joe91/fun-bots/releases) | The most stable version, has a long release cycle |
| Pre-Releases | [Download here](https://github.com/Joe91/fun-bots/releases) | Less stable, contains more features, but also may contain more issues |
| Development Builds | [Download here](https://github.com/Joe91/fun-bots/tags) | Untested versions of fun-bots, fresh from the development team |

All three are also published on [VUMM](https://github.com/BF3RM/vumm-cli) as the mod `fun-bots`: the tag `latest` holds the releases, `beta` the release candidates and `dev` the development builds. Install it with VUMM instead of the steps below if you manage your mods with it.

### 🖱️ Installing it
Installing fun-bots is extremely easy. Unpack the compressed file into the `Admin/mods` directory (see the [documentation on mods](https://docs.veniceunleashed.net/hosting/mods/)). It should look like this after on Windows, but your folder name may look different (it may carry the version you downloaded).

![Image](https://user-images.githubusercontent.com/57008952/124305709-bdf40d80-db65-11eb-9683-5524fd9e71f8.png)

Open the `ModList.txt` file using a text editor and add the name of your file to the list.

![Image](https://user-images.githubusercontent.com/57008952/124305545-884f2480-db65-11eb-8068-d675713cadc0.png)

Start your server, and have fun using bots!