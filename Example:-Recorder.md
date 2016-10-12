The recorder example implements an ATIS file reader which saves screenshots of the screen as png images. The recorder also logs the black and white discards (used for tone-mapping) associated with each frame.

It focuses on the [Recorder](https://github.com/neuromorphic-paris/chameleon/wiki/recorder) from the Chameleon library.

This tutorial assumes that you recorded a scene as an Opal Kelly ATIS file. See the [Tarsier tutorial](https://github.com/neuromorphic-paris/sepia/wiki/Record-and-play-an-event-stream) on that topic for details.

Let's start from the ATIS viewer files. Add the file `/usr/local/include/chameleon/recorder.hpp` to the project's *.pro* file, which contains:

