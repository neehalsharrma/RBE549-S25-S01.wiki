# VS Code + WSL Development Environment Setup

While I recommend natively installing Linux -- either [dual-booting both OSes](https://www.howtogeek.com/i-daily-drive-both-windows-and-linux-heres-why/) if you want to keep using Windows like me, or [using Linux as your daily driver](https://www.howtogeek.com/i-am-not-a-programmer-but-linux-is-my-daily-driver/) -- I make extensive use of the [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/about) virtualization environment connected to Visual Studio Code for most of my development needs.

> This is an abridged version of the [official Microsoft tutorial](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode).

## Installation

Start by installing the following:

- [WSL Ubuntu 24.04](https://learn.microsoft.com/en-us/windows/wsl/install): This is the distro I used for this repository
- [VS Code](https://apps.microsoft.com/detail/xp9khm4bk9fz7q?hl=en-us&gl=US): The Microsoft Store is the easiest place to install it from

Follow the links to learn how to install them. Once you're done with setting up your username and password on WSL and doing the standard update routine:

```sh
sudo apt update
sudo apt upgrade
# You don't need to run the below command but I'm a bit particular about housekeeping
sudo apt autoremove 
```

Open VS Code from WSL by simply typing `code`. The [Remote Development Extension](https://code.visualstudio.com/docs/remote/remote-overview) should install itself and open VS Code. If everything goes well, you should have VS Code connect to the WSL kernel and the bottom left corner will read `WSL: Ubuntu-24.04`. You are now ready for development!

> At this point, you may also set up Git / GitHub CLI to clone repositories, GPG to sign commits, etc.

## Jupyter Notebooks and Interactive Development

Most of my work on this repository uses some form of interactive development workflow, primarily Jupyter Notebooks

> TODO: Complete

## Further Reading

- [Developing in WSL](https://code.visualstudio.com/docs/remote/wsl)
- [Introduction to Git in VS Code](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git)