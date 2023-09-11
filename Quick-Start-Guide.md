### Installation

Download the relevant software for your operating system:

- Linux: HexWalk-x86_64.AppImage 
- Mac: HexWalk_1.1.0_MacOS.dmg 
- Windows: hexwalk_1.1.0_Windows_x64.zip 

### Binwalk dependency

To use binwalk functionalities you must also have binwalk installed on your system:

You can easily do that under linux with you distribution package manager, on Debian system:

`sudo apt install binwalk`

On Mac systems you can do:

`brew install binwalk`

You can also install binwalk with pip:

`pip install binwalk`

For Windows, Binwalk support is experimental, it is done using a python helper file that launches the commands and must be on the same path of hexwalk.exe. in order for binwalk support to work on Windows it is necessary to install Python and to install binwalk, at the moment of writing on windows it is supported up to binwalk 2.1.1, sources of binwalk_2.1.1 are supplied inside the binwalk_windows folder. To install it on Windows just run:
`python setup.py install`

EDIT:
from release 1.4.2 binwalk executables are included in the windows release folder, so it is just necessary to install Python on Windows, then the binwalk files are resolved automatically.



