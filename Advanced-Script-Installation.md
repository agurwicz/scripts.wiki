# Introduction
The intention of the advanced installation is to minimize the command overhead to run the scripts.

Be sure to complete the [Basic Installation](Basic-Script-Installation) first.

# Source Path
Add the [`src`](../blob/main/src) directory to `$PATH` environmental variable for access from anywhere.

# macOS/Linux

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

# Windows
## Call Without Using `python`

We make use of Windows' file associations to run with `<script>.py` instead of `python <script>.py`. 
It usually suffices to right-click on a Python file and choose a Python interpreter to always open with.

If this doesn't work or leads to errors, a solution is to run the following (or some of the commands) under an elevated command prompt:
```bat
reg delete "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.py\UserChoice" /f
reg add "HKEY_CLASSES_ROOT\Applications\python.exe\shell\open\command" /ve /t REG_SZ /f /d "\"<python_path>\python.exe\" \"%1\" %*"
assoc .py=Python.File && ftype Python.File="<python_path>" "%1" %*
```
Where `<python_path>` is the path to a Python interpreter (see [Python Path](#python-path)).

Please note:
- It may be necessary to log out and log back in.
- Restarting the command window is required.

## Remove File Extension Requirement
To run only with `<script>`, without the extension, add `.PY` to the `PATHEXT` environment variable.

Please note:
- It may be necessary to log out and log back in.
- Restarting the command window is required.