__Goal:__ Setup a development environment and develop a simple application to print the contents of an Event Stream file.

__Duration:__ 30 minutes.

__Prerequisites:__
  - Basic notions in bash
  - Basic notions in C++

---

## steps

1. [prerequisites](#prerequisites)
2. [philosophy](#philosophy)
3. [the code](#the-code)

## prerequisites

### Debian / Ubuntu

Open a terminal and run:
```sh
sudo apt install build-essential # C++ compiler
sudo apt install git # version management
sudo apt install premake4 # cross-platform build configuration
```

### macOS

Open a terminal and run:
```sh
brew install premake4 # cross-platform build configuration
```
If [Homebrew](https://brew.sh) is not installed yet, run first:
```sh
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Windows

TBA

## philosophy

The tutorials provided by this repository rely on three libraries:
- [Sepia](https://github.com/neuromorphic-paris/sepia) is used to read and write [Event Stream](https://github.com/neuromorphic-paris/event_stream) files.
- [Tarsier](https://github.com/neuromorphic-paris/tarsier) provides algorithms to manipulate the events.
- [Chameleon](https://github.com/neuromorphic-paris/chameleon) helps create efficient displays.

These libraries are header-only: their headers contain the entire source code, hence no linking to pre-compiled binaries is required. The steps presented in the tutorials result in local installations: each code project contains its own copy of the libraries. Hence, different code projects can easily use different libraries versions on the same machine. Moreover, a project can be shared with other machines simply by zipping and sending the directory.

The Sepia, Tarsier and Chameleon libraries start with the idea that events are best represented as function calls. Whenever something happens, aka an event, a user-provided function is called with the event's parameters. This mechanism is known as [callback](https://en.wikipedia.org/wiki/Callback_(computer_programming)). This approach conveys the idea that event-based algorithm are passive, and event-triggered.

## the code

First, we will create the directory structure for the code project. Create an empty directory wherever you want, called whatever you like. It will be referred to as *dvs_event_stream_printer* in this tutorial. Then, create empty files and directories to match the following tree: 
```
dvs_event_stream_printer
├── source
|   └── dvs_event_stream_printer.cpp
├── third_party
└── premake4.lua
```
*third_party* is a directory, whereas *dvs_event_stream_printer.cpp* and *premake4.lua* are files.

The first tutorial uses only the Sepia library. To install its latest version as a local dependency, open a terminal, go to the *dvs_event_stream_printer* directory and run:
```sh
git init
cd third_party
git submodule add https://github.com/neuromorphic-paris/sepia.git
git submodule update --init --recursive
```

Write the following content to the *dvs_event_stream_printer/premake4.lua*:
```lua
solution 'dvs_event_stream_printer'
    configurations {'release', 'debug'}
    location 'build'
    project 'dvs_event_stream_printer'
        kind 'ConsoleApp'
        language 'C++'
        location 'build'
        files {'source/*.cpp'}
        buildoptions {'-std=c++11'}
        linkoptions {'-std=c++11'}
        configuration 'release'
            targetdir 'build/release'
            defines {'NDEBUG'}
            flags {'OptimizeSpeed'}
        configuration 'debug'
            targetdir 'build/debug'
            defines {'DEBUG'}
            flags {'Symbols'}
        configuration 'linux'
            links {'pthread'}
```
You can find details on premake's role in [[premake workflows]].

The first tutorial's goal is to write an application which reads an Event Stream file, prints `+` for light increase (ON) events and `-` for light decrease (OFF) events. First, we will create the event handling function, which will be responsible for printing. Write the following content in *dvs_event_stream_printer/source/dvs_event_stream_printer.cpp*:
```cpp
#include "../third_party/sepia/source/sepia.hpp" // include the Sepia library
#include <iostream> // required to use std::cout for printing 

/// handle_event is an event callback for an Event Stream observable.
void handle_event(sepia::dvs_event dvs_event) {
    if (dvs_event.is_increase) {
        std::cout << "+";
    } else {
        std::cout << "-";
    }
    std::cout.flush();
}
```
`handle_event` takes a single parameter - a `sepia::dvs_event` object - and returns nothing. This is the signature expected by Sepia. `sepia::dvs_event` has the following definition:
```cpp
namespace sepia {
    struct dvs_event {
    
        /// t represents the event's timestamp.
        uint64_t t;

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases from bottom to top.
        uint16_t y;

        /// is_increase is false if the light is decreasing.
        bool is_increase;
    }
}
```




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