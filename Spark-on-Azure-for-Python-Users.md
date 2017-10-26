# How to create a PySpark cluster on Azure with AZTK
This document is a guide for how to create a Apache Spark cluster for the PySpark user. This guide **does not** require any knowledge about Azure or cloud infrastructure.

The goal for this tutorial is to:
- Provision a Spark cluster to use PySpark with 
- To interact with said Spark cluster with a Jupyter Notebook

For this tutorial, we assume that you have the following requirements:
- [An Azure account](https://azure.microsoft.com/en-us/?cdn=disable)
- Installed [the Azure Distributed Data Engineering Toolkit (AZTK)](https://github.com/Azure/aztk/blob/master/docs/00-getting-started.md)

## Setup AZTK
In your working directory, run `aztk spark init` to initialize AZTK. This command will create a `.aztk/` folder in your working directory. Fill out the `.aztk/secrets.yaml` file with your Azure Batch and Azure Storage account secrets. We also recommend setting your ssh-key here.

For more details, see [this section](https://github.com/Azure/aztk/blob/master/docs/00-getting-started.md)

For this tutorial, please copy the folder [`aztk/custom-scripts`](https://github.com/Azure/aztk/tree/master/custom-scripts) into your working directory. This should be located in AZTK repo that you cloned when installing AZTK. _(If you are working directly in the cloned repo, you can skip this step as the `/custom-scripts` folder is already there.)_

## Provision your cluster

### Setting your Docker image and custom script
To provision your Spark cluster for Pyspark, you will need to edit `.aztk/cluster.yaml`. You need to set the parameters `docker_repo` and `custom_scripts` as follows:
```yaml
# .aztk/cluster.yaml
...
docker_repo: jiata/aztk-python:0.1.0-spark2.2.0-anaconda3-5.0.0
custom_scripts:
  - script: custom-scripts/jupyter.sh
    runOn: master
...
```
This will tell AZTK to use the __aztk-python__ image to build your cluster as well as configure Jupyter Notebook to run seamlessly after the cluster is set up.

Feel free to modify the other parameters as needed.

### (Optional) Set up [mmlspark](https://github.com/Azure/mmlspark)
To install __mmlspark__, you will need to add the following line into at the end of `.aztk/spark-defaults.conf`:
```conf
...
spark.jars.packages    Azure:mmlspark:0.9 
...
```

