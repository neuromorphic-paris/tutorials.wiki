The boilerplate is a simple application meant as a starting point to quick start the development of your application. Download it by cloning the tutorials repository: `https://github.com/neuromorphic-paris/tutorials.git`. Copy the whole *boilerplate* directory to the location of your choice and rename it.

For the boilerplate to work, you need to install the Sepia, Tarsier and Chameleon libraries, as described in [[Create an event stream printer|1. Create an event stream printer]].

## Content

The provided application reads events from an Event Stream file and sends them to a cascade of event handlers. The last event handler calls the Chameleon library's [ChangeDetectionDisplay](https://github.com/neuromorphic-paris/chameleon/wiki/changeDetectionDisplay) to display the resulting events.

The first event handler is implemented in a separate file like a Tarsier handler (see *source/mySeriousEventHandler.hpp*). It is the recommended way to implement complex handlers meant to be used in several projects.

The second event handler is implemented in the main function as a lambda function (see *source/myProject.cpp*). Implementing event handlers as lambda functions is easier, but yields less re-usable code. As such, lambda functions should be used for application-specific tasks (such as calling a Chameleon display) or for fast prototyping.

[[Premake workflows]] describes workflows to build your application.
