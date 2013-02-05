### Prerequisites

Follow the installation instructions for GRIP at https://github.com/golems/grip/wiki/Windows-Installation

### GRIP Samples Source

If you have a GIT client installed, clone the GRIP Samples repository from https://github.com/golems/grip-samples.git

Otherwise, you can download the sources as a zip file: https://github.com/golems/grip-samples/archive/master.zip

### Generate Project Files

Run CMake (cmake-gui). Select the directory where you downloaded the GRIP Samples. Name a directory where you want the Visual Studio project files to be placed. You should probably place it under the DART directory, e. g. "[GRIP Samples directory]\build"

Click "Configure" and choose your development environment (Visual Studio 10).

Click "Generate"

### Build and Run

The previous process should create Visual Studio project files. Open "[GRIP Samples directory]\build\grip-samples.sln". Choose the "Release" configuration. Right click on the sample project you want to run and choose "Set as StartUp Project". Press Ctrl + F5.