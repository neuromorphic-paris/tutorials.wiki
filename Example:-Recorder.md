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

This header must be included in the *main.cpp* file. As other Chameleon components, it must be registered to qml. Since we want to read events from a file instead of a camera, replace `opalKellyAtisSepia::make_camera` with `opalKellyAtisSepia::make_logObservable`.

The `main.cpp` file now contains:

```cpp
#include <opalKellyAtisSepia.hpp>
#include <tarsier/stitch.hpp>
#include <chameleon/backgroundCleaner.hpp>
#include <chameleon/changeDetectionDisplay.hpp>
#include <chameleon/logarithmicDisplay.hpp>
#include <chameleon/recorder.hpp>
#include <QGuiApplication>
#include <QtQuick/QQuickView>

/// ExposureMeasurement holds the parameters of an exposure measurement.
struct ExposureMeasurement {
    size_t x;
    size_t y;
    uint64_t timeDelta;
};

int main(int argc, char *argv[]) {
    QGuiApplication app(argc, argv);

    qmlRegisterType<chameleon::BackgroundCleaner>("BackgroundCleaner", 1, 0, "BackgroundCleaner");
    qmlRegisterType<chameleon::ChangeDetectionDisplay>("ChangeDetectionDisplay", 1, 0, "ChangeDetectionDisplay");
    qmlRegisterType<chameleon::LogarithmicDisplay>("LogarithmicDisplay", 1, 0, "LogarithmicDisplay");

    QQuickView view;
    view.setResizeMode(QQuickView::SizeRootObjectToView);
    view.setSource(QUrl("qrc:/main.qml"));
    view.show();

    auto changeDetectionDisplay = view.rootObject()->findChild<chameleon::ChangeDetectionDisplay*>("changeDetectionDisplay");
    auto logarithmicDisplay = view.rootObject()->findChild<chameleon::LogarithmicDisplay*>("logarithmicDisplay");
    auto recorder = view.rootObject()->findChild<chameleon::Recorder*>("recorder");

    auto camera = opalKellyAtisSepia::make_logObservable(
        sepia::make_split(
            [changeDetectionDisplay](sepia::ChangeDetection changeDetection) -> void {
                changeDetectionDisplay->push(changeDetection);
            },
            tarsier::make_stitch<sepia::ThresholdCrossing, ExposureMeasurement>(
                opalKellyAtisSepia::Camera::width(),
                opalKellyAtisSepia::Camera::height(),
                [](sepia::ThresholdCrossing secondThresholdCrossing, uint64_t timeDelta) -> ExposureMeasurement {
                    return ExposureMeasurement{secondThresholdCrossing.x, secondThresholdCrossing.y, timeDelta};
                },
                [logarithmicDisplay](ExposureMeasurement exposureMeasurement) -> void {
                    logarithmicDisplay->push(exposureMeasurement);
                }
            )
        ),
        [](std::exception_ptr) {},
        "/path/to/input.oka"
    );

    return app.exec();
}
```

Do not forget to change `"/path/to/input.oka"` to the actual path of the file you want to convert to frames.

The recorder component is configured from the *main.qml*. It has the following special properties (in addition to regular Qt objects' properties):

```qml

    Recorder {
        interval: 40000 // interval defines the elapsed time between two frames in microseconds
        initialTimestamp: 0 // initial timestamp used as time reference for timestamps
        directory: "/path/to/the/recorded/frames/directory" // directory points to the directory where frames will be saved
        onRendered: {} // onRendered is called just before a frame is generated
                       // It exposes the parameters shotIndex and timestamp
                       // The event handling thread will be blocked until acknowledgeRender() is called on Recorder.
    }
```

`onRendered` gives you the opportunity to log data related to other display components whenever a frame is generated. The function is mandatory and must call `acknowledgeRender()` even if you do not want to do anything but generating frames. Unlike Chameleon displays, which properties must be set only once, `interval`, `initialTimestamp` and `directory` can be changed whenever you want. Setting `directory` to an empty string disabled rendering.

Here, we want to log the discards used by the logarithmic display. The *main.qml* file now contains:

```qml
import QtQuick 2.3
import QtQuick.Layouts 1.1
import BackgroundCleaner 1.0
import ChangeDetectionDisplay 1.0
import LogarithmicDisplay 1.0
import Recorder 1.0

Item {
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
            recorder.triggerDraw();
        }
    }

    Recorder {
        objectName: "recorder"
        id: recorder
        interval: 40000
        initialTimestamp: 0
        anchors.fill: parent
        directory: '/path/to/the/recorded/frames/directory'
        onRendered: {
            var discards = logarithmicDisplay.discards;
            console.log('Shot index:', shotIndex, ', timestamp:', timestamp, ', black discard:', discards.x, ', white discard:', discards.y);
            recorder.acknowledgeRender();
        }
    }

    BackgroundCleaner {
        id: backgroundCleaner
        anchors.fill: parent
        color: "#000000"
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
            decay: 5e5
            initialTimestamp: 0
        }

        LogarithmicDisplay {
            objectName: "logarithmicDisplay"
            id: logarithmicDisplay
            Layout.fillWidth: true
            Layout.fillHeight: true
            Layout.alignment: Qt.AlignHCenter | Qt.AlignVCenter
            canvasSize: "304x240"
            discardRatio: 0.01
            colormap: LogarithmicDisplay.Heat
        }
    }
}
```

Do not forget to change `'/path/to/the/recorded/frames/directory'` to the actual path of the directory where you want to store the png images.

The recorder component is triggered by timestamps, so that the output frame do not depend on the execution speed. Therefore, we need to retrieve the recorder component in the *main.cpp* file, and use its `push` method to send it timestamps.

The `main.cpp` file now contains:

```cpp
#include <opalKellyAtisSepia.hpp>
#include <tarsier/stitch.hpp>
#include <chameleon/backgroundCleaner.hpp>
#include <chameleon/changeDetectionDisplay.hpp>
#include <chameleon/logarithmicDisplay.hpp>
#include <chameleon/recorder.hpp>
#include <QGuiApplication>
#include <QtQuick/QQuickView>

/// ExposureMeasurement holds the parameters of an exposure measurement.
struct ExposureMeasurement {
    size_t x;
    size_t y;
    uint64_t timeDelta;
};

int main(int argc, char *argv[]) {
    QGuiApplication app(argc, argv);

    qmlRegisterType<chameleon::BackgroundCleaner>("BackgroundCleaner", 1, 0, "BackgroundCleaner");
    qmlRegisterType<chameleon::ChangeDetectionDisplay>("ChangeDetectionDisplay", 1, 0, "ChangeDetectionDisplay");
    qmlRegisterType<chameleon::LogarithmicDisplay>("LogarithmicDisplay", 1, 0, "LogarithmicDisplay");
    qmlRegisterType<chameleon::Recorder>("Recorder", 1, 0, "Recorder");

    QQuickView view;
    view.setResizeMode(QQuickView::SizeRootObjectToView);
    view.setSource(QUrl("qrc:/main.qml"));
    view.show();

    auto changeDetectionDisplay = view.rootObject()->findChild<chameleon::ChangeDetectionDisplay*>("changeDetectionDisplay");
    auto logarithmicDisplay = view.rootObject()->findChild<chameleon::LogarithmicDisplay*>("logarithmicDisplay");
    auto recorder = view.rootObject()->findChild<chameleon::Recorder*>("recorder");

    auto camera = opalKellyAtisSepia::make_logObservable(
        sepia::make_split(
            [changeDetectionDisplay, recorder](sepia::ChangeDetection changeDetection) -> void {
                recorder->push(changeDetection.timestamp);
                changeDetectionDisplay->push(changeDetection);
            },
            tarsier::make_stitch<sepia::ThresholdCrossing, ExposureMeasurement>(
                opalKellyAtisSepia::Camera::width(),
                opalKellyAtisSepia::Camera::height(),
                [](sepia::ThresholdCrossing secondThresholdCrossing, uint64_t timeDelta) -> ExposureMeasurement {
                    return ExposureMeasurement{secondThresholdCrossing.x, secondThresholdCrossing.y, timeDelta};
                },
                [logarithmicDisplay](ExposureMeasurement exposureMeasurement) -> void {
                    logarithmicDisplay->push(exposureMeasurement);
                }
            )
        ),
        [](std::exception_ptr) {},
        "/path/to/input.oka"
    );

    return app.exec();
}
```

The recorder is actually triggered by the first event which must not be on the current frame. Therefore, the recorder must be the first Chameleon component to which an event is pushed. The recorder's `push` function blocks the event handling thread until the rendering thread (which communicates with the GPU) saves a new frame. The event handling is then resumed.
