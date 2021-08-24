
# Installing Ubuntu environment
Download from the microsoft store: `Ubuntu 20.04` and `Terminal`
- Ubuntu 20.04 will install the OS and a basic ubuntu terminal
- Terminal: is an advanced terminal that is configurable

**Set default bash in Terminal:** Open 'Terminal' and go to configurations, there we will select Ubuntu as the default profile.

NOTE: Set symbolic links using using the comand `ln -s <path>`
# Installing WSL
### Enabling windows developer mode
First of all we need to enable the _developer mode_ of Windows.
Follow the guide from Huawei: [Enabling Developer Mode in Windows](https://consumer.huawei.com/en/support/content/en-us15594140/)
### Enabling WSL windows feature
Follow the guide from microsoft: [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/es-es/windows/wsl/install-win10)
Or just open a powershell with admin permission and run `wsl --install`. After the installation, **reboot** the system.

After the boot, with the WSL installed and enabled, we can check the version using the comand: `wsl -l -v`. The next table will be print:

| NAME  | STATE  | VERSION |
|---|---|---|
| UBUNTU | Running  | 2  |

**We must have selected the Ubuntu and the version 2** (Docker dosn't run with version 1)

# Useful tools:
A list of tools that are very useful or nice to have.
## dos2unix tool
This program will replace all instances of '\r' (created by windows) with '\n' (used by unix) given a list of files. 
Is installed by:
```
sudo apt-get update
sudo apt-get install dos2unix
```
And can be executed by: `dos2unix <file>`


## Visual Studio Code Ide

Install the IDE: [Visual Studio Code Official webpage](https://code.visualstudio.com/download)
And enable the comand `code .` in order to open the VSCode in this specific path by enabling the option of _"Install 'code' command in PATH command"_

