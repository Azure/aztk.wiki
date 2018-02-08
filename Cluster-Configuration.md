# Cluster Configuration

After running `aztk init` you should have a `cluster.yaml` file in `.aztk` folder.

## Change the default cluster id
```yaml
id: my_new_default
```
## Custom scripts

```yaml
custom-scripts:
 - path/to/script1.sh
 - other.sh
```
## Plugins
```yaml
plugins:
  - name: jupyter
    args:
      arg1: abc
      arg2: def
```