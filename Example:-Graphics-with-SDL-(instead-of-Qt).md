**Goal**: Develop an application that displays the luminosity change events stored in an Event Stream file.

**Description**: This application reads events form a file (handled by the Sepia library), and converts the incoming events into displayable content (handled by the Sepia, Tarsier and SDL libraries). 
Here we will use the SDL library instead of the default QT, because of it's simplicity and lightweight. SDL stands for Simple DirectMedia Layer and is a cross-platform development library designed to provide low level access to audio, keyboard, mouse, joystick, and graphics hardware seamlessly via OpenGL and Direct3D.

We need to do the following steps: 1) Split the incoming events into "change detections" and "threshold crossings". 2) Send the change detection events to the displays. 3) Display the events (handled by the SDL routines)


**Duration**: 15 minutes.

**Prerequisites**: Having completed Create an event stream counter


**Steps**:

1) Install SDL2 on Linux:

1.1) Go to the website www.libsdl.org/download-2.0.php

1.2) Download the latest archive file (in our case SDL2-2.0.5.tar.gz)

1.3) Unpack the archive in your preferred directory

1.4) In that directory execute: 
```sh
./configure
make
make install
```

2) Create a Non-Qt Project

Let's start by creating a new project. The application has graphical components but they are realized with SDL instead of QT, so the project must be Non-Qt. Choose Project -> Non-Qt Project -> Plain C++ Application. Then choose your preferred project name and location.

Among the generated files, we won't need the deployment.pri file. If present, remove the line include(deployment.pri) from the .pro file. Add c++11 to CONFIG, pthread and SDL2 to the linked libraries and /usr/local/include to INCLUDEPATH.

The new .pro file now will look like:
```pro
TEMPLATE = app
QT += qml quick
CONFIG += c++11
SOURCES += main.cpp

INCLUDEPATH += /usr/local/include
LIBS += -L/usr/local/lib -lpthread -lSDL2

RESOURCES += qml.qrc
```

Modify the main.cpp file in the following way:

```cpp

#include <sepia.hpp>  //  Include the thread handler library
#include "SDL2/SDL.h"  //  Include SDL library

SDL_Window      *window;  //  Declare SDL variables
SDL_Renderer    *renderer;
int     scale = 2;  //  Image scale
long    et_thr=0;  //  Time-to-display counter for displaying the canvas

void handleEvent(sepia::Event event)  // handleEvent is an event callback for an event stream observable.
{
    int     ex, ey;
    SDL_Rect    fillRect;

    if (event.isThresholdCrossing) return;  //  We only want luminosity change events

    ex = event.x;  //  Coordinates of the incoming event
    ey = event.y;

    fillRect.x = ex*scale;   fillRect.y = ey*scale;  //  The pixel is actually a small square
    fillRect.w = scale;   fillRect.h = scale;
    if (event.polarity==0) SDL_SetRenderDrawColor(renderer, 0,0,220, 255);  //  Set the color
    if (event.polarity==1) SDL_SetRenderDrawColor(renderer, 255,255,255, 255);
    SDL_RenderFillRect(renderer, &fillRect);  //  Draw the pixel on the canvas (not on the screen)

    if (event.timestamp>et_thr) {
        SDL_RenderPresent(renderer);  //  Draw the canvas on the screen
        et_thr += 5000;  //  Increase the time-to-display counter
    }
}


/// handleException does nothing.
void handleException(std::exception_ptr) {}

int main()
{
    int   x, y;
    int   result;
    int   WinSizeX = 800, WinSizeY = 600;  //  Set the window size

 ///////////////////////////////

    result = SDL_Init(SDL_INIT_VIDEO);   if (result<0) return(0);  //  Init SDL
    printf("SDL Init OK.\n");

    window = SDL_CreateWindow("SDL Event Handler",0,20, WinSizeX,WinSizeY, 0);  // Create an SDL window
    renderer = SDL_CreateRenderer(window, -1, 0);  //  Create ad SDL renderer/canvas
    SDL_SetRenderDrawColor(renderer, 212,208,200, 255);  //  Let's make a gray background
    SDL_RenderClear(renderer);  //  Draw the background

    auto eventStreamObservable = sepia::make_eventStreamObservable("../Data/sepiaTest.es", 
          handleEvent, handleException);  // Create and launch the data receiver and processor thread

    SDL_Delay(10000);  // Wait 10 seconds for the thread to finish
    SDL_Quit();  //  Close SDL
    return (0);
}
```


Set the correct path for the file "sepiaTest.es".

Compile and run the application.

Congratulations!
