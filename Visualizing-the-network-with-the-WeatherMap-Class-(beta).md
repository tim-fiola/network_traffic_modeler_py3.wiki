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
from pyNTM import WeatherMap

model = FlexModel.load_model_file('model_test_topology_multidigraph.csv')

vis = WeatherMap(model)

vis.create_weathermap()
```


## Known Issues With WeatherMap
* The `create_weathermap()` call must be used within a script.  If called at the live python3 CLI, the user will most likely receive the error message below:
```
/Users/timothyfiola/Documents/python_crap/test_3.0/venv/bin/python3: can't find '__main__' module in '/Users/tfi/Documents/python_stuff/test_3.0'
```
* Calling `create_weathermap()` may prompt the model object to converge again (akin to running update_simulation() on the Model object)


I am investigating the root causes of the the items above

