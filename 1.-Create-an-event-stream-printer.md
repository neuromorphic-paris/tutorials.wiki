**Goal:** Setup a development environment and develop a simple application to print the contents of an Event Stream file.

**Duration:** 30 minutes.

**Prerequisites:**
  - Basic notions in bash
  - Basic notions in c++

---

## Steps

1. [Install the libraries](#install-the-libraries)
2. [You do not choose the events. The events choose you](#you-do-not-choose-the-events-the-events-choose-you)
3. [Hello, events!](#hello-events)

## Install the libraries

The development environment presented on these tutorials relies on three libraries:
- [Sepia](https://github.com/neuromorphic-paris/sepia) is used to read and write Event Stream files.
- [Tarsier](https://github.com/neuromorphic-paris/tarsier) provides algorithms to manipulate the events.
- [Chameleon](https://github.com/neuromorphic-paris/chameleon) helps create efficient displays.

The ongoing tutorial will only use Sepia. However, it is recommended to install all the libraries, which are required for the next tutorials.

First, install [Premake 4.x](https://github.com/premake/premake-4.x) (x ≥ 3), which is a utility to ease the install process. Follow these steps:
  - __Debian / Ubuntu__: Open a terminal and execute the command `sudo apt-get install premake4`.
  - __Fedora__: Open a terminal and execute the command `sudo dnf install premake`. Then, run <br />
  `echo '/usr/local/lib' | sudo tee /etc/ld.so.conf.d/neuromorphic-paris.conf > /dev/null`.
  - __OS X__: Open a terminal and execute the command `brew install premake`. If the command is not found, you need to install Homebrew first with the command `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`.

Then, install [Qt 5.x](http://www.qt.io) (x ≥ 3), which is a framework to create user interfaces. Only the Chameleon library depends on it. Follow these steps:
  - __Debian / Ubuntu__: Open a terminal and execute the command `sudo apt-get install qtbase5-dev qtdeclarative5-dev`.
  - __Fedora__: Open a terminal and execute the command `sudo dnf install qt5-qtbase-devel qt5-qtdeclarative-devel`.
  - __OS X__: Open a terminal and execute the command `brew install qt5`.

For __Linux__ users, you need to correct the `/usr/local` folder's default permissions by running: 
```sh
sudo chown -R `whoami` /usr/local
```

For __Debian__ users, the default installation does not include git nor a c++ compiler, which can be installed with the command `sudo apt-get install git build-essential`.

Finally, install the libraries. First, create a directory to hold the libraries' source code. If you only intent to use these libraries, you may delete this folder once the installation is finished. Go to the directory you created and run from a terminal: 

```sh
git clone https://github.com/neuromorphic-paris/sepia.git
cd sepia && premake4 install && cd ..
git clone https://github.com/neuromorphic-paris/tarsier.git
cd tarsier && premake4 install && cd ..
git clone https://github.com/neuromorphic-paris/chameleon.git
cd chameleon && premake4 install && cd ..
```

The library files are installed in */usr/local/include*. No compilation is required so far, as the libraries are header-only. 

To uninstall a library, run `premake4 uninstall` from its directory.

## You do not choose the events. The events choose you

The Sepia, Tarsier and Chameleon libraries are built around the idea that events are best represented as function calls. The developer only needs to write a function that describes what should be done when something happens - when an event is produced. This mechanism is known as [callback](https://en.wikipedia.org/wiki/Callback_(computer_programming)). One could write a function such as:

```cpp
void f(/*the event parameters*/) {
   // do something really cool with the event parameters
}
```

The library will take this function as parameter and call it whenever an event happens. This approach conveys the idea that event-based algorithm are passive, and event-triggered.

The event parameters could be given as distinct function parameters, such as `f(x, y, timestamp)`. However, adding an event parameter would then imply modifying every function, which is painful. Therefore, Sepia packs the event parameters in a single structure called `sepia::AtisEvent` (which is probably a bad name, as it represents the event parameters, the event being the function call). A function passed to Sepia must have the structure:

```cpp
void f(sepia::AtisEvent atisEvent) {
   // do something really cool with event
}
```

The `sepia::AtisEvent` structure has the following fields:

```cpp
    /// AtisEvent represents the parameters of a change detection or an exposure measurement.
    struct AtisEvent {

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases from bottom to top.
        uint16_t y;

        /// timestamp represents the event's timestamp.
        int64_t timestamp;

        /// isThresholdCrossing is false if the event is a change detection, and true if it is a threshold crossing
        bool isThresholdCrossing;

        /// change detection: polarity is false if the light is decreasing.
        /// exposure measurement: polarity is false for a first threshold crossing.
        bool polarity;
    };
```

Sepia provides tools to read and write events to files using the [Event Stream](https://github.com/neuromorphic-paris/eventStream) convention.

## Hello, events!

At last, let us develop a first application. Create a new folder *eventStreamPrinter* to hold your project, with the following structure:

```
eventStreamPrinter
├── premake4.lua
└── source
    └── main.cpp
```

*premake4.lua* describes the project's build process. See [[Premake workflows]] for details on this file's role. For now, write the following content to the *premake4.lua* file:

```lua
solution 'eventStreamPrinter'
    configurations {'Release', 'Debug'}
    location 'build'

    project 'eventStreamPrinter'

        -- General settings
        kind 'ConsoleApp'
        language 'C++'
        location 'build'
        files {'source/**.hpp', 'source/**.cpp'}

        -- Declare the configurations
        configuration 'Release'
            targetdir 'build/Release'
            defines {'NDEBUG'}
            flags {'OptimizeSpeed'}
        configuration 'Debug'
            targetdir 'build/Debug'
            defines {'DEBUG'}
            flags {'Symbols'}

        -- Linux specific settings
        configuration 'linux'
            buildoptions {'-std=c++11'}
            linkoptions {'-std=c++11'}
            includedirs {'/usr/local/include'}
            links {'pthread'}

        -- Mac OS X specific settings
        configuration 'macosx'
            buildoptions {'-std=c++11', '-stdlib=libc++'}
            linkoptions {'-std=c++11', '-stdlib=libc++'}
            includedirs {'/usr/local/include'}
```

We are now going to write the function that will be called when an event is generated. First, add `#include <sepia.hpp>` at the beginning of the *main.cpp* file. Then, before the main function, add a function called `handleEvent` that will print a dash if the event is a change detection, and a vertical pipe if it is an exposure measurement. 

We also need a callback function for exceptions. Exceptions are generated by the library when the event stream is interrupted: end of file reached if the events' source is a file, camera disconnected if it is a camera... They can be used to display a nice message to the user. For this tutorial, we will just ignore the exception. Therefore, create a function called `handleException` that does nothing. It takes a `std::exception_ptr` object as parameter.

The *main.cpp* file now contains:

```cpp
#include <sepia.hpp>

#include <iostream>

/// handleEvent is an event callback for an event stream observable.
void handleEvent(sepia::Event event) {
    if (event.isThresholdCrossing) {
        std::cout << "|";
    } else {
        std::cout << "-";
    }
    std::cout.flush();
}

/// handleException does nothing.
void handleException(std::exception_ptr) {}

int main() {
    return 0;
}
```

`std::cout` is an improved version of `printf`. Details on why it is better are given [here](https://isocpp.org/wiki/faq/input-output#iostream-vs-stdio). The print mechanism is buffered to improve performance, but the display can be forced with `std::cout.flush` (without it, the characters would be printed as bursts of hundreds of elements).

In order to compile the application, go to the *eventStreamPrinter* directory and run `premake gmake`. This command generates a *build* directory and [GNU Make](https://www.gnu.org/software/make/) compatible makefile. If you'd rather use an IDE, run `premake4 codeblocks` or `premake4 xcode3` to generate an IDE project file instead. Compiling with `make` or your IDE generates the executable file *build/Debug/eventStreamPrinter* or *build/Release/eventStreamPrinter* relatively to the *eventStreamPrinter* folder. Note that our application does nothing so far.

The Sepia library contains a function called `make_eventStreamObservable`, which expects three parameters : the filename of an Event Stream file and two functions (`handleEvent` and `handleException`). This function will initialize an Event Stream file reader, and will start calling your callbacks with respect to the events contained in the file. It returns a `sepia::EventStreamObservable` object that will close the Event Stream file as soon as it goes out of scope. Therefore, you need to store the resulting object in a variable, even if you do not intend to explicitly use it again. Moreover, you need to prevent the main program from exiting. To do so, we will end it with an infinite loop (this is dirty and resource consuming, but actually very important for graphical applications, which are described in the next tutorials). The name *observable* comes from the [observer pattern](https://en.wikipedia.org/wiki/Observer_pattern).

The *main.cpp* file now contains:

```cpp
#include <sepia.hpp>

#include <iostream>

/// handleEvent is an event callback for an event stream observable.
void handleEvent(sepia::AtisEvent atisEvent) {
    if (atisEvent.isThresholdCrossing) {
        std::cout << "|";
    } else {
        std::cout << "-";
    }
    std::cout.flush();
}

/// handleException does nothing.
void handleException(std::exception_ptr) {}

int main() {
    auto atisEventStreamObservable = sepia::make_atisEventStreamObservable(
        "/Users/Bob/Desktop/recording.es", 
        handleEvent, 
        handleException
    );

    for (;;) {}   

    return 0;
}
```
 
`for (;;)` is equivalent to `while(true)`. `"/Users/Bob/Desktop/recording.es"` must be replaced with the path to an Event Stream file on your computer. There is an example Event Stream file provided with the sepia library, with the path `test/sepiaAtisTest.es` relatively to the `sepia` folder.

A variable declaration in c++ requires a type. If the type can easily be deduced from the right-hand part of the `=` sign, it is possible to use the keyword `auto` instead of having to manually specify the type. This is shorter, easier to read, and exactly equivalent in terms of performance, as the type is evaluated during compilation. The type returned by `sepia::make_atisEventStreamObservable` is `std::unique_ptr<sepia::EventStreamObservable>`.

Compile this new version with the `make` command or your IDE. You do not need to run the `premake4` command again since no new file was added to the project.

Congratulations! You are done with the most tiresome part of the tutorials, and ready for [[Create an event stream counter|2. Create an event stream counter]].