__example files:__ [examples/optical_flow](../blob/master/examples/optical_flow)

<img src="https://github.com/neuromorphic-paris/tutorials/raw/master/figures/optical_flow.png" height="300">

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

This example illustrates the joint use of the `tarsier::compute_flow` (documented [here](https://github.com/neuromorphic-paris/tarsier/wiki/compute_flow)) event handler and the `chameleon::flow_display` component (documented [here](https://github.com/neuromorphic-paris/chameleon/wiki/flow_display)) to compute the optical flow and represent it as a vector field.
