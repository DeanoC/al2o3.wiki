Welcome to the al2o3 wiki!

A distribution of curated libraries intended for game or real-time development on native platforms (C, C++ and rust)

There are may good libraries that can help make complex games on github and other places, however interoperability between them and your code can be complicated. Often they are styled in big monolithic engines where you have to "drink the cool aid" and use it only how the original authors intended. 

al2o3 is designed more like a linux distribution (something like debian or gentoo).

* It provides a simple process to include a library in you project with a fixed style and signatures to make them feel similar. 
* It will handle dependencies and build the library just focused on what you wanted without concern about who or what it needed to compile.
* It will fetch, configure and compile libraries automagically. Updating to latest version when you say and lockable to particular tags if you don't want latest version.
* When you need to use something directly without the cosy al2o3 filter it will get out the way and let you do it.
* It will try and provide options, often have multiple libaries doing similar things, letting you choose.
* Zero overhead, if you don't use a library it won't fetch it. Only downloads and uses the things you asked for (and there dependencies of course).
* Fast to compile, fetch and update. Libraries are only checked for updates and fetches when you say so, in between a static library and interfaces (e.g c/c++ headers) are the only cost. By design in general complex headers should be considered src and not publically exposes, the exception of course is if the library is meant to expose a complex header (for example if a library uses a complex header, it shouldn't inject it into your path and so the cost should only be when the library itself is compiled).


