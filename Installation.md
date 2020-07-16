### Prerequisites
- [.NET Core 5.0](https://dotnet.microsoft.com/download/dotnet/5.0)

***

# Installer
Basically installer is a common way of installing applications on Windows. So you can easily install and uninstall it.
## Windows x86
### Install
- Download and run https://github.com/fabasoad/ghacu/releases/download/v2.0.1/ghacu-2.0.1-win-x86.exe
- [Add application path](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho) to `PATH` environment variable.
### Uninstall
- Remove application path from `PATH` environment variable.
- Go to _Settings_ -> _Applications_, find it in list and click "Uninstall".
## Windows x64
### Install
- Download and run https://github.com/fabasoad/ghacu/releases/download/v2.0.1/ghacu-2.0.1-win-x64.exe
- [Add application path](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho) to `PATH` environment variable.
### Uninstall
- Remove application path from `PATH` environment variable.
- Go to _Settings_ -> _Applications_, find it in list and click "Uninstall".
# Using script
This approach is good for automation purposes. You can use it in you GitHub Actions or any other CI. What this script does it actually downloads the latest version of `ghacu` and make it available for usage in any place on the machine. You can use either `powershell` or `bash` version (both of them do the same work).
## Windows x86
### Powershell
```powershell
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/pwsh/install-ghacu-winx86.ps1'))
```
## Windows x64
### Powershell
```powershell
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/pwsh/install-ghacu-winx64.ps1'))
```
## MacOS
### Bash
```bash
curl https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/bash/install-ghacu-osx.sh | bash
```
### Powershell
```powershell
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/pwsh/install-ghacu-osx.ps1'))
```
## Linux
### Bash
```bash
curl https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/bash/install-ghacu-osx.sh | bash
```
### Powershell
```powershell
iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/pwsh/install-ghacu-linux.ps1'))
```