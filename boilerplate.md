The boilerplate is a simple application meant as a starting point to quick start the development of your application. Download it by cloning the tutorials repository: `https://github.com/neuromorphic-paris/tutorials.git`. Copy the whole *boilerplate* directory to the location of your choice and rename it.

For the boilerplate to work, you need to install the Sepia, Tarsier and Chameleon libraries, as described in [[Create an event stream printer|1. Create an event stream printer]].

## Content

The provided application reads events from an Event Stream file and sends them to a cascade of event handlers. The last event handler calls the Chameleon library's [ChangeDetectionDisplay](https://github.com/neuromorphic-paris/chameleon/wiki/changeDetectionDisplay) to display the resulting events.

The first event handler is implemented in a separate file like a Tarsier handler (see *source/mySeriousEventHandler.hpp*). It is the recommended way to implement complex handlers meant to be used in several projects.

The second event handler is implemented in the main function as a lambda function (see *source/myProject.cpp*). Implementing event handlers as lambda functions is easier, but yields less re-usable code. As such, lambda functions should be used for application-specific tasks (such as calling a Chameleon display) or for fast prototyping.

The boilerplate includes code to call [moc](http://doc.qt.io/qt-5/moc.html), which is Qt's code generator. Since Qt's version varies over time and from an operating system to another, you need to manually edit three lines (18, 19 and 20) in the file *premake4.lua* to match your version. Examples for a few platforms are given below.

__Debian 8__

*premake4.lua*, lines 18, 19 and 20
```lua
local mocCommand = '/usr/lib/x86_64-linux-gnu/qt5/bin/moc' -- must point to the moc executable
local qtIncludeDirectory = '/usr/include/x86_64-linux-gnu/qt5' -- must point to the directory containing Qt's headers
local qtLibDirectory = '/usr/lib/x86_64-linux-gnu' -- must point to the directory containing Qt's dynamic libraries
```

__macOS Sierra with Homebrew's Qt__

*premake4.lua*, lines 18, 19 and 20
```lua
local mocCommand = '/usr/local/Cellar/qt5/5.8.0_1/bin/moc' -- must point to the moc executable
local qtIncludeDirectory = '/usr/local/Cellar/qt5/5.8.0_1/include' -- must point to the directory containing Qt's headers
local qtLibDirectory = '/usr/local/Cellar/qt5/5.8.0_1/lib' -- must point to the directory containing Qt's dynamic libraries
```

## Workflow

Thanks to Premake, the following workflows are compatible: two developers may work on the same project but use distinct code editors / IDEs.

### Code editor + make
1. Edit *premake.lua*'s variable `mocFiles` (line 14) to list the Chameleon displays you want to use.
2. Go to your application directory and run `premake4 gmake`. This will generate a build directory containing a [Makefile](https://en.wikipedia.org/wiki/Makefile) listing the application files, and take care of Qt's pre-compilation step.
3. Edit the source code. If you want to add source files to your code, create them in the directory *source* and go back to step 2. If you want to add or remove Chameleon displays, go back to step 1.
4. Go to the *build* directory and run `make`.
5. Go to the *release* directory and run `./myProject`.
6. Go back to step 3 if you are not happy with the result yet.

### IDE
1. Edit *premake.lua*'s variable `mocFiles` (line 14) to list the Chameleon displays you want to use.
2. Go to your application directory and run `premake4 [ide]`. `[ide]` can be `xcode3`, `codeblocks` or `codelite`. This will generate a build directory containing a project file for your IDE. This project file is linked to the files in the source directory: any changes applied from the IDE will modify the actual files.
3. Edit the source code. You can use your IDE to create new files as long as you save them in the *source* directory. If you want to add or remove Chameleon displays, go back to step 1.
4. Compile and run the code using the IDE's interface. 
5. Go back to step 3 if you are not happy with the result yet.

For macOS users: though the command's name is `xcode3`, the generated project is compatible with more recent versions of Xcode. However, the IDE will raise a warning (yellow sign in the top bar), which can be resolved by clicking on it.
