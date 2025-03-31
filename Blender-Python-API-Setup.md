# Blender Development Environment Setup

<details>
<summary><b>TABLE OF CONTENTS</b></summary>

- [Installation and Setup](#installation-and-setup)
- [Basic API Glossary](#basic-api-glossary)
- [Further Reading](#further-reading)

---

</details>

Blender is a powerful 3D animation software that comes in handy during the [[Einstein Vision Project|P3: Einstein Vision]] to render camera views and create easy visualization renders of your CV pipelines. The [Blender Python API](https://docs.blender.org/api/current/index.html) provides extensive references to understand how to develop scripts that use the Blender runtime without having to manually operate the application.

> [!IMPORTANT]
> This tutorial uses [Blender 4.4](https://www.blender.org/download/releases/4-4/) -- I didn't recognize the version I was using until much later. While we aren't using any experimental Blender features, I still recommend using the most recent LTS release ([4.2 LTS](https://www.blender.org/download/releases/4-2/) as of this writing) instead to eliminate any annoying non-LTS bugs.
>
> I also assume that you're running a Linux system at least similar in make up to mine as detailed in the '[Development Environment Setup](https://github.com/neehalsharrma/RBE549-S25-S01/wiki/Development-Environment-Setup)' page, but most of the content is fairly adaptable to almost all systems.

## Installation and Setup

Start by installing Blender. You may either download the release from the website and [extract the tarball](https://linuxhandbook.com/basic-tar-commands/), or install the snap release from the snap store:

```sh
sudo snap install blender --classic
```

The `--classic` flag allows for the downloaded snap to function like a standard package with full access to the system. This is the default option.

Blender ships with an [embedded Python interpreter](https://docs.blender.org/api/current/info_overview.html#python-in-blender) (Python 3.11.11 as of Blender 4.4). We'll use this interpreter to create our `venv`:

```sh
# Instead of using this:
python -m venv /path/to/venv

# Use this instead (assuming you installed snap, else find the path):
/snap/blender/current/4.4/python/bin/python3.11 -m venv /path/to/venv
```

Barring this one change, the rest of the setup process should be identical. Now, any operations using the `venv` will be executed using Blender's embedded interpreter.

> [!NOTE]
> There appears to be a way to [use an external Python interpreter](https://docs.blender.org/api/current/info_tips_and_tricks.html#bundled-python-extensions), but I won't cover it in great detail for now because of its relative complexity.

Finally, install the [Blender Python API](https://pypi.org/project/bpy/) package:

```sh
pip install bpy
```

> [!NOTE]
> `bpy` seems to rely on a older version of numpy (specifically 1.26.4 as of Blender 4.4), so you may run into warnings. You'll need to reinstall the older version of numpy then:
>
> ```sh
> pip install numpy==1.26    # Use the --force-reinstall flag just in case
> ```

## Basic API Glossary

> TODO: Complete

## Further Reading
- [Classic Confinement](https://snapcraft.io/docs/classic-confinement)