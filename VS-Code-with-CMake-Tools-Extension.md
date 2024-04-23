## VS Code with Make Tools Extension

It is possible to use the [CMake Tools extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) to configure and build OpenModelica with the push of a single button.

Depending on your OS there are some settings that need to be specified.

### Linux

You can configure and build with the default settings. All tools should be detected automatically.
To specify the build and install directory as well as some compiler settings use something like the following `./vscode/settings.json`:

```json
{
  "cmake.buildDirectory": "${workspaceFolder}/build_cmake",
  "cmake.installPrefix": "${workspaceFolder}/build_cmake/install_cmake",
  "cmake.generator": "Unix Makefiles",
  "cmake.configureArgs": [
    "-Wno-dev"
  ]
}
```

### Windows with OMDev

When using MSYS2 (e.g. from OMDev) with the `UCRT64` environment one needs to specify the `Make` program, `ar` and sometimes the Fortran compiler.
If CMake can't find some default libraries like LAPACK or BLAS try specifying `CMAKE_PREFIX_PATH`.

In addition some environment variables (`PATH`, `OMDEV`, `OMDEV_MSYS`, `MSYSTEM` and `MSYSTEM_PREFIX`) that are usually set in your `~/.bashrc` or set when starting the msys shell need to be defined as well.
If UCRT64 is used, make sure that there is no MINGW64 binaries in your PATH. Some tools (git, anaconda, perl, julia) might add them to your PATH.
To be extra sure specify the `PATH` to only include the MSYS2 tools, git for Windows and Java.

*.vscode/settings.json*
```json
{
  "git.ignoreLimitWarning": true,
  "cmake.cmakePath": "C:/OMDev/tools/msys/ucrt64/bin/cmake.exe",
  "cmake.configureSettings": {
    "CMAKE_AR": "C:/OMDev/tools/msys/ucrt64/bin/ar.exe",
    "CMAKE_MAKE_PROGRAM": "C:/OMDev/tools/msys/usr/bin/make.exe",
    "CMAKE_PREFIX_PATH": "C:/OMDev/tools/msys/ucrt64",
    "CMAKE_FORTRAN_COMPILER": "C:/OMDev/tools/msys/ucrt64/bin/gfortran.exe"
  },
  "cmake.environment": {
    "OMDEV": "C:\\OMDev",
    "MSYSTEM": "UCRT64",
    "OMDEV_MSYS": "C:\\OMDev\\tools\\msys",
    "MSYSTEM_PREFIX": "C:\\OMDev\\tools\\msys\\ucrt64",
    "PATH": "C:\\OMDev\\tools\\msys\\ucrt64\\bin;C:\\OMDev\\tools\\msys\\usr\\bin;C:\\Program Files\\Git\\bin;C:\\Program Files\\Java\\jdk-19\\bin"
  },
  "cmake.installPrefix": "${workspaceFolder}\\build_cmake\\install_cmake",
  "cmake.buildDirectory": "${workspaceFolder}\\build_cmake",
  "cmake.generator": "MSYS Makefiles",
  "cmake.configureArgs": ["-Wno-dev"],
  "cmake.additionalCompilerSearchDirs": [
    "C:\\OMDev\\tools\\msys\\ucrt64\\bin"
  ],
  "cmake.buildToolArgs": [
    "-Oline"
  ],
}
```

If the CMake extension doesn't find the kits from OMDev define them in the workspace:

*.vscode/cmake-kits.json*
```json
[
  {
    "name": "Clang 17.0.6 x86_64-w64-windows-gnu (ucrt64)",
    "compilers": {
      "C": "C:\\OMDev\\tools\\msys\\ucrt64\\bin\\clang.exe",
      "CXX": "C:\\OMDev\\tools\\msys\\ucrt64\\bin\\clang++.exe",
      "Fortran": "C:\\OMDev\\tools\\msys\\ucrt64\\bin\\gfortran.exe"
    },
    "isTrusted": true,
    "environmentVariables": {
      "CMT_MINGW_PATH": "C:\\OMDev\\tools\\msys\\ucrt64\\bin"
    },
    "preferredGenerator": {
      "name": "MinGW Makefiles"
    }
  },
  {
    "name": "GCC 13.2.0 x86_64-w64-mingw32 (ucrt64)",
    "compilers": {
      "C": "C:\\OMDev\\tools\\msys\\ucrt64\\bin\\gcc.exe",
      "CXX": "C:\\OMDev\\tools\\msys\\ucrt64\\bin\\g++.exe",
      "Fortran": "C:\\OMDev\\tools\\msys\\ucrt64\\bin\\gfortran.exe"
    },
    "isTrusted": true,
    "environmentVariables": {
      "CMT_MINGW_PATH": "C:\\OMDev\\tools\\msys\\ucrt64\\bin"
    },
    "preferredGenerator": {
      "name": "MinGW Makefiles"
    }
  }
]
```