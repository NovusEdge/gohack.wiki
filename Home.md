### About

`gohack` is a hacking-tools utility written in go.

***

### Installation

- Linux:
```shell
# Navigate to suitable installation location
git clone https://github.com/NovusEdge/gohack
cd gohack && python3 setup.py
cd

# To add to PATH:
export PATH=$PATH:PATH_TO_INSTALL_LOCATION/gohack/src/bin

# Set GOHACKPATH:
export GOHACKPATH=PATH_TO_INSTALL_LOCATION/gohack
```

**Note**: *A suitable location for installation may be either the home-directory: `~` or the `/usr/local` directory*
**Note**: _`GOHACKPATH` is **required** so please add it to the system environment._ 

<br>

- Windows:
```powershell
<# For installation in some specific location, replace %homepath% with the path to the directory. #>
cd %homepath%
git clone https://github.com/NovusEdge/gohack
cd gohack
py setup.py

SETX GOHACKPATH "PATH_TO_INSTALL_LOCATION/gohack"
```

***

### Usage

For general help and usage of all available commands:
```shell
gohack help
```

For some specific tool:
```shell
gohack help <tool name/alias>
```

