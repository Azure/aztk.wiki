# Writing a plugin for aztk

**WIP - Not yet available Check branch `feature/plugins`** 
## Structure
A plugin is a folder with the given structure
```
plugin-name                # Folder containing the plugin
  main.py                  # File containing the definition for the plugin
  my-script.sh
  otherfile.json
```

## Plugin definition
In the `main.py` include the following

```py
from aztk.plugins import PluginDefinition, PluginPort, PluginRunTarget

def definition():
    return PluginDefinition(
        name="my_plugin_name",
        ports=[
            PluginPort(
              internal=1234,
              public=True
            ),
            PluginPort(
              name="Secondary UI", # You can provide a name if having multiple ports to open to differentiate them
              internal=1234,
              public=4321,         # If you want to have the public port different you can also provide value here
            )
        ],
        runOn=PluginRunTarget.Master,
        execute="my-script.sh",
        files=[
            "my-script.sh",
        ],
        args=[
            "arg1",
        ]
    )

```

## Plugin arguments
Each plugin can have its own arguments

#### Step 1: `Required` List available arguments 
For that add a list of string corresponding to the argument names in the plugin definition
```py
from aztk.error import InvalidPluginConfigurationError

def definition():
    return PluginDefinition(
        ...
        args=[
            "required_arg",
            ("optional_arg", "default-value"),
        ]
    )
```

#### Step 2: `Optional` Add validation for arguments
Add a `validate_args` method in `main.py` of the plugin. Each argument this method take are the same as defined above
```py
def validate_args(required_arg, optional_arg):
    if required_arg === "invalid":
        raise InvalidPluginConfigurationError("Arg 1 is invalid.")
```