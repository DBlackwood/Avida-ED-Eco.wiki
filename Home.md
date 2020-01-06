Avda-ED is an EDucational version for Avida with a gui user interface to allow biology students to access a sub-set of Avida for learning about Evolution and the Nature of Science. 

The actual research version of Avida is at: https://github.com/devosoft/avida/

Avida-ED-flex is a web based user interface that runs Avida in a web-worker to allow biology students to have access to a subset of Avida. It was one of several trial versions created to develop and version of Avida-ED that allowed some simple ecology to allow students to look at interactions between ecology and evolution. 

# History 

Avida-ED 1 was released in 2007 June (Mac & PC)
 - - Mac: OS X v. 10.4 (Tiger)
 - - PC: Windows XP
 - There were several releases of Avida-ED 1 in for both Mac and PC
 - - Mac: Updated OS X version to work with 10.6 (Snow Leopard) and 10.7 (Lion).
 - - PC: Updated PC version to work with Windows 7.

Avida-ED 2 was released in 2013 Feb (Mac only) 
 - written objective C

Avida-ED 3 was released in 2016 as a web version to be multi-platform. 
 - Avida is in C++ 
 - - the development of Emscripten allowed the development of a web based version of Avida-ED
 - - - Emscripten: a cross compiler that converts C or C++ to javascript (aslo WebAssembly)
 - - - - https://github.com/emscripten-core/emscripten/
 - av_ui (Avida User Interface) requirements were to replicate the interface of Avida-ED 2.0.41 in a web page 
 - built using an initial html page created using Maqetta which is also dependent on Dojo. 
 - - runs Avida compiled in Emscripten as a web-worker. 

Avida-ED 4 is an EDucational interface for Avida that includes Ecology. 
 - Maqetta is no longer supported.
 - Avida-ED-flex was one experimentation on how to create a new html structure that was NOT dependent on Maqetta. 


