# WPI High-Performance Computing Resources

WPI students can use the High-Performance Computing (HPC) Turing Cluster offered by the [Academic and Research Computing (ARC) Center at WPI](https://arc.wpi.edu/computing/) to train high-volume neural networks and perform other intensive computing tasks. Most students with high-end laptops/desktops running NVIDIA RTX 40-series+ cards might be able to get away with some low-to-mid-demand tasks, but others like me will need access to a beefed-up GPU cluster. Depending on your use case, you might get access to an `academic` cluster or a `research` cluster, but the instructions to access the cluster are almost identical.

> [!IMPORTANT]
> This is an abridged version of the [official ARC documentation](https://docs.turing.wpi.edu/). Please refer to it and subsequent user documentation for [SLURM](https://slurm.schedmd.com/overview.html) to know more details and get help with troubleshooting.
>
> I also assume that you're running a Linux system at least similar in make up to mine as detailed in the '[[Development Environment Setup]]' page, but most of the content is fairly adaptable to almost all systems.

## Accessing the Turing Cluster

Start by [requesting access to the cluster](https://arc.wpi.edu/computing/accounts/turing-accounts/). If you're doing this for a course, your professor might already have requested access on behalf of the whole class to the academic partition. If you're conducting research, your lab PI/advisor might have requested access to the research partition accordingly. To connect to the cluster, you must use SSH; the most popular option is [OpenSSH](https://www.openssh.com/), which is usually installed on all computers.

> [!NOTE]
> Linux systems already have OpenSSH installed while [Windows systems might not](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-server-2025). You might also wish to use [PuTTY](https://www.putty.org/) or similar clients.

> [!WARNING]
> You can only connect to the cluster when connected to the [WPI Wi-Fi network](https://w.wpi.edu/) when on campus or the [GlobalProtect VPN](https://hub.wpi.edu/software/570/globalprotect) when off campus. Make sure to have both options set up on your device.

> [!TIP]
> Sometimes the VPN is quite slow, especially when SSHing into the cluster, so I highly recommend using the online portal at https://ondemand.turing.wpi.edu instead! Aside from providing an easy interface to manage compute jobs and file storage, you can also open an SSH connection to the cluster on the portal itself and enter terminal commands in the session window.

Start by opening an SSH session to the cluster:

```sh
ssh username@turing.wpi.edu # username is the same as the one on your email address
```

You may be prompted to enter a password -- enter the same one that you use for your WPI email. You will also be prompted to save an SSH fingerprint, which allows for verifying the authenticity of the server you SSH into.

> [!CAUTION]
> Every time you SSH into the cluster, you must enter your password, which can get a bit annoying. Some people might be inclined to find ways to [enter the SSH passphrase only once](https://unix.stackexchange.com/a/90869). I highly advocate against that for general security reasons but, since the Turing cluster is highly restrictive anyway, feel free to do it.

After successfully entering your password, your terminal prompt will change:

```sh
user@MACHINE:/path$ # Before
username@login-01:~$ # After (you might also get login-02 or 03)
```

You can now run commands, clone repositories into your storage partition, and set up compute jobs!

## Development Environment Setup

> TODO: Complete

## Further Reading

- [Turing FAQ](https://docs.turing.wpi.edu/help/faq/)
- [WPI Common Computational Infrastructure](https://arc.wpi.edu/wp-content/uploads/2024/11/WPI-Common-Compute-facilities-and-resources-2024-Nov-1.pdf)