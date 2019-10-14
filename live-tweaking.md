__example files:__ [examples/live_tweaking](../blob/master/examples/live_tweaking)

<img src="https://github.com/neuromorphic-paris/tutorials/raw/master/figures/live_tweaking.png" height="350">

You can either create a similar directory and install the Sepia, Tarsier and Chameleon dependencies as in the basics tutorials, or run:

```sh
git clone https://github.com/neuromorphic-paris/tutorials
cd tutorials/examples/live_tweaking
git submodule update --init --recursive -- third_party/sepia
git submodule update --init --recursive -- third_party/tarsier
git submodule update --init --recursive -- third_party/chameleon
premake4 gmake
cd build
make && release/live_tweaking
```

While developing an algorithm, it can be useful to manually tweak its parameters in real-time. This behavior can be implemented using:
- a Qt Quick Control 2 element, such as a [Slider](https://doc.qt.io/qt-5/qml-qtquick-controls2-slider.html), a [Dial](https://doc.qt.io/qt-5/qml-qtquick-controls2-dial.html), a [CheckBox](https://doc.qt.io/qt-5/qml-qtquick-controls2-checkbox.html)...
- a `QQmlPropertyMap` to create a bridge between QML and C++
- an event-handler using parameters with the `std::atomic&` type
- a lambda function to update the atomic parameters when the `QQmlPropertyMap` changes

This example uses these components to implement a tweakable denoiser. It makes use of a [mask_isolated](../blob/master/examples/live_tweaking/source/mask_isolated.hpp) event handler with a `std::atomic<uint64_t>&` time window, unlike the original [mask_isolated](https://github.com/neuromorphic-paris/tarsier/wiki/mask_isolated) provided by the Tarsier library.

Note that some Qt Quick Control 1 elements are not compatible with the OpenGL version used by the Chameleon displays. Qt Quick Control 2 element should be preferred.