__example files:__ [examples/live_tweaking](../blob/master/examples/live_tweaking)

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