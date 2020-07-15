### Prerequisites
- [.NET Core 5.0](https://dotnet.microsoft.com/download/dotnet/5.0)

***

# Windows
## Installer
- Install:
    - Choose build based on your OS:
        - [x86] https://github.com/fabasoad/ghacu/releases/download/v2.0.1/ghacu-2.0.1-win-x86.exe
        - [x64] https://github.com/fabasoad/ghacu/releases/download/v2.0.1/ghacu-2.0.1-win-x64.exe
    - [Add application path](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho) to `PATH` environment variable.
- Uninstall:
    - Remove application path from `PATH` environment variable.
    - Go to _Settings_ -> _Applications_, find it in list and click "Uninstall".
## Manually
- Install:
    - Choose build based on your OS:
        - [x86] https://github.com/fabasoad/ghacu/releases/download/v2.0.1/ghacu-2.0.1-win-x86.tgz
        - [x64] https://github.com/fabasoad/ghacu/releases/download/v2.0.1/ghacu-2.0.1-win-x64.tgz
    - [Add application path](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho) to `PATH` environment variable.
- Uninstall:
    - Remove application path from `PATH` environment variable.
    - Just delete application folder.
# Linux
```bash
# Install:
curl https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/bash/install-ghacu-linux.sh | bash
# Uninstall:
curl https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/bash/uninstall-ghacu-linux.sh | bash
```
# MacOS
```bash
# Install
curl https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/bash/install-ghacu-osx.sh | bash
# Uninstall
curl https://raw.githubusercontent.com/fabasoad/ghacu/main/scripts/bash/uninstall-ghacu-osx.sh | bash
```