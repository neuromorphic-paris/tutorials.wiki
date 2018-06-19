**Goal:** Use events streamed from an ATIS as input

**Duration:** 15 minutes.

**Prerequisites:**
- An ATIS camera
- Having completed [[Create an event stream viewer|3. Create an event stream viewer]]

---

## Steps
1. Take [[Tutorial 3|3. Create an event stream viewer]] as a base
1. Update premake.lua file to include library
2. Update input handler to read from a camera rather than a file
3. Compile, connect camera & run

## Linking Opal Kelly's frontpanel library

Using this specific camera model needs linking to the closed source library. For this, edit the `premake4.lua` file:

```lua
...
-- Linux specific settings
configuration 'linux'
    buildoptions {'-std=c++11'}
    linkoptions {'-std=c++11'}
    includedirs {'/usr/local/include'}
    links {'pthread', 'opalkellyfrontpanel'}
...
```
## Use make_camera handler

First of all import the necessary header in addition to the previous ones:
```cpp
#include <opalKellyAtisSepia.hpp>
...
```

Instead of reading from a file using `make_atisEventStreamObservable`, we now want to read from an ATIS camera. Change

```cpp
...
auto atisEventStreamObservable = sepia::make_atisEventStreamObservable(
    "/Users/Bob/Desktop/recording.es",
...
```

to

```cpp
...
auto camera = opalKellyAtisSepia::make_camera(
...
```    
and that's it!

## Final step

Rebuild the project, connect the camera and run the thing!
