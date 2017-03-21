The boilerplate is a simple application meant as a starting point to quick start the development of your application. 

It reads events from an Event Stream file and sends them to a cascade of event handlers. The last event handler call the Chameleon library's [ChangeDetectionDisplay](https://github.com/neuromorphic-paris/chameleon/wiki/changeDetectionDisplay) to display the resulting events.

The first event handler,`mySeriousEventHandler.hpp`, is implemented in a separate file.