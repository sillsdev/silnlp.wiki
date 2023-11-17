## Prerequisites.
* Python version 3.7 or 3.8
* git
* Microsoft Visual C++ 14.0 or later.
* pip 
* poetry

### To install python.
Download the Windows x86-64 executable installer (or the web based version if you prefer) from [python3.8 download page](https://www.python.org/downloads/release/python-383/). Choose to install pip too and choose the option to add Python to your Path.

### To install git.
To install git visit [git for Windows](https://git-scm.com/download/win) and download the 64bit version of git. Once it is downloaded double click the file to install git. 

### To install Microsoft Visual C++
We only need the command-line tools, look for Build Tools for Visual Studio on the [Visual Studio downloads page.](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019)

### To install poetry.
Use pip to install poetry. Pip should have been installed with Python. 
For this command it doesn't matter which folder is the current working directory:
```
pip install poetry
```

### Use git to clone the silnlp repository.
In the CMD window navigate to the folder where you would like the silnlp repo to be stored. The `git clone` command will create a folder named `silnlp` in the folder where you use this command:
```
git clone https://github.com/sillsdev/silnlp
```

### Use poetry to install all the Python code required by silnlp.
First make the `silnlp` folder the current folder:
```
cd silnlp
```

Now you are ready to create a virtual environment for silnlp to keep all the packages that it requires separate from any others on your machine.
This command will create and activate a virtualenv for silnlp:
```
poetry shell
```

Now tell poetry to install all the python packages which are required by silnlp:
```
poetry install
```
This command depends upon the pyproject.toml file which is downloaded into the root folder of the silnlp repo. So there will be an error message if the current directory isn't silnlp.  Poetry will read the list of packages required from that file and install the exact version of each package.

## Set required environment variables
Most of the silnlp code relies on the SIL_NLP_DATA_PATH environment variable. If this isn't set correctly then the code will not find the data it needs.
[Set environment variables permanently](https://github.com/sillsdev/silnlp/wiki/Install-silnlp-on-Windows-10#permanently-set-environment-variables) in the Windows Settings, or temporarily set them in a command prompt with the `set` command:
```
set SIL_NLP_DATA_PATH=/my-ml-data
```
When running silnlp on data held in a Google drive then there is an additional complication caused by the space in the path. 
The Google drive top level folders are "My Drive", "Other Computers" and "Shared drives" and they all contain a space. 
You can [Download Google Drive for desktop](https://www.google.com/intl/en-GB/drive/download/) and install it. 

Then map the Google Drive to G:\ and the data is in `G:\Shared Drives\Gutenberg` 
Unfortunately this won't work because of the space in the path:
```
set SIL_NLP_DATA_PATH=G:\Shared drives\Gutenberg
```
A workaround is to create a directory link then set `SIL_NLP_DATA_PATH` to the directory link.

To create the directory link open a command prompt and use this command:
```
mklink /D C:\Gutenberg "G:\Shared drives\Gutenberg"
```
This should create the link in C:\ drive and it will look like a folder named "Gutenberg", but it should act like a shortcut to "G:\Shared drives\Gutenberg"

Then this works as the setting for the environment variable:
```
set SIL_NLP_DATA_PATH=C:\Gutenberg
```

### Permanently set environment variables
1. Open Control Panel.
2. Click on "System and Security".
3. Click on "System".
4. Under the "Device Specifications" section, in the "Related links", click "Advanced system settings".
5. Click "Environment Variables".
6. In the "System Variables" section, click "New".
7. Enter the name and value of the variable and click "Ok". Repeat for as many variables as you need.
8. Click "Ok" on the "Environment Variables" page to save your changes.
9. Close and reopen any command prompt terminals you have open for the changes to take effect.

## Plans for `pip install silnlp`
There are plans to create a pip installable package for silnlp. When that is available it should be possible to install silnlp with pip using this command.
```
pip install silnlp
```