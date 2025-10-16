# Basic Installation
Below, the process of installing from scratch is documented. These steps must be completed to use the utilities from this repository.

The _Advanced Installation_ is optional.  It allows for issuing the commands in a shorthand notation, but its installation is a little more complex.

## Install _Python_
Go to [python.org](https://www.python.org/) and download and run the installers for the Python versions you require.

Note the directory that _Python_ was installed to.  We will refer to this directory as `<pythondir>` in the documentation below.

## Setup the Directory Structure
1. Locate your _Python_ folder.  By default, it is located in:
    - [_Windows_] `%localappdata%\Programs\Python`
    - [_macOS_] `to_be_completed`
1. Inside, you will have one or more _Python_ versions installed (the exact _Python_ versions will depend on the ones you have installed from [python.org](https://www.python.org/)).  Also, add an `envs` directory (if it does not exist). You should have something similar to:
```
<pythondir>\envs
<pythondir>\Python310
<pythondir>\Python311
<pythondir>\Python312
```

## Install the Utilities
- Clone this repository to the desired location.
- Copy the [`variables.xml.template`](src/variables.xml.template) and rename it to `variables.xml`.

> [!IMPORTANT]
> Variables in `variables.xml` need to be defined before use. Be sure to complete the instructions in [Configure the Variables](#configure-the-ariables)

## Configure the Variables
To function, the `variables.xml` file must be configured for your system.  It is an XML file that can be edited in any text editor.  Below, the variables in the file are described.

| Variable                     | Purpose                                                                       |
|------------------------------|-------------------------------------------------------------------------------|
| `python_environments_path`   | The directory where the environments are installed. This is the `<pythondir>\envs` directory.
| `python_versions_path`       | The location _Python_ was installed to (`<pythondir>`). This is the same directory that contains the separate versions of _Python_ (_Python311_, _Python312_, et cetera).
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
