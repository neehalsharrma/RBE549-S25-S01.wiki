# Blender Development Environment Setup

<details>
<summary><b>TABLE OF CONTENTS</b></summary>

- [Installation and Setup](#installation-and-setup)
- [Running Scripts](#running-scripts)
- [Further Reading](#further-reading)

---

</details>

Blender is a powerful 3D rendering application that comes in handy during the [[Einstein Vision Project|P3: Einstein Vision]] to render camera views and create easy visualization renders of your CV pipelines. The [Blender Python API](https://docs.blender.org/api/current/index.html) provides extensive references to understand how to develop scripts that use the Blender runtime without having to manually operate the application.

> [!IMPORTANT]
> This tutorial uses [Blender 4.4](https://www.blender.org/download/releases/4-4/) -- I didn't recognize the version I was using until much later. While we aren't using any experimental Blender features, I still recommend using the most recent LTS release ([4.2 LTS](https://www.blender.org/download/releases/4-2/) as of this writing) instead to eliminate any annoying non-LTS bugs.
>
> I also assume that you're running a Linux system at least similar in make up to mine as detailed in the '[Development Environment Setup](https://github.com/neehalsharrma/RBE549-S25-S01/wiki/Development-Environment-Setup)' page, but most of the content is fairly adaptable to almost all systems.

## Installation and Setup

Start by installing Blender. You may either download the release from the website and extract the tarball (`.tar.xz` or `.txz`) [using the tar command](https://linuxhandbook.com/basic-tar-commands/) or install the snap release from the snap store:

```sh
sudo snap install blender --classic
```

The `--classic` allows for the downloaded snap to function like a standard package with full access to the system. This is the default option.

## Running Scripts

> TODO: Complete

## Further Reading
- [Classic Confinement](https://snapcraft.io/docs/classic-confinement)