Goal: Develop an application to display the change detections stored in an Event Stream file.

Description: The application should read the events form a file (handled by the Sepia library). Turn the produced events into displayable content (handled by the Sepia and Tarsier libraries). This requires the following steps: 1) Split the incoming events into change detections and threshold crossings. 2) Send the change detection events to the displays. 3) Display the events (handled by the SDL routines)

Duration: 15 minutes.

Prerequisites: Having completed Create an event stream counter


Steps:


The event handlers cascade

Display the events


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

Let's start by creating a new project. The application has graphical components but they are realized with SDL (Simple Directmedia Library) instead of QT, so the project must be Non-Qt. Choose Project -> Non-Qt Project -> Plain C++ Application. Then choose your preferred project name and location.

Among the generated files, we won't need the deployment.pri file. If present, remove the line include(deployment.pri) from the .pro file. Add c++11 to CONFIG, pthread and SDL2 to the linked libraries and /usr/local/include to INCLUDEPATH.

The .pro file now contains:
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



`#include <sepia.hpp>`

`#include "SDL2/SDL.h"`

`SDL_Renderer    *renderer;`

`SDL_Window      *window;`

`int     ImageSizeX = 640, ImageSizeY = 480;`

`int     scale = 2;`

`long    et_thr=0;`

void handleEvent(sepia::Event event)  // handleEvent is an event callback for an event stream observable.
{
    int     ex, ey;
    SDL_Rect    fillRect;

    if (event.isThresholdCrossing) return;

    ex = event.x;
    ey = event.y;

    fillRect.x = ex*scale;   fillRect.y = ey*scale;   fillRect.w = scale;   fillRect.h = scale;
    if (event.polarity==0) SDL_SetRenderDrawColor(renderer, 0,0,220, 255);
    if (event.polarity==1) SDL_SetRenderDrawColor(renderer, 255,255,255, 255);
    SDL_RenderFillRect(renderer, &fillRect);

    if (event.timestamp>et_thr) {
        SDL_RenderPresent(renderer);
        fillRect.x = 0;   fillRect.y = 0;   fillRect.w = ImageSizeX*scale;   fillRect.h = ImageSizeY*scale;
        et_thr += 5000;
    }
}


/// handleException does nothing.
void handleException(std::exception_ptr) {}

int main()
{
    int   x, y;
    int   result;
    int   WinSizeX = 800, WinSizeY = 600;

 ///////////////////////////////

    result = SDL_Init(SDL_INIT_VIDEO);   if (result<0) return(0);
    printf("SDL Init OK.\n");

    window = SDL_CreateWindow("SDL Event Handler",0,20, WinSizeX,WinSizeY, 0);
    renderer = SDL_CreateRenderer(window, -1, 0);
    SDL_SetRenderDrawColor(renderer, 212,208,200, 255);
    SDL_RenderClear(renderer);


    auto eventStreamObservable = sepia::make_eventStreamObservable("../Data/sepiaTest.es", handleEvent, handleException);


    SDL_Delay(10000);
    SDL_Quit();
    return (0);
}


Set the correct path for the file "sepiaTest.es".

Compile and run the application.

Congratulations!

