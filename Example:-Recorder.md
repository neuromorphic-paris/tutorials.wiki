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

This header must be included in the *main.cpp* file. As other Chameleon components, it must be registered to qml. Since we want to read events from a file instead of a camera, replace `make_camera` with `make_logObservable`.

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
        interval: 40000                                     // interval defines the elapsed time between two frames in microseconds
        initialTimestamp: 0                                 // initial timestamp used as time reference for timestamps
        directory: "/path/to/the/recorded/frames/directory" // directory points to the directory where frames will be saved
        onRendered:                                         // onRendered is called just before a frame is generated
                                                            // It exposes the parameters shotIndex and timestamp
                                                            // The event handling thread will be blocked until acknowledgeRender() is called on Recorder.
```


Often, you'll want to log data related to other display components whenever a frame is generated. Here, we want to log the discards used by the logarithmic display.  