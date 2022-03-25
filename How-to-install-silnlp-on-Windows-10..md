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

### Set required environment variables
Most of the silnlp code relies on the SIL_NLP_DATA_PATH environment variable. If this isn't set correctly then the code will not find the data it needs.

####ClearML
  When are running experiments on ClearML it should be set to `/aqua-ml-data` which on Windows you can set with the `set` command and on linux with the `export` command:
Windows:
```
set SIL_NLP_DATA_PATH=/aqua-ml-data
```
Linux:
```
export SIL_NLP_DATA_PATH=/aqua-ml-data
```
When running silnlp on data held in a Google drive then there is an additional complication caused by the space in the path. 
Google drive top level folder are "My Drive", "Other Computers" and "Shared drives"

This won't work because of the space in the path:
```
set SIL_NLP_DATA_PATH=G:\Shared drives\Gutenberg
```
A workaround for Windows involves installing Google Drive for desktop and creating a directory link. Then setting `SIL_NLP_DATA_PATH` to the directory link.

[Download Google Drive for desktop](https://www.google.com/intl/en-GB/drive/download/) and install it.
Map the drive for example to G:\

To create the directory link to make `C:\Gutenberg` a shortcut to `G:\Shared drives\Gutenberg`
Open a command prompt and use this command to create the directory link:
```
mklink /D C:\Gutenberg "G:\Shared drives\Gutenberg"
```
This should create the link in C:\ drive and it will look like a folder named Gutenberg, but it should act like a shortcut to "G:\Shared drives\Gutenberg"

Then this works as the setting for the environment variable:
```
set SIL_NLP_DATA_PATH=C:\Gutenberg
```

## Plans for `pip install silnlp`
There are plans to create a pip installable package for silnlp. When that is available it should be possible to install silnlp with pip using this command.
```
pip install silnlp
```