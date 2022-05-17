# Initial Setup (Linux)

First, you'll need a machine running Linux that supports `apt` package handling. For example, Debian/Ubuntu (Ubuntu being easiest in my opinion).

If you don't have a server or a computer with such an operating system, worry not! There's lots of things you can do.

## Setup for WSL (optional)

For starters, if you want to host this locally (on your personal computer), but you don't want to leave the comfort of Windows, you can install WSL - Windows subsystem for Linux (Linux subsystem on Windows, but Microsoft wanted their name first). This can be installed by opening a PowerShell terminal as an administrator and typing `wsl --install`. After that's finished, go into the Microsoft store and download Ubuntu or some version of Ubuntu like Ubuntu 20.04. Additionally, I recommend installing a nicer terminal than plain CMD or PowerShell. Windows Terminal, also available on the MS store, is a good choice.

After you've installed WSL Ubuntu, you can start a Linux session by opening Windows Terminal and selecting your session using the down-facing caret next to your current tab, or by simply running the Ubuntu app from your Start menu (or wherever you've installed it and have a shortcut handy).

Now you're ready to go! You are limited in what you can do with WSL, such as not being able to run services as you would a dedicated host, but you can utilize something like `tmux` or `screen` to run both the bot and web panel in the background.

# Actually Getting Started

***

Note:

This is written with the expectation you are running a server remotely, such as AWS EC2, MS Azure, Oracle Compute, or... you know... any machine that isn't the computer you're currently sitting in front of.

***

### Download the Installer Script

First create 2 SSH connections to your server using a terminal. You will use one for installing the necessary files and the other for following some prompts.

Run this command in one terminal:

```
curl -L -O https://github.com/ChrisOfNormandy/server-watchcat/releases/download/beta-indev/install.sh && sudo chmod +x install.sh && ./install.sh
```

This will ask if you want to continue overwriting existing files. If you’ve already installed the service, it will update core files.

If you need a clean install, run this first:

```
rm -r FILE_PATH

Like: rm -r ~/watchcat_beta_1.0.0
```

A bunch of text will start flying and you may be prompted to select y/n (yes or no) for some installations.

#### Required Packages

What’s being installed?

- **NodeJS**, which is used for the bot and panel.
- **Java** via OpenJDK (version 11, used for MC / Forge 1.16.5)
    - If you plan on using different versions of Minecraft, double check what version of Java is required. <1.16.5 may require Java 8, and 1.18 Java 17.
    - You can install OpenJDK using `sudo apt-get install openjdk-11-jdk`, replacing `11` with whatever version of Java you require.
- **Build-essential**, used for the bot and panel.
- **Unzip**, used for unzipping the zip archive fetched from GitHub.
- **Firewall-cmd**, used for accessing the panel (it’s a nice thing to use for managing firewalls)
    - Beta notice: this may not install via the installer, but you can do so by running: `sudo apt-get install firewalld`.

### Moving Service Files

The next 1 or 2 selection prompt for Yes or No will tell you to run a command that copies a downloaded service file to a specific directory. This is where the second terminal comes in.

Take the command you’re given and run it in the second terminal. If it throws an error, do this:

```
cd /lib/systemd/system
sudo cp ~/watchcat_XX_XXXX/watchcatSERVICE.service watchcatSERVICE.service
```

(Be sure to change the names to the install folder + service name)

You’ll do this with two different files, so be aware of that.

***

NOTICE

The initial version has a typo for the required path for the move location. See [here](https://github.com/ChrisOfNormandy/server-watchcat/wiki/Beta-Testing-Information#installer-issues) for a list of known issues.

***

After those prompts, you should see everything run its course. Restart the systemd daemon, then start the services.

After that, you’ll be greeted with a wall of text with some example commands on how to establish logging for both services. You’ll want to do this. Simply follow the instructions provided.

### Firewall

Next, set up the firewall.

Run the following:

sudo firewall-cmd –zone=public –permanent –add-port=8000/tcp
sudo firewall-cmd –reload

(the hyphens in front of zone, permanent, add and reload are DOUBLE HYPENS)

Then restart the panel by running:

sudo systemctl restart watchcatpanel

And away you go! Connect to your server by copying the instance public IPv4 and the port, typed in a browser like so:

xxx.xxx.xxx.xxx:8000

If you haven't set up port forwarding for your machine, be sure to do so. There's lots of resources online for how to do so. I'm not going to go into detail on how to fully set up a Minecraft server beyond this system, as it's been covered in many, many places online.

### Establishing Logging

```
sudo nano /etc/systemd/journald.conf

# Change '#Storage=auto' to 'Storage=persistent'
# 'ctrl + x' to save and exit.

# Restart the service:

sudo systemctl restart systemd-journald

# Then to view service logs:

journalctl -f -o cat -u watchcatpanel
journalctl -f -o cat -u watchcatbot

# To start / stop / restart each service:

sudo systemctl start|stop|restart watchcatpanel
sudo systemctl start|stop|restart watchcatbot

# (ex: sudo systemctl restart watchcatpanel)
```

I strongly suggest setting up alias commands for basic functions like restarting each service and / or printing logs for each service.

You can do so by editing the `bash_aliases` file:
```
sudo nano ~/.bash_aliases

# (inside the file)
alias panel-logs='journalctl -f -o cat -u watchcatpanel'
alias bot-logs='journalctl -f -o cat -u watchcatbot'
alias panel-restart='sudo systemctl restart watchcatpanel'
alias bot-restart='sudo systemctl restart watchcatbot'

# (save and exit)

source ~/.bash_aliases
# or restart your bash session / terminal

```

# Install Setup (Windows)

My installer is a shell script intended to run on Linux or WSL systems. I am "one of those people" that considers Linux the best option for running dedicated servers, given how simple it is and how little space it can occupy on a host machine.

If you'd rather run this program on Windows, this is 100% possible with a little manual setup, as the installer will not work. I may write a PowerShell script in the future, but this is not high on my priorities list.

## Requirements

You need to download NodeJS (version 18 is latest as-of writing this) and run the following commands using CMD or PowerShell within the ServerWatchCat directory:

```
npm install -g yarn@latest

(after it finishes)
yarn

(move to bot directory)
cd bot
yarn
```

You can start the panel by running `yarn start` in the project directory, and the bot by running `yarn runBot`.

Please keep in mind I am developing this with the intention of hosting on Linux systems, so if you encounter any issues with setup and usage of this project, they will be fairly low in priority for immediate fixes. I can, however, provide feedback "at-a-glance" if issues appear to be related to core functions of the project (not installation and not Minecraft functionality).

I hope you can understand my reasoning for this... I like Windows for **client OS use**. Beyond that, I'm used to accessing servers via SSH, so I expect use cases for this project similarly.

Additional support may be available in the future as development progresses.

Enjoy!