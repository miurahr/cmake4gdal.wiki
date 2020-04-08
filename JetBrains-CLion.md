# What is JetBrains CLion

CLion (pronounced "sea lion") is a cross-platform C and C++ IDE for Linux, macOS, and Windows integrated with the CMake build system. (From wikipedia)

# How to open GDAL project with JetBrains CLion

## Before opening the project

Before launching and opening the project, you need to checkout gdal git repository and cmake4gdal repo.
Please see [How to deploy cmake scripts](How-to-deploy-cmake-scripts.md) for procedure.

## Open the gdal project

When launching CLion you will see a welcome dialog. please select "Open or import" menu, then select gdal project root directory.

[[images/CLion-welcome.png]]

You will see Clion IDE workspace. It is necessary to setup project initial configuration by selecting File-Settings-Build, Execution, Develoyment-CMake then set CMake options

Here is my configuration

`-C ../cmake4gdal/configurations/full_drivers.cmake -DCMAKE_UNITY_BUILD=ON -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_CXX_COMPILER=clang++-9 -DCMAKE_C_COMPILER=clang-9 -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache`

There is a recommended configuration is `-C ../cmake4gdal/configurations/full_drivers.cmake` which specify initial gdal configurations.


[[images/CLion-settings-build-cmake.png]]



