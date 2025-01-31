# VS Code + WSL Development Environment Setup

While I recommend natively installing Linux -- either [dual-booting both OSes](https://www.howtogeek.com/i-daily-drive-both-windows-and-linux-heres-why/) if you want to keep using Windows like me, or [using Linux as your daily driver](https://www.howtogeek.com/i-am-not-a-programmer-but-linux-is-my-daily-driver/) -- for most of my development needs, I make extensive use of the [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/about) virtualization environment connected to Visual Studio Code.

> This is an abridged version of the [official Microsoft tutorial](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode).

## Install the Basics

Start by installing the following:

- [WSL Ubuntu 22.04](https://learn.microsoft.com/en-us/windows/wsl/install): This is the distro I used for this repository
- [VS Code](https://apps.microsoft.com/detail/xp9khm4bk9fz7q?hl=en-us&gl=US): The Microsoft Store is the easiest place to install it from

Once you're done with setting up your username and password on WSL and doing the standard update routine:

```sh
sudo apt update
sudo apt upgrade
# You don't need to run the below command but I'm a bit particular about housekeeping
sudo apt autoremove 
```

Open VS Code from WSL by simply typing `code`. The [Remote Development Extension](https://code.visualstudio.com/docs/remote/remote-overview) should install itself and open VS Code.

## Further Reading

- [Developing in WSL](https://code.visualstudio.com/docs/remote/wsl)
- 

> TODO: Complete