A few notes on setting rcontroll development environment on Windows after Audrey Bourgois and Théo Boiteux experiences.

This is a draft with a test made on Théo Boiteux's work computer with Windows 11 pro the 9th of February 2026.

Steps:

1. Install VSC last version (https://code.visualstudio.com/)
1. Install WSL with Ubuntu (`wsl.exe --install ubuntu`, https://learn.microsoft.com/fr-fr/windows/wsl/install)
1. Update WSL (`sudo apt-get update`)
1. Install the following packages in WSL (`sudo apt-get install libudunits2-dev libcurl4-openssl-dev libssl-dev libgdal-dev libgsl-dev libnode-dev libsodium-dev xorg libx11-dev libglu1-mesa-dev libfreetype6-dev libfontconfig1-dev libharfbuzz-dev libfribidi-dev libabsl-dev cmake gdb`)
1. Install R in WSL (`sudo apt-get install r-base`)
1. Open R in WSL (`R`) and install rcontroll (`install.pacakges("rcontroll")`) 
1. Install devtools (`install.pacakges("devtools")`) 
1. If dependencies are lacking, please fix (**to be tested**)
1. Open VSC on the Window side and activate the remote toward WSL, which will install necessary dependency on WSL (https://learn.microsoft.com/fr-fr/windows/wsl/tutorials/wsl-vscode)
1. On VSC in remote with WSL install the following dependencies (`C/C++, C/C++ Compile Run, C/C++ Extension Pack, Cmake Tools, C/C++ Themes`)
1. On GitHub make a fork of `sylvainschmitt/rcontroll`
1. Clone your fork locally in a WSL or VSC terminal (`git clone https://github.com/{user}/rcontroll.git`)
1. Open the clone in VSC
1. Update `.vscode/c_cpp_properties.json` line 7 with your R version (**to be improved**)
1. Test your debugger configuration with the "(gdb)  Launch" configuration
1. Congrats (sorry that was a lot)


