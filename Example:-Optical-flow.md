The Optical flow example implements an event flow computation and display.

It focuses on the following Tarsier handlers:
- [MaskIsolated](https://github.com/neuromorphic-paris/tarsier/wiki/MaskIsolated)
- [ComputeFlow](https://github.com/neuromorphic-paris/tarsier/wiki/ComputeFlow)

It also uses the [FlowDisplay](https://github.com/neuromorphic-paris/chameleon/wiki/flowDisplay) from the Chameleon library.

The `tarsier::ComputeFlow` handler compute the flow all the events it is given, regardless their `isIncrease` property. Since calculating the flow with both on and off events yields poor results, we add in this example a lambda function which filters on and off events, and instantiate two `tarsier::ComputeFlow` handlers.

The *.pro* file contains:

```qmake
TEMPLATE = app

QT += qml quick
CONFIG += c++11

HEADERS += /usr/local/include/chameleon/backgroundCleaner.hpp \
           /usr/local/include/chameleon/changeDetectionDisplay.hpp \
           /usr/local/include/chameleon/flowDisplay.hpp
SOURCES += main.cpp
INCLUDEPATH += /usr/local/include
LIBS += -L/usr/local/lib -lpthread
RESOURCES += qml.qrc
```

The `main.cpp` file contains:
