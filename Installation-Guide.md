# Installation Guide
## Python Installation
### Windows and MacOS
1. Go to the [official Python Website](https://www.python.org/downloads/) and download the latest version of Python.
2. Run the installer
3. When the installer prompts you: Check the box `Add Python 3.9 to PATH`

### Linux
Install the python (or python3) package with your package manager.
For Ubuntu/Debian:
`sudo apt install python3`

For Arch Linux:
`sudo pacman -S python`


***

## Dependencies
You need the following dependencies to run certain parts of this program:
### How to install missing dependencies:
1. Open your command-line (Windows: cmd.exe, MacOS: terminal, Linux: bash)
2. Type: `pip install <dependency-name>`

If you have python and python3 installed, you need to install the dependencies with `pip3 install <dependency-name>`
You can get your python version with `python --version`. If it is version 2.x you need to upgrade to version 3 or use `python3 --version` to use the version 3.x.

#### Turtle Projects and Plotting:
* `numpy`
* `matplotlib`
* `turtle`
* `random`
* `math`
#### Python Beginners Guide
* `jupyterlab`
* `ipyturtle` (enable this with `jupyter nbextension enable --py --sys-prefix ipyturtle` after installation)

***

## Getting the files
### Downloading the release
Go to the [releases page](https://github.com/MaFeLP/Light-and-Schools/releases) and download to latest release. Then unzip the archive to a folder you are going to work in.
### Downloading from "sources"
* On Windows and MacOs:
  1. Go to the [main page](https://github.com/MaFeLP/Light-and-Schools/)
  2. Click on the green button labeled `code` on the top right corner of the file-browser.
  3. Choose one fitting option:
* On Linux:
Paste this command (`git clone https://github.com/MaFeLP/Light-and-Schools.git`) into your terminal and hit enter.