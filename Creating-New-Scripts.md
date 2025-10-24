# Creating New Scripts

New scripts should inherit from `_basescript.BaseScript`.

## Abstract Function Implementation

The following are abstract functions in `BaseScript` that must be implemented in the new script:

- Property `_description`:
Returns a string describing the script's purpose.
Used in the help option.
- Property `_variables_to_check`:
Returns a list with variables that need to be defined in `variables.xml`.
- Method `parse_arguments`:
Adds arguments to `self._argument_parser`.
Returns a call to `BaseScript.parse_arguments`.
- Method `run`:
Implements the main logic of the script.

## Useful Variables and Methods

The following are available for use:
- `self._variables`: Variables loaded from `variables.xml`.
- `self._arguments`: User-provided arguments.
- `self._is_windows`: Returns if the script is being run on Windows.
Useful to separate OS-specific logic when necessary, though scripts should aim to keep platform-independent behavior whenever possible.
- All (non-private) methods defined in `BaseScript`.