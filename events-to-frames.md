__example files:__ [examples/live_tweaking](../blob/master/examples/events_to_frames)

You can either create a similar directory and install the Sepia, Tarsier and Chameleon dependencies, or run:
```sh
git clone https://github.com/neuromorphic-paris/tutorials
cd tutorials/examples/events_to_frames
git submodule update --init --recursive -- third_party/sepia
git submodule update --init --recursive -- third_party/tarsier
git submodule update --init --recursive -- third_party/chameleon
```

The events-to-frames example implements an EventStream file reader which saves screenshots of the screen as png images. This app also logs the black and white discards (used for tone-mapping) associated with each frame.

It focuses on the [FrameGenerator](https://github.com/neuromorphic-paris/chameleon/wiki/FrameGenerator) from the Chameleon library, and uses the [Event Stream observable](https://github.com/neuromorphic-paris/sepia/wiki/sepia%3A%3AEventStreamObservable) from the Sepia library.

Let's start from the [[event stream viewer's files|3.-Create-an-event-stream-viewer]]. The *premake4.lua* file must import the following Chameleon components:

```lua
local mocFiles = { -- must contain Chameleon components paths
    '/usr/local/include/chameleon/backgroundCleaner.hpp',
    '/usr/local/include/chameleon/changeDetectionDisplay.hpp',
    '/usr/local/include/chameleon/logarithmicDisplay.hpp',
    '/usr/local/include/chameleon/frameGenerator.hpp',
}
```

The new header must be included in the *main.cpp* file. As other Chameleon components, it must be registered to qml.

The `main.cpp` file now contains:

```cpp
#include <sepia.hpp>
#include <tarsier/stitch.hpp>
#include <chameleon/backgroundCleaner.hpp>
#include <chameleon/changeDetectionDisplay.hpp>
#include <chameleon/logarithmicDisplay.hpp>
#include <chameleon/frameGenerator.hpp>
#include <QtGui/QGuiApplication>
#include <QtQuick/QQuickView>
#include <QtCore/QFileInfo>

/// ExposureMeasurement holds the parameters of an exposure measurement.
struct ExposureMeasurement {
    size_t x;
    size_t y;
    uint64_t timeDelta;
};

int main(int argc, char* argv[]) {
    QGuiApplication app(argc, argv);

    qmlRegisterType<chameleon::BackgroundCleaner>("BackgroundCleaner", 1, 0, "BackgroundCleaner");
    qmlRegisterType<chameleon::ChangeDetectionDisplay>("ChangeDetectionDisplay", 1, 0, "ChangeDetectionDisplay");
    qmlRegisterType<chameleon::LogarithmicDisplay>("LogarithmicDisplay", 1, 0, "LogarithmicDisplay");
    qmlRegisterType<chameleon::FrameGenerator>("FrameGenerator", 1, 0, "FrameGenerator");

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
    auto logarithmicDisplay = view.rootObject()->findChild<chameleon::LogarithmicDisplay*>("logarithmicDisplay");

    auto atisEventStreamObservable = sepia::make_atisEventStreamObservable(
        "/Users/Bob/Desktop/recording.es",
        sepia::make_split(
            [&](sepia::DvsEvent dvsEvent) -> void {
                changeDetectionDisplay->push(dvsEvent);
            },
            tarsier::make_stitch<sepia::ThresholdCrossing, ExposureMeasurement, 304, 240>(
                [](sepia::ThresholdCrossing secondThresholdCrossing, uint64_t timeDelta) -> ExposureMeasurement {
                    return ExposureMeasurement{secondThresholdCrossing.x, secondThresholdCrossing.y, timeDelta};
                },
                [&](ExposureMeasurement exposureMeasurement) -> void {
                    logarithmicDisplay->push(exposureMeasurement);
                }
            )
        ),
        [](std::exception_ptr) {}
    );

    return app.exec();
}
```

The `FrameGenerator` component is instantiated in the *main.qml* file. Its size and position define the window area that will be converted to frames. Here, we want to capture the whole window. The *main.qml* file now contains:

```qml
import QtQuick 2.3
import QtQuick.Layouts 1.1
import BackgroundCleaner 1.0
import ChangeDetectionDisplay 1.0
import LogarithmicDisplay 1.0
import FrameGenerator 1.0

Item {
    id: item
    visible: true
    width: 304 * 2 + 10 * 3
    height: 240 + 10 * 2

    Timer {
        interval: 20
        running: true
        repeat: true
        onTriggered: {
            backgroundCleaner.triggerDraw();
            changeDetectionDisplay.triggerDraw();
            logarithmicDisplay.triggerDraw();
            frameGenerator.triggerDraw();
        }
    }

    FrameGenerator {
        objectName: "frameGenerator"
        id: frameGenerator
        width: item.width
        height: item.height
    }

    BackgroundCleaner {
        id: backgroundCleaner
        width: item.width
        height: item.height
    }

    RowLayout {
        anchors.rightMargin: 10
        anchors.leftMargin: 10
        anchors.bottomMargin: 10
        anchors.topMargin: 10
        anchors.fill: parent
        spacing: 10

        ChangeDetectionDisplay {
            objectName: "changeDetectionDisplay"
            id: changeDetectionDisplay
            Layout.fillWidth: true
            Layout.fillHeight: true
            Layout.alignment: Qt.AlignHCenter | Qt.AlignVCenter
            canvasSize: "304x240"
        }

        LogarithmicDisplay {
            objectName: "logarithmicDisplay"
            id: logarithmicDisplay
            Layout.fillWidth: true
            Layout.fillHeight: true
            Layout.alignment: Qt.AlignHCenter | Qt.AlignVCenter
            canvasSize: "304x240"
        }
    }
}
```

The `FrameGenerator` component is triggered by its function `saveFrameTo`. Therefore, we need to retrieve it in the *main.cpp* file. When `saveFrameTo` is called, the frame generator makes sure that every event that happened before the call is actually displayed. Here, we want to save a frame every 20000 microseconds (50 fps).

The `main.cpp` file now contains:

```cpp
#include <sepia.hpp>
#include <tarsier/stitch.hpp>
#include <chameleon/backgroundCleaner.hpp>
#include <chameleon/changeDetectionDisplay.hpp>
#include <chameleon/logarithmicDisplay.hpp>
#include <chameleon/frameGenerator.hpp>
#include <QtGui/QGuiApplication>
#include <QtQuick/QQuickView>
#include <QtCore/QFileInfo>

#include <iostream>

/// ExposureMeasurement holds the parameters of an exposure measurement.
struct ExposureMeasurement {
    size_t x;
    size_t y;
    uint64_t timeDelta;
};

int main(int argc, char* argv[]) {
    QGuiApplication app(argc, argv);

    qmlRegisterType<chameleon::BackgroundCleaner>("BackgroundCleaner", 1, 0, "BackgroundCleaner");
    qmlRegisterType<chameleon::ChangeDetectionDisplay>("ChangeDetectionDisplay", 1, 0, "ChangeDetectionDisplay");
    qmlRegisterType<chameleon::LogarithmicDisplay>("LogarithmicDisplay", 1, 0, "LogarithmicDisplay");
    qmlRegisterType<chameleon::FrameGenerator>("FrameGenerator", 1, 0, "FrameGenerator");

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
    auto logarithmicDisplay = view.rootObject()->findChild<chameleon::LogarithmicDisplay*>("logarithmicDisplay");
    auto frameGenerator = view.rootObject()->findChild<chameleon::FrameGenerator*>("frameGenerator");

    uint64_t firstTimestamp = 0;
    auto firstTimestampSet = false;
    std::size_t frameIndex = 0;

    auto atisEventStreamObservable = sepia::make_atisEventStreamObservable(
        "/Users/Bob/Desktop/recording.es",
        sepia::make_split(
            [&](sepia::DvsEvent dvsEvent) -> void {
                if (!firstTimestampSet) {
                    firstTimestampSet = true;
                    firstTimestamp = changeDetection.timestamp;
                }
                if (dvsEvent.timestamp - firstTimestamp >= 20000 * frameIndex) {
                    frameGenerator->saveFrameTo(std::string("/Users/Bob/Desktop/frames/") + std::to_string(frameIndex) + ".png");
                    const auto discards = logarithmicDisplay->discards();
                    std::cout << "Frame " << frameIndex << ": black discard: " << discards.x() << ", " << "whiteDiscard: " << discards.y() << std::endl;
                    ++frameIndex;
                }
                changeDetectionDisplay->push(changeDetection);
            },
            tarsier::make_stitch<sepia::ThresholdCrossing, ExposureMeasurement, 304, 240>(
                [](sepia::ThresholdCrossing secondThresholdCrossing, uint64_t timeDelta) -> ExposureMeasurement {
                    return ExposureMeasurement{secondThresholdCrossing.x, secondThresholdCrossing.y, timeDelta};
                },
                [&](ExposureMeasurement exposureMeasurement) -> void {
                    logarithmicDisplay->push(exposureMeasurement);
                }
            )
        ),
        [](std::exception_ptr) {}
    );

    return app.exec();
}
```

`saveFrameTo` will freeze the display if the directory to which you want to save the frame does not exist.