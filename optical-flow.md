__example files:__ [examples/live_tweaking](../blob/master/examples/optical_flow)

You can either create a similar directory and install the Sepia, Tarsier and Chameleon dependencies as in the basics tutorials, or run:
```sh
git clone https://github.com/neuromorphic-paris/tutorials
cd tutorials/examples/optical_flow
git submodule update --init --recursive -- third_party/sepia
git submodule update --init --recursive -- third_party/tarsier
git submodule update --init --recursive -- third_party/chameleon
premake4 gmake
cd build
make && release/optical_flow
```


The Optical flow example implements an event flow computation and display.

It focuses on the following Tarsier handlers:
- [MaskIsolated](https://github.com/neuromorphic-paris/tarsier/wiki/MaskIsolated)
- [ComputeFlow](https://github.com/neuromorphic-paris/tarsier/wiki/ComputeFlow)

It also uses the [FlowDisplay](https://github.com/neuromorphic-paris/chameleon/wiki/flowDisplay) from the Chameleon library.

The `tarsier::ComputeFlow` handler compute the flow all the events it is given, regardless their `isIncrease` property. Since calculating the flow with both on and off events yields poor results, we add in this example a lambda function which filters on and off events, and instantiate two `tarsier::ComputeFlow` handlers.

The *premake4.lua* file must import the following Chameleon components:

```lua
local mocFiles = { -- must contain Chameleon components paths
    '/usr/local/include/chameleon/backgroundCleaner.hpp',
    '/usr/local/include/chameleon/changeDetectionDisplay.hpp',
    '/usr/local/include/chameleon/flowDisplay.hpp',
}
```

The *main.cpp* file contains:

```cpp
#include <sepia.hpp>
#include <tarsier/maskIsolated.hpp>
#include <tarsier/computeFlow.hpp>
#include <chameleon/backgroundCleaner.hpp>
#include <chameleon/changeDetectionDisplay.hpp>
#include <chameleon/flowDisplay.hpp>
#include <QtGui/QGuiApplication>
#include <QtQuick/QQuickView>
#include <QtCore/QFileInfo>

/// FlowEvent represents the parameters of an optical flow update.
struct FlowEvent {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
    double vx;
    double vy;
};

int main(int argc, char* argv[]) {
    QGuiApplication app(argc, argv);

    qmlRegisterType<chameleon::BackgroundCleaner>("BackgroundCleaner", 1, 0, "BackgroundCleaner");
    qmlRegisterType<chameleon::ChangeDetectionDisplay>("ChangeDetectionDisplay", 1, 0, "ChangeDetectionDisplay");
    qmlRegisterType<chameleon::FlowDisplay>("FlowDisplay", 1, 0, "FlowDisplay");

    QSurfaceFormat format;
    format.setDepthBufferSize(24);
    format.setStencilBufferSize(8);
    format.setVersion(3, 3);
    format.setProfile(QSurfaceFormat::CoreProfile);
    QQuickView view(QUrl::fromLocalFile(QFileInfo("../../source/main.qml").absoluteFilePath()));
    view.setFormat(format);
    view.setResizeMode(QQuickView::SizeRootObjectToView);
    view.show();

    auto changeDetectionDisplay = view.rootObject()->findChild<chameleon::ChangeDetectionDisplay*>("changeDetectionDisplay");
    auto flowDisplay = view.rootObject()->findChild<chameleon::FlowDisplay*>("flowDisplay");

    auto computeOnEventsFlow = tarsier::make_computeFlow<sepia::DvsEvent, FlowEvent, 304, 240, 2, 15, 1000000>(
        [](sepia::DvsEvent changeDetection, double vx, double vy) -> FlowEvent {
            return FlowEvent{changeDetection.x, changeDetection.y, changeDetection.timestamp, vx, vy};
        },
        [&](FlowEvent flowEvent) -> void {
            flowDisplay->push(flowEvent);
        }
    );
    auto computeOffEventsFlow = tarsier::make_computeFlow<sepia::DvsEvent, FlowEvent, 304, 240, 2, 15, 1000000>(
        [](sepia::DvsEvent changeDetection, double vx, double vy) -> FlowEvent {
            return FlowEvent{changeDetection.x, changeDetection.y, changeDetection.timestamp, vx, vy};
        },
        [&](FlowEvent flowEvent) -> void {
            flowDisplay->push(flowEvent);
        }
    );

    auto atisEventStreamObservable = sepia::make_atisEventStreamObservable(
        "/Users/Bob/Desktop/recording.es",
        sepia::make_split(
            tarsier::make_maskIsolated<sepia::DvsEvent, 304, 240, 1000>(
                [&](sepia::DvsEvent dvsEvent) -> void {
                    changeDetectionDisplay->push(dvsEvent);
                    if (dvsEvent.isIncrease) {
                        computeOnEventsFlow(dvsEvent);
                    } else {
                        computeOffEventsFlow(dvsEvent);
                    }
                }
            ),
            [](sepia::ThresholdCrossing) {}
        ),
        [](std::exception_ptr) {}
    );

    return app.exec();
}
```

The `chameleon::FlowDisplay` component is meant to be displayed on top of another display. Therefore, we link its size and position to the underlying `chameleon::ChangeDetectionDisplay` component.

The *main.qml* file contains:
```qml
import QtQuick 2.3
import QtQuick.Layouts 1.1
import BackgroundCleaner 1.0
import ChangeDetectionDisplay 1.0
import FlowDisplay 1.0

Item {
    id: item
    visible: true
    width: 304
    height: 240

    Timer {
        interval: 20
        running: true
        repeat: true
        onTriggered: {
            backgroundCleaner.triggerDraw();
            changeDetectionDisplay.triggerDraw();
            flowDisplay.triggerDraw();
        }
    }

    BackgroundCleaner {
        id: backgroundCleaner
        width: item.width
        height: item.height
        color: "#333333"
    }

    ChangeDetectionDisplay {
        objectName: "changeDetectionDisplay"
        id: changeDetectionDisplay
        width: item.width
        height: item.height
        canvasSize: "304x240"
        backgroundColor: "#333333"
    }

    FlowDisplay {
        objectName: "flowDisplay"
        id: flowDisplay
        x: changeDetectionDisplay.x
        y: changeDetectionDisplay.y
        width: changeDetectionDisplay.width
        height: changeDetectionDisplay.height
        canvasSize: "304x240"
    }
}
```