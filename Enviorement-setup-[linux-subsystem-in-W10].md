
# Installing WSL
First of all we need to enable the _developer mode_ of Windows.
Follow the guide from Huawei: [Enabling Developer Mode in Windows](https://consumer.huawei.com/en/support/content/en-us15594140/)
## From CLI
Follow the guide from microsoft: [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/es-es/windows/wsl/install-win10)

Once WSL is installed and enabled, we can check the version using the comand: `wsl -l -v`

## Manually
Windows > programs and features > enable features of windows -> tick  “Windows Subsystem for Linux”

Then you can install any distribution from the windows store. I strongly recomend ubuntu 20.04

## Upgrade WSL 2

Download from `microsoft store` `Ubuntu 20.04` and `Terminal`

### Set default bash in Terminal:
Open Terminal and open the configuration file. Copy the `guid` id from the Ubuntu and paste it into the "defaultProfile"

home directory set-up using the comand `ln -s <path>`

# dos2unix tool

This program will replace all instances of '\r' with '\n' in a given list of files. 
Run it usign `dos2unix <file>`
```
sudo apt-get update
sudo apt-get install dos2unix
```

