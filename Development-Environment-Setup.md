# VS Code + WSL Development Environment Setup

<details>
<summary><b>Table of Contents</b></summary>

- [Basic Installation](#basic-installation)
- [Interactive Development with Virtual Environments](#interactive-development-with-virtual-environments)
- [Further Reading](#further-reading)
</details>

While I recommend natively installing Linux -- either [dual-booting both OSes](https://www.howtogeek.com/i-daily-drive-both-windows-and-linux-heres-why/) if you want to keep using Windows like me, or [using Linux as your daily driver](https://www.howtogeek.com/i-am-not-a-programmer-but-linux-is-my-daily-driver/) -- I make extensive use of the [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/about) virtualization environment connected to Visual Studio Code for most of my development needs.

> [!IMPORTANT]
> This is an abridged version of the [official Microsoft tutorial](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode) with a few additional sections. Visit the link to read more of the Microsoft documentation and get help with any troubleshooting.
>
> If you are a student, you may also require access to your university's [High-Performance Computing Turing Cluster](https://arc.wpi.edu/computing/). Your professor/TA will be able to assist you with getting access; [[WPI students can refer to this wiki page|wpi-turing-cluster]].

## Basic Installation

Start by installing the following on your Windows 10/11 machine:

- [WSL Ubuntu 24.04](https://learn.microsoft.com/en-us/windows/wsl/install): This is the distro I used for this repository
- [VS Code](https://apps.microsoft.com/detail/xp9khm4bk9fz7q?hl=en-us&gl=US): The Microsoft Store is the easiest place to install it from

Follow the links in the list to learn how to install them, then set up your username and password on WSL and run the standard update commands:

```sh
sudo apt update
sudo apt upgrade
# You don't need to run the command below but I'm a bit particular about housekeeping
sudo apt autoremove 
```

Open VS Code from WSL by running the `code` command in the terminal. The [Remote Development Extension](https://code.visualstudio.com/docs/remote/remote-overview) should install itself in the process. If everything goes well, VS Code will connect to the WSL kernel and the bottom left corner will read `WSL: Ubuntu-24.04`. You are now ready for development!

> [!TIP]
> At this point, you should also set up Git / GitHub CLI to clone repositories, GPG to sign commits, etc. before proceeding! Commit signing doesn't work out-of-the-box in this environment, so [this GitHub gist details the recommended method](https://gist.github.com/matthiasr/473072eeffe449459e3ccd0f5192afc7).

## Interactive Development with Virtual Environments

Some of my initial work in this repository uses [Jupyter Notebooks](https://jupyter.org/) and/or VS Code's [Python Interactive Windows](https://code.visualstudio.com/docs/python/jupyter-support-py). This helped me to test my code block-by-block and finalize my logic. If you wish to run these specific files, install the [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) to enable support within VS Code; you may also have to install the corresponding Python packages.

> [!CAUTION]
> [Virtual environments are the preferred method for Python development!](https://stackoverflow.com/a/23948367) If you're only using your WSL/Linux installation for this course and don't care about package conflicts, feel free to ignore this warning.

Start by creating your Python virtual environment:

```sh
# Replace 'venv-name' with your choice of folder path
python -m venv venv-name
# Make sure to activate your virtual environment
source venv-name/bin/activate
```

You should now see your terminal prompt change to include the name of your virtual environment:

```sh
user@MACHINE:/path$ # Before
(venv-name) user@MACHINE:/path$ # After
```

You are now ready to start installing packages! The main packages I used were:

- [NumPy](https://numpy.org/): Basic math and linear algebra functions
- [SciPy](https://scipy.org/): Advanced math operations
- [SciKit Learn](https://scikit-learn.org/stable/index.html): Basic machine learning
- [OpenCV](https://opencv.org/): Image processing and computer vision
- [PyTorch](https://pytorch.org/): Deep learning neural networks and operations

The above is a non-exhaustive list of packages you'll need, but these are the core ones you need to begin. You may use `pip install` to install each one of them.

> [!NOTE]
> I used `pip` to maintain my packages as it was more convenient for individual collaboration. If you're using `conda`/`miniconda` instead , you'll need to [adapt the commands accordingly](https://docs.conda.io/projects/conda/en/stable/user-guide/getting-started.html).

I've maintained a [`requirements.txt`](https://github.com/neehalsharrma/RBE549-S25-S01/blob/b71f83a4bb78e390649d98f0aa7d37b17adac2c7/requirements.txt) file that should contain all the packages you'll ever need to run code in this repository. You can also install the packages you need and save the list to make reinstallation easier:

```sh
# Make sure the venv is activated and you're in the same directory as the file
pip install -r requirements.txt

# Later, if you've added more packages and want to 'save' the requirements file
pip freeze > requirements.txt # This will output a file in the directory you're in
```

> [!TIP]
> VS Code's Interactive Development workflow also includes easy ways to set up `venv`/`conda` environments to integrate with your current workspace. [Follow this link to know how!](https://code.visualstudio.com/docs/python/environments#_creating-environments)

## All Done!

You should now be fully ready to start developing your own code! Use the embedded links as well as those in the 'Further Reading' section to troubleshoot issues and learn more about each of the components discussed here.

## Further Reading

- [Developing in WSL](https://code.visualstudio.com/docs/remote/wsl)
- [Introduction to Git in VS Code](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git)
- [Commit Signing with GPG4Win](https://github.com/microsoft/vscode/wiki/Commit-Signing)
- [Jupyter Notebooks in VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
- [`conda` vs `pip`](https://stackoverflow.com/a/20994790)