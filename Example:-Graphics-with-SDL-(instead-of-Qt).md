Goal: Develop an application to display the change detections stored in an Event Stream file.

Duration: 15 minutes.

Prerequisites:

Having completed Create an event stream counter
Steps

To-do list

Install SDL 2

Create a Non-Qt Application

The event handlers cascade

Display the events

To-do list

To install SDL2 on Linux:

1) Go to the website www.libsdl.org/download-2.0.php

2) Download your preferred archive file (in our case SDL2-2.0.5.tar.gz)

3) Unpack the archive in your preferred directory

4) In that directory execute: 
      ./configure
      make
      make install

The application must perform the following tasks:

Read the events form a file (handled by the Sepia library)
Turn the produced events into displayable content (handled by the Sepia and Tarsier libraries). This requires the following steps:
Split the incoming events into change detections and threshold crossings.
Send the change detection events to the displays.
Display the events (handled by the SDL routines)

Create a Qt Quick Application

Let's start by creating a new project. The application has graphical components but they are realized with SDL (Simple Directmedia Library) instead of QT, so the project must be a non-Qt Console Application. Choose Application > Non-Qt Application from the New Project menu.

Among the generated files, we won't need the deployment.pri file. Remove the line include(deployment.pri) from the .pro file. Add c++11 to CONFIG, pthread and SDL2 to the linked libraries and /usr/local/include to INCLUDEPATH.

The .pro file now contains:

TEMPLATE = app
QT += qml quick
CONFIG += c++11

SOURCES += main.cpp
INCLUDEPATH += /usr/local/include
LIBS += -L/usr/local/lib -lpthread -lSDL2

RESOURCES += qml.qrc


Turn the main.cpp file into:

... TBC
