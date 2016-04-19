To pass those tutorials you will have to download and install the following software packages:

   * [DisCODe framework](https://github.com/DisCODe/DisCODe)
   * [CvCoreTypes: DCL containing basic datatypes](https://github.com/DisCODe/CvCoreTypes)
   * [CvBasic: DCL containing lots of usefull components, mainly encapsulating OpenCV functions](https://github.com/DisCODe/DCL_CvBasic)
   * [CameraNUI: DCL containing components (drivers) for MS Kinects](https://github.com/DisCODe/DCL_CameraNUI)
   * [ECOVI: DCL containing tasks and datasets used across the tutorials](https://github.com/DisCODe/DCL_ecovi)

Major informations regarding installation of required libraries, using github, creation of a proper directories structure and compilation can be found in [here](http://robotyka.ia.pw.edu.pl/twiki/bin/view/Software/DisCODe/Installation).

Please follow the structure of directories - improper structure may result in problems with running of tasks.
Besides that, please notice that the names of directories should not contain the "DCL_" prefixes, that some of the repositories contain - you can fix this by simply renaming the directory after cloning given repository from github.

A handful shortcut:
   * Download DisCODe prepare cmake files
```
- In [home] folder:
cd ~/Desktop
mkdir discode_workspace
cd discode_workspace
mkdir DCL
git clone https://github.com/DisCODe/DisCODe.git <span>clone into current directory</span>
-Cloning into...
cd DisCODe
mkdir build<span>create directory for build</span>
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=`pwd`/inst <span>run CMake to generate makefiles</span>
```


   * Compile and install DisCODe
```
make <span>build DisCODe</span>
-[1%] Scanning... and some more output from compiler
make install<span>copy build binaries and other files to installation directory</span>
```

   * Adjust environment variables in .bashrc file

```
vim ~/.bashrc
- Adjust variables
export DISCODE_DCL_DIR=/home/<em>[user]</em>/Desktop/discode_workspace/DCL 
export PATH=$PATH:/home/<em>[user]</em>/Desktop/discode_workspace/DisCODe/build/inst/bin
- Restart console
```

   * Download and build CvCoreTypes

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/CvCoreTypes.git CvCoreTypes
dclmake CvCoreTypes
```

   * Download and build CvBasic

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/DCL_CvBasic.git CvBasic
dclmake CvBasic
cd CvBasic/build
make dataset
cd ../..
```

   * Download and build ecovi DCL

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/DCL_ecovi.git ecovi
```

   * Download and build CameraNUI

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/DCL_CameraNUI.git CameraNUI
- Generate makefile and set apriopriate cmake variables
cd CameraNUI
mkdir build
cd build
cmake .. -DLIBFREENECT_INCLUDE_DIR=/home/discode/libs/ubuntu-12.04/libfreenect/include -DLIBFREENECT_LIBRARY=/home/discode/libs/ubuntu-12.04/libfreenect/lib64/libfreenect.so -DLIBFREENECT_LIB_DIR=/home/discode/libs/ubuntu-12.04/libfreenect/lib64 -DLIBFREENECT_REG_INCLUDE_DIR=/home/discode/libs/ubuntu-12.04/libfreenect/include -DLIBFREENECT_SYNC_LIBRARY=/home/discode/libs/ubuntu-12.04/libfreenect/lib64/libfreenect_sync.so
- make and install
dclmake CameraNUI
cd ../..
```

   * Download and build Depth DCL

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone  https://github.com/DisCODe/Depth.git
dclmake Depth
```


   * Download and build PCLCoreTypes DCL

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/PCLCoreTypes.git
dclmake PCLCoreTypes
```

   * Download and build PCL DCL

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/PCL.git
cd PCL
mkdir build
cd build
cmake .. 
dclmake PCL
```

   * Download and build TexturedSolidGeneration DCL

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/TexturedSolidGeneration.git
dclmake TexturedSolidGeneration
```

   * Download and build SIFTObjectModel DCL

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/
git clone https://github.com/DisCODe/SIFTObjectModel.git
dclmake SIFTObjectModel
```





   * (Optional) Update the ecovi DCL

```
- Change to DCL folder:
cd ~/Desktop/discode_workspace/DCL/ecovi
git pull origin master
```

<script type="text/javascript">
$.each($('.terminal'), function() {
    var lines = $(this).html().split('\n');
    var i = 0;
    var output = "";
    $.each(lines, function(){
        line = String(this);
        if (line) {
            if (line.substring(0, 1) == '-') {
                output += "<span class=\"bash-output\">" + line.substring(1) + "</span>\n";
            } else {
                output += "<span class=\"codeline\">" + line + "</span>\n";
            }
        }
    });
    $(this).html(output);
});

</script>
