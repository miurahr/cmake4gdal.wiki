cmake4gdal project is designed to place files in root directory of gdal project.

To use cmake4gdal, please git clone gdal project at first by `git clone https://github.com/osgeo/gdal`

Then checkout cmake4gdal project.

`$ cd gdal`

`$ git clone https://github.com/miurahr/cmake4gdal`

Then please run deploy script.

`$ python cmake4gdal/deploy.py`

The script make symbolic links to CMakeLists.txt build script in directories under project root.
