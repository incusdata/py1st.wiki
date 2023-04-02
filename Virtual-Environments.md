It is a painful reality that we often need to manage different versions of Python and different versions of libraries for different projects. To alleviate some of this pain, *virtual environments* can be created, which contains a version of Python, and required libraries for a project — generally speaking, one virtual environment per project.

# Environment Management

To create and maintain a virtual environment in Python, it's best to use the built-in **venv** module in Python 3. There are other third party options to create and manage virtual en&shy;vi&shy;ron&shy;ments, like **conda**, **poetry**, **virtualenv**, etc., but **venv** is at least standard. Here we detail the steps to create, activate, and main&shy;tain a virtual environment. 

## Create Environment

Navigate to your workspace/projects directory in your shell's command-line. For example, assuming you have a direc&shy;tory like:<br>
&nbsp;&nbsp;&nbsp;&nbsp; `$HOME/work/python` on macOS or Linux, or<br>
&nbsp;&nbsp;&nbsp;&nbsp; `$Env:USERPROFILE/work/python` on Windows.

This directory we shall designate as your ‹*workspace*›. It can be *any* direc&shy;tory, as long as you asso&shy;ciate what&shy;ever you choose with: ‹*workspace*›.

```sh
$> cd ‹workspace›
```

Run the following command to create a virtual environment named ‹*venv*›; you can use any name but should follow identi&shy;fier naming rules as good practice (only alphabetic characters, and maybe underscores (_).

```sh
#= sh
$> python3 -m venv ‹venv› 
#= pwsh
$> python -m venv ‹venv›
```

A new directory with the name ‹*venv*› will be created in the current directory. Run `venv --help` to see other options you may find useful.

| ℹ️ **NOTE** — Python Executable Naming |
|:--------------------------------------|
| On Linux and macOS, you are normally safer running **python3** as the executable name. After you have activated an environment, both **python** and **python3** commands will run the Python executable from that enviroment. This is not an issue on Windows. |

## Activate Environment

To use this new ‹*venv*› environment, we must *activate* it. This simply means a script is *sourced*, which sets your `PATH`, and some other en&shy;vi&shy;ron&shy;ment variables. To acti&shy;vate the virtual en&shy;vi&shy;ron&shy;ment, run the fol&shy;low&shy;ing command:

```sh
#= sh
$> . venv/bin/activate
#= pwsh
$> . venv\Scripts\Activate.ps1
```

Take note that with **bash** and **zsh**, `.` is an alias for `source`, but the latter is not in the POSIX standard. Use `source` if you only use **bash** or **zsh**. PowerShell also do not have a `source` command, although in the above case, it was not tech&shy;ni&shy;cally necessary to source the `Activate.ps1` script.

The terminal/command prompt should now show the virtual en&shy;vi&shy;ron&shy;ment's name (e.g., `(‹venv›)… `), often in colour, depending on you shell prompt customi&shy;sation. Now you can in&shy;stall packages you need in the acti&shy;vated en&shy;vi&shy;ron&shy;ment.

Useful development package to install are: **yapf**, **black**, **pylint** and **flake8**. You can optionally install **ipython** if you like a nicer REPL than the standard Python one. For a learning en&shy;vi&shy;ron&shy;ment, we recommend iPython without reservation.

```sh
$> pip install yapf black pylint flake8 ipython
```

For future use and virtual environment duplication, save the list of in&shy;stal&shy;led packages, by creating a `requirements.txt` file (the name is just a common con&shy;vention). You must do this every time you install new packages (or remove packages).

```sh
$> pip freeze > requirements.txt
```

## Use Environment

You can use the virtual environment for multiple projects, but probably should not. If you treat this environment as a learning and ex&shy;peri&shy;men&shy;ta&shy;tion environ&shy;ment, that will be fine. If that is the case, create some directory for your scripts, e.g., `‹workspace›/learn`.

You can install, remove or update packages. You can create, delete, edit and run Python scripts, or use Python in the **python3** (or **python**) REPL.

## Deactivate Environment

At some point, you will want to deactivate the virtual environment, which simply means the values of the original `PATH` variable will be restored, and any variables the acti&shy;vation created, will be removed.

```sh
$> deactivate
```

Your shell prompt should return to normal, indicating that no Python virtual environment is active. Your system Python should now also be first in the `PATH`.

## Maintain Environment

To update packages, install new packages, or remove existing packages, ensure the en&shy;vi&shy;ron&shy;ment is [active](#activate-environment), then use **pip**. You current working directory is not significant.

```sh
$> pip install ‹old-package₁› --upgrade
$› pip install ‹new-package›
$› pip remove ‹old-package₂›
```

You can now use these new or updated packages, as long as the environment is active.

## Duplicate Environment

Due to paths being hard-coded in certain places, mainly by **pip**, we cannot trivially copy a virtual en&shy;vi&shy;ron&shy;ment directory else&shy;where. This is where the `requirements.txt` file comes in handy.

‼️ **NB** — [Deactivate](#deactivate-environment) current environment first. 

On a new machine, or different directory, [create](#create-environment) a new empty en&shy;vi&shy;ron&shy;ment. Then [activate](#activate-environment) this new environment. Now we can use **pip** and the original `requirements.txt` file, which should be copied locally.

Then, to recreate the virtual environment:

```sh
$> pip install -r requirements.txt
```

If you get errors, re-run the above command. If that does not help, you must retrace your steps or seek more experienced support.

# Docker & Podman

Using Docker for a project involves creating a `Dockerfile`, building a Docker image, and running the image in a Docker container. Docker helps you create a consistent and reproducible environment across different stages of your project's lifecycle and across different machines. Here's a step-by-step guide:

## Install Docker

Download and install Docker Desktop for your platform (Windows, macOS) from https://www.docker.com/products/docker-desktop

For Linux, follow the instructions for your distribution at https://docs.docker.com/engine/install/

Create a Dockerfile

In your project directory, create a file named `Dockerfile` (no file extension) The `Dockerfile` is a script that contains instructions to build a Docker image for your project

Specify the base image. Choose an official Python image from Docker Hub (https://hub.docker.com/_/python) that matches your desired Python version. For example, to use Python 3.9, start with:

```dockerfile
FROM python:3.9
```

Set the working directory inside the container:

```dockerfile
WORKDIR /app
```

Copy the `requirements.txt` file from your project into the container and install the required packages:

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

Copy the rest of your project files into the container:

```dockerfile
COPY . .
```

Optionally, you can set environment variables or expose a port if your application requires them:

```dockerfile
ENV VARIABLE_NAME=value
EXPOSE 8000
```

Define the default command to run when the container starts:

```dockerfile
    CMD ["python", "‹main›.py"]
```

Build the Docker image. In your terminal/command prompt, navigate to your project directory where the `Dockerfile` is located. Run the following command to build the Docker image, replacing ‹*image-name*› with a name for your image:

```sh
$> docker build -t ‹image-name› .
```

Run the Docker container. After the image is built, you can run it in a Docker container using the following command, replacing your_image_name with the name you used earlier:

```sh
$> docker run -it --rm ‹image-name› 
```

If you need to map ports, use the `-p` flag:

```sh
$> docker run -it --rm -p host_port:container_port your_image_name
```

Manage your Docker images and containers.

To list all Docker images on your machine, run:

```sh
$> docker images
```

To remove a Docker image, run:

```sh
$> docker rmi ‹image-name›
```

To list all running Docker containers, run the following. Take note of the con&shy;tainer ID, which you may need for other commands.

```sh
$> docker ps
```

To stop a running Docker container, run:

```
$> docker stop ‹container-id›
```

By following these steps, you can use Docker to create a consistent en&shy;vi&shy;ron&shy;ment for your Python pro&shy;ject and share it with others or deploy it to pro&shy;duct&shy;ion. Here is a complete `Dockerfile` example.

```dockerfile
# Base image
FROM python:3.10

# Set the working directory
WORKDIR /‹app›

# Copy requirements.txt and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the project files
COPY . .

# Optional: Set environment variables
# ENV VARIABLE_NAME=value

# Optional: Expose a port
# EXPOSE 8000

# Default command to run when the container starts
CMD ["python", "‹main›.py"]
```

You can put the following in a shell script to start the container and run your appli&shy;cation.

```sh
#!/usr/bin/env sh
#
# Run a docker script with a mapped port.
#
docker build -t ‹image-name› .
docker run -it --rm -p ‹host-port›:‹container-port› ‹image-name›
```

The `‹host-port›:‹container-port›` part is optional. And, for interest's sake, here is a `Dockerfile` for Python 3.10 *and* VSCode server (**code-server**). You can then develop in your browser, inside the Docker container:

```dockerfile
# Base image
FROM python:3.10-slim-buster

# Install dependencies required for code-server
RUN apt-get update && apt-get install -y \
    curl \
    unzip \
    git \
    sudo

# Create a non-root user with sudo access
RUN useradd -m vscode && echo "vscode:vscode" \
    | chpasswd && adduser vscode sudo
USER vscode
WORKDIR /home/vscode

# Install code-server
RUN curl -fsSL https://code-server.dev/install.sh | sh

# Set the code-server working directory
ENV CODE_SERVER_WORKING_DIRECTORY=/home/vscode/workspace

# Expose the code-server port
EXPOSE 8080

# Start code-server
CMD ["code-server", "--bind-addr", "0.0.0.0:8080", \
     "--auth", "none", "--disable-telemetry", \
     "--disable-update-check", "--disable-ssh"]
```

This is a similar to the setup you will find at GitHub Codespaces.

After running the container, you can access the VSCode Server in your browser at http://localhost:8080.

Note that the `Dockerfile` above uses the `--auth none` flag, which disables auth&shy;enti&shy;ca&shy;tion for `code-server`. This is not re&shy;com&shy;men&shy;ded for pro&shy;duc&shy;tion use. In a real-world scenario, you should set up proper auth&shy;en&shy;ti&shy;ca&shy;tion to pro&shy;tect your develop&shy;ment en&shy;vi&shy;ron&shy;ment.

See the official [code-server documentation][gh-codeserver-readme] for more about code-server con&shy;fi&shy;gu&shy;ra&shy;tion and authentication options.

[gh-codeserver-readme]:
   https://github.com/cdr/code-server/blob/main/docs/README.md
   "GitHub — Code-Server / docs / README.md"

# Summary

This is all very tedious, but we're afraid that is just the current state of affairs. The sooner you become familiar with virtual en&shy;vi&shy;ron&shy;ments, the more you will benefit. Using **docker** or **podman** requires yet more in&shy;volve&shy;ment, but is a common solution.

## Virtual Environments

**Linux/macOS**

```sh
#= sh ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
$> cd ‹workspace› ; mkdir learn ; cd learn
$> pip -m venv myenv
$> . myenv/bin/activate 
$> mkdir src ; cd src
## edit/run scripts, install packages, etc. 
$> deactivate
```

**Window+PowerShell**

```ps1
#= pwsh ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
$> cd ‹workspace› ; mkdir learn ; cd learn
$> pip -m venv myenv
$> . myenv/Scripts/Activate.ps1
$> mkdir src ; cd src
## edit/run scripts, install packages, etc. 
$> deactivate
```
