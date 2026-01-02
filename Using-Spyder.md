# Philosophy
There are competing philosophies or approaches to installing and running _Spyder_.
- Install a single version of _Spyder_ and then set the _Python_ interpreter inside _Spyder_ to target individual environments.
- Install standalone versions of _Spyder_ for each environment.

The first approach requires less hard drive space and means a consistent user experience across all environments. The second version requires more hard drive space but offers several advantages.
- The `PYTHONPATH` manager is separate for each environment. This allows adding paths to source code repositories for development work in some environments.  Other environments can omit the additional paths and install releases or release candidates for testing and production work.
- _Spyder_ can be directly launched from the environment. This means the _Python_ interpreter does not need to be set and makes switching environments easier.
- Different versions of _Spyder_ can be installed in different environments.

It is recommended to use the second method because it offers greater flexibility for use with environments.

# Installing _Spyder_
Each environment that will use _Spyder_ needs to be set up individually.
1. Activate the environment you wish to use _Spyder_ with:
```bash
python activateenv.py <environment_name>
```
2. Install any other requirements into your environment.
3. Install _Spyder_ into the environment using the command below.
```bash
python installpackages.py -e <environment_name> -a spyder
```
or activate the environment to install _Spyder_ into and then use `pip`.
```bash
pip install spyder
```

# Opening _Spyder_
To open _Spyder_ use the script:
```bash
python startspyder.py <environment_name>
```

# Using Shortcuts to Start _Spyder_
To create a _Windows_ shortcut to start _Spyder_ for different environments, create a shortcut and use the following in the _Target_ text box:
```bash
C:\Windows\System32\cmd.exe /c start "" "C:<scripts_path>\startspyder.py" <environment_name>
```

