__example files:__ [examples/live_tweaking](../blob/master/examples/live_tweaking)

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