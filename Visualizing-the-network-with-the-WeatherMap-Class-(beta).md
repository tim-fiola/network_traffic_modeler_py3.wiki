# The WeatherMap class beta feature provides an interactive visualization of the network.  

## Additional packages needed to use WeatherMap Class
The WeatherMap class is a beta feature and requires two additional packages to be installed.  

```
pip3 install dash
pip3 install dash-cytoscape
```

These packages are not part of the requirements for the general pyNTM package install.  These must be explicitly installed.


## Sample Use Of WeatherMap Class
Below is a simple example for use as a script called by python3.  The 'model_test_topology_multidigraph' file is available [here](https://github.com/tim-fiola/network_traffic_modeler_py3/blob/master/examples/model_test_topology_multidigraph.csv).

```
from pyNTM import FlexModel
from pyNTM.weathermap import WeatherMap

model = FlexModel.load_model_file('model_test_topology_multidigraph.csv')

vis = WeatherMap(model)

vis.create_weathermap()
```


## Known Issues With WeatherMap
* Superficial message upon import of pyNTM classes
```
>>> from pyNTM import PerformanceModel
Error during import: No module named 'dash'. dash, dash_cytoscape,
    dash_core_components, and dash_html_components modules are
    required for the visualization_utility to run.

    This visualization utility is a beta feature and so all of its
    dependencies are not installed with the rest of the package.

    If you encountered this error using the python3 interpreter,
    run the following commands in your OS CLI:
        pip3 install dash
        pip3 install dash-cytoscape

    These modules may not be compatible with the pypy3 interpreter.

    If you encountered this error using pypy3, try using the python3
    interpreter instead.

    These requirements are also specified in requirements_visualization.txt
    in the github repo.
```
This is superficial if you are not using the WeatherMap class.  If you do wish to use the new class, please explicitly install
the `dash` and `dash-cytoscape` packages.

This all has to do with my CI/CD environment not accepting the install of the `dash` and `dash-cytoscape` packages.

At this time I am attempting to get my CI/CD environment to accept the install of the `dash` and `dash-cytoscape` packages.  

