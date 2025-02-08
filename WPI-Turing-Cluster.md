# WPI High-Performance Computing Resources

WPI students can use the High-Performance Computing (HPC) Turing Cluster offered by the [Academic and Research Computing (ARC) Center at WPI](https://arc.wpi.edu/computing/) to train high-volume neural networks and perform other intensive computing tasks. Most students with high-end laptops/desktops running NVIDIA RTX 40-series+ cards might be able to get away with some low-to-mid-demand tasks, but others like me will need access to a beefed-up GPU cluster. Depending on your use case, you might get access to an `academic` cluster or a `research` cluster, but the instructions to access the cluster are almost identical.

> [!IMPORTANT]
> This is an abridged version of the [official ARC documentation](https://docs.turing.wpi.edu/). Please refer to it and subsequent user documentation for [SLURM](https://slurm.schedmd.com/overview.html) to know more details and get help with troubleshooting.
>
> I also assume that you're running a Linux system at least similar in make up to mine as detailed in the '[[Development Environment Setup]]' page, but most of the content is fairly adaptable to almost all systems.

## Accessing the Turing Cluster

Start by [requesting access to the cluster](https://arc.wpi.edu/computing/accounts/turing-accounts/). If you're doing this for a course, your professor might already have requested access on behalf of the whole class to the academic partition. If you're conducting research in a lab, your lab PI/advisor should direct you to request access to the research partition accordingly. To connect to the cluster, you must use SSH; the most popular option is [OpenSSH](https://www.openssh.com/), which is usually installed on all computers.

> [!NOTE]
> Linux systems already have OpenSSH installed while [Windows systems might not](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-server-2025). You can also use [PuTTY](https://www.putty.org/) or similar clients.

> [!WARNING]
> You can only connect to the cluster when connected to the [WPI Wi-Fi network](https://w.wpi.edu/) when on campus or the [GlobalProtect VPN](https://hub.wpi.edu/software/570/globalprotect) when off campus. Make sure to have both options set up and tested on your device to prevent any last-minute panic!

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

The terminal only has access to a few pre-approved modules you can load into your session -- you can't use apt to install anything nor use any GUI applications. List the modules currently loaded into your session as well as the modules available on the server that you can load using the commands below:

```sh
module list # Lists currently loaded modules
module avail # Lists all modules available to load
module load modulename # Load modulename into your session
module --help # Help with the module command
```

For the most part, all you'll need is `module load python` to load the latest Python version on the server into your session (3.13.1 as of this writing). Depending on your workflow, feel free to also load other modules as applicable, such as `cuda` for NVIDIA CUDA access, if you don't have them in your package requirements already.

> [!WARNING]
> `pip` does not work! The modules are self-contained -- you will have to use `python -m pip` instead to install packages:
>
> ```sh
> python -m pip install # To install any package
> python -m pip freeze > requirements.txt # Freezing venv requirements
> ```
> `python -m venv` still works the same as before when maintaining virtual environments. **Please use virtual environments; it will make your development on the cluster much easier.**

> [!TIP]
> Take advantage of the compute power to install your packages and save time! See '[Interactive Compute Access](#interactive-compute-access)' to learn about using `sinteractive` to do it.

Unless you're very familiar with [Vim](https://www.vim.org/) or terminal editors in general, the best way is to clone a git repository into your account file system, then use VS Code on the outside to modify code before pulling changes into the session. You can also attach VS Code to your account on the Turing cluster using the [SSH FS Extension](https://marketplace.visualstudio.com/items?itemName=Kelvin.vscode-sshfs), which allows you to view the file system and work with the cluster shell just like a normal folder on your local machine.

## SLURM and Running Compute Jobs

SLURM is an open-source cluster management and job scheduling system deployed on the Turing cluster; [read the user documentation to know more](https://slurm.schedmd.com/quickstart.html). Most of your interation with SLURM will be to queue compute jobs to leverage HPC resources to train and test your neural network models.

### Scheduling SLURM Jobs

> TODO: Complete

> [!TIP]
> You can use the [Job Composer](https://ondemand.turing.wpi.edu/pun/sys/myjobs) on the OnDemand online portal for an easier way to interact with the Job Scheduler!

### Interactive Compute Access

Aside from simply setting up jobs, you can also use `sinteractive` to request timed access to compute resources to run commands interactively:

```sh
sinteractive # This will start interactive prompts for resource allocation

# You will be prompted to specify resource allocation
INFO: >Please enter your resource requirements.<
How many CPU cores? :: 4
How many GPUs? :: 2 # Maximum limit as of this writing
GPU Type (or leave blank for any)? :: 
How much memory (in MB)? :: 4096
How many minutes do you need? :: 120 # Maximum limit as of this writing
What partition? :: academic

# SLURM will start allocating your resources (or throw an error if you break limits such as >2 GPUs requested)
INFO: Running srun to get shell on compute node:
INFO: srun -N 1 -n 4 --mem=4096 --time=10 --partition=academic --gres=gpu:2 --pty /usr/bin/bash
srun: job 1161802 queued and waiting for resources
srun: job 1161802 has been allocated resources

# Your command prompt will now change to the following:
username@gpu-X-YY:~$
```

## Further Reading

- [Turing FAQ](https://docs.turing.wpi.edu/help/faq/)
- [WPI Common Computational Infrastructure](https://arc.wpi.edu/wp-content/uploads/2024/11/WPI-Common-Compute-facilities-and-resources-2024-Nov-1.pdf)