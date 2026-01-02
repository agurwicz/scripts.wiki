# Basic Installation
Below, the process of installing from scratch is documented. These steps must be completed to use the scripts from this repository.

The _Advanced Installation_ is optional.  It allows for issuing the commands in a shorthand notation, but its installation is a little more complex.

## Install _Python_
Go to [python.org](https://www.python.org/) and download and run the installers for the Python versions you require.

Note the directory that _Python_ was installed to.  We will refer to this directory as `<python_dir>` in the documentation below.

## Setup the Directory Structure
1. Locate your _Python_ folder.  By default, it is located in:
    - [_macOS_] `to_be_completed`
    - [_Windows_] `%localappdata%\Programs\Python`
1. Inside, you will have one or more _Python_ versions installed (the exact _Python_ versions will depend on the ones you have installed from [python.org](https://www.python.org/)).
1. Add an `envs` directory (if it does not exist).

You should have something similar to:
```bash
<python_dir>\envs
<python_dir>\Python310
<python_dir>\Python311
<python_dir>\Python312
```

## Install the Scripts
- Clone this repository to the desired location.
- Copy the [`variables.xml.template`](../blob/main/src/variables.xml.template) and rename it to `variables.xml`.

> [!IMPORTANT]
> Variables in `variables.xml` need to be defined before use. Be sure to complete the instructions in [Configure the Variables](#configure-the-variables)

## Configure the Variables
To function, the `variables.xml` file must be configured for your system.  It is an XML file that can be edited in any text editor.  Below, the variables in the file are described.

| Variable                     | Purpose                                                                       |
|------------------------------|-------------------------------------------------------------------------------|
| `python_environments_path`   | The directory where the environments are installed. This is the `<pythondir>\envs` directory.
| `python_versions_path`       | This is the directory that contains the separate versions of _Python_ (_Python311_, _Python312_, et cetera). Typically, this is the location where _Python_ was installed (`<python_dir>`).
| `vscode_path`                | The location to the _Visual Studio Code_ executable.  Optional.
| `pycharm_path`               | The location to the _PyCharm_ executable.  Optional.


Below is an example.
```xml
<variables
    python_environments_path="C:\Users\<user>\AppData\Local\Programs\Python\envs\"
    python_versions_path="C:\Users\<user>\AppData\Local\Programs\Python\"
    vscode_path="C:\Users\<user>\AppData\Local\Programs\Microsoft VS Code\Code.exe"
    pycharm_path=""
/>
```

## Python Path
Add the directory of a _Python_ interpreter to the $PATH environmental variable.  For example:
```base
<python_dir>\Python312\
```

# Advanced Installation
The intention of the advanced installation is to minimize the command overhead to run the scripts.

Be sure to complete the [Basic Installation](#basic-installation) first.

## Source Path
Add the [`src`](../blob/main/src) directory to `$PATH` environmental variable for access from anywhere.

## macOS/Linux

The shebang `#!/usr/bin/env python3` allows running with `<script>.py` instead of `python <script>.py`. 

To run only with `<script>`, without the extension, a solution is to create functions mapping each command to a script call.
For example, add the following to `.bashrc` or equivalent:
```bash
# Obtained from https://github.com/agurwicz/scripts.
for script_path in "<scripts_path>"/*; do
    if [[ -f "$script_path" && ! "$script_path" == _* ]]; then
        file_name="${script_path##*/}"
        if [[ "$script_path" == *.py  ]]; then
            run_command="/usr/bin/env python3"            
        elif [[ "$script_path" == *.sh  ]]; then
            run_command="source"  # Only bash script is `activateenv`, which requires source.
        fi
        eval "${file_name%.*}() { "$run_command" "$script_path" \${@} }"
    fi
done
unset script_path file_name run_command
```
Where `<scripts_path>` is the location of [`src`](../blob/main/src).

## Windows
### Call Without Using `python`

We make use of Windows' file associations to run with `<script>.py` instead of `python <script>.py`. 
It usually suffices to right-click on a Python file and choose a Python interpreter to always open with.

If this doesn't work or leads to errors, a solution is to run the following (or some of the commands) under an elevated command prompt:
```bat
reg delete "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.py\UserChoice" /f
reg add "HKEY_CLASSES_ROOT\Applications\python.exe\shell\open\command" /f /d "\"<python_path>\python.exe" \"%1\" %*"
assoc .py=Python.File && ftype Python.File="<python_path>" "%1" %*
```
Where `<python_path>` is the path to a Python interpreter (see [Python Path](#python-path)).

Please note:
- It may be necessary to log out and log back in.
- Restarting the command window is required.

### Remove File Extension Requirement
To run only with `<script>`, without the extension, add `.PY` to the `PATHEXT` environment variable.

Please note:
- It may be necessary to log out and log back in.
- Restarting the command window is required.