The recorder example implements an ATIS file reader which saves screenshots of the screen as png images. The recorder also logs the black and white discards (used for tone-mapping) associated with each frame.

It focuses on the [Recorder](https://github.com/neuromorphic-paris/chameleon/wiki/recorder) from the Chameleon library, and uses the [Opal Kelly ATIS log obseravble](https://github.com/neuromorphic-paris/sepia/wiki/opalKellyAtisSepia::SpecialisedLogObservable) from the Sepia library.

This tutorial assumes that you recorded a scene as an Opal Kelly ATIS file. See the [Tarsier tutorial](https://github.com/neuromorphic-paris/sepia/wiki/Record-and-play-an-event-stream) on that topic for details.

Let's start from the ATIS viewer files. Add the file `/usr/local/include/chameleon/recorder.hpp` to the project's *.pro* file, which contains:

```qmake
TEMPLATE = app

QT += qml quick
CONFIG += c++11

HEADERS += /usr/local/include/chameleon/backgroundCleaner.hpp \
           /usr/local/include/chameleon/changeDetectionDisplay.hpp \
           /usr/local/include/chameleon/logarithmicDisplay.hpp \
           /usr/local/include/chameleon/recorder.hpp
SOURCES += main.cpp
INCLUDEPATH += /usr/local/include
LIBS += -L/usr/local/lib -lopalkellyfrontpanel
RESOURCES += qml.qrc
```

This header must be included in the *main.cpp* file. As other Chameleon components, it must be registered to qml. Since we want to read events from a file instead of a camera,