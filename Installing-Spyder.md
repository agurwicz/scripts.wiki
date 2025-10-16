# Install the Executable
Install a standalone _Spyder_ package.  Use the [Spyder Download Page](https://docs.spyder-ide.org/current/installation.html) to download the installer.  This only needs to be done once.

# Setup _Spyder_ for an Environment
Each environment that will use _Sypder_ needs to be setup individually.
1. Activate the environment you wish to use _Spyder_with.
```bash
python activateenv.py <environment_name>
```
2. Install any other requirements into your environment.
3. Install the _Spyder_ components into the environment using the command below.
```bash
python installpackages.py spyder
```
