# Getting Started with QuickConfigTemplates

**Running from Compiled for Windows**
1. Download the compiled version from the [releases section](https://github.com/btr1975/QuickConfigTemplates/releases) on GitHub.
2. Unzip the the app to where you want to store it on your desktop.
3. Run the EXE from inside the folder, or create a alias to it on your desktop.
4. By default it looks for your files in the yaml folder in the app directory, and outputs configs to the Output folder.  You can modify where these folders are located by using the [config.yml](https://github.com/btr1975/QuickConfigTemplates/wiki/Using-the-config.yml) in the Data folder.

**Running from Source**
1. Download the source from the [releases section](https://github.com/btr1975/QuickConfigTemplates/releases) on GitHub.
2. Unzip the source to where you want to store it.  Change the COMPILED flag in the __main__.py to False, and create either a [virtualenv](https://virtualenv.pypa.io/en/stable/), or just use [pipenv](https://docs.pipenv.org/) to create an environment to run it in.  I wrote it using Python 3.5.2.
3. Run the script.
4. By default it looks for your files in the yaml folder in the app directory, and outputs configs to the Output folder.  You can modify where these folders are located by using the [config.yml](https://github.com/btr1975/QuickConfigTemplates/wiki/Using-the-config.yml) in the Data folder.