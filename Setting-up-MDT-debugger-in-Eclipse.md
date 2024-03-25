## Setting up MDT debugger in Eclipse

### OpenModelica Setup
- clone Openmodelica from this git repository
- [build OpenModelica](https://github.com/OpenModelica/OpenModelica/blob/master/README.md#compilation)

### Eclipse Setup
- install Eclipse 
  - Ubuntu: https://wiki.ubuntuusers.de/Eclipse/
  - Windows: https://www.eclipse.org/downloads/packages/installer
- start Eclipse
- choose the workspace folder where your OpenModelica git repository is located (not the OpenModelica folder itself, but its parent folder!)
- close the welcome window

### MDT Setup
- in Eclipse main window: Click **Help->Install new Software**
- in new window: deselect the **Group items by Category** checkbox if selected
- Click **Add** and put Name: **MDT** and Location: **http://www.ida.liu.se/labs/pelab/modelica/OpenModelica/MDT** and confirm by clicking **Add**.
- Select Checkbox for **Modelica Development Tooling** and click **Next** twice
- read and accept the terms of license agreements and press **Finish**
- Click **Select All** and proceed with **Trust Selected** (maybe repeat)
- Restart Eclipse to apply changes

### Project Setup
- in Eclipse main window: In the **Package Explorer** click on **Create a Project**
  - if the Package Explorer is not visible go to **Window->Show View->Other...** and select **Package Explorer** in the hierarchy
- in new window: select **Modelica->Modelica Project** and proceed with **Next**
- name the Project exactly as your OpenModelica git repository folder name (default: **OpenModelica**) and click **Finish**

### Create Debug Configurations
- create a **test.mos** file with a test model which can be executed with omc
- click on the down arrow right of the green bug symbol labeled **Debug** (mouseover)
- click **Debug Configurations** in the drop down menu
- in new window: double click on **Modelica Development Tooling (MDT) GDB**
- name your configuration **Test Debug**
- next to **Program** click on **File System** and locate your built omc binary in your project (**[...]/OpenModelica/build/bin/omc**) (or you can also use the address of a symbolic link)
- next to **Work Directory** click on **File System** and locate the folder containing your **test.mos** file
- next to **GDB path** click on **File System** and locate your gdb executable (Ubuntu default: **/usr/bin/gdb**, Windows [OMDev](https://github.com/OpenModelica/OpenModelica/blob/master/OMCompiler/README-OMDev-MINGW.md#compiling-omc-using-omdev-package) default: **C:\OMDev\tools\msys\mingw64\bin\gdb.exe**)
- write in the Arguments Textbox: **test.mos -n=1**
- click **Debug**

Further instructions on how to use MDT are explained in:
- https://openmodelica.org/doc/OpenModelicaUsersGuide/latest/mdtdebugger.html#eclipse-based-debugger-algorithms

Installation instructions for older Eclipse versions: 
- https://openmodelica.org/doc/OpenModelicaUsersGuide/latest/mdt.html