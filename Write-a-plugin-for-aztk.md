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
              remote=1234,
              local=1234,
            ),
            PluginPort(
              name="Secondary UI", # You can provide a name if having multiple ports to open to differentiate them
              remote=1234,
              local=1234,
            )
        ],
        runOn=PluginRunTarget.Master,
        execute="my-script.sh",
        files=[
            "my-script.sh",
        ],
    )

```