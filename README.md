# Vulkan Base

A bare-bones Vulkan project for Windows on Visual Studio Code, using GLFW and GLM.

## Requirements
- [Visual Studio 2022](https://aka.ms/vs/17/release/vs_community.exe) with "Desktop development with C++" (includes CMake)
- [LunarG Vulkan SDK](https://vulkan.lunarg.com/sdk/home)
- [Git](https://git-scm.com/downloads)
- Visual Studio Code with C/C++ and [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) extensions

## Build and run
1. Make sure you are connected to the internet.
2. Clone the repository using ``git clone https://github.com/DarrylBD99/VulkanStudio-Code.git``  
3. Open the folder in VS Code.
4. Press **Ctrl/CMD + Shift + P** to open VS Code commands
5. Search **CMake: Select a Kit** and select Visual Studio Community 2022 - amd64.
6. Press **F7** to build.
7. Press **F5** to run with the debugger.

GLFW and GLM are downloaded automatically on the first configure.
