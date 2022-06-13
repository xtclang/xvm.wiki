# Hello World

For some crazy reason, when you are learning a new language, the first program that you must write is called `HelloWorld`, and its sole purpose is to print the string "Hello World". We don't make up the rules, so let's do it!

We already showed the "Hello World" code in the introductory chapter of this guide, so let's show it again, and walk through what it does:

    module HelloWorld
        {
        @Inject Console console;

        void run()
            {
            console.println("Hello World!");
            }
        }

In the previous chapter, we introduced the `module` keyword; its syntax, particularly with the "curly braces" class body should be familiar to anyone who has used Java, C#, or C/C++. `HelloWorld` is a class, because modules are classes. Using the `module` keyword in Ecstasy is _conceptually_ similar to writing something like this:
               
    static class HelloWorld
            implements immutable Module
        {
        // every module contains the "ecstasy" package
        package ecstasy import ecstasy.xtclang.org;

        // paste in lots of code here that implement the Module interface
        // ...

        // and here's the four lines of code for doing "Hello World!"
        @Inject Console console;
        void run()
            {
            console.println("Hello World!");
            }
        }

But instead of writing all of that (including the who-knows-how-many lines of code implied by the "..."), we just use the keyword `module`, and let the compiler _verify_ all of the rules around what a `module` can and cannot do. Then the _linker_ automatically provides an implementation of the [Module](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/reflect/Module.x) interface for us. In other words, just by using the `module` keyword, we get an entire `Module` implementation, but it's not somehow "generated" at compile-time. This is a fairly typical approach in Ecstasy: You shouldn't have to hard-code and/or cut & paste stuff, and the compiler shouldn't be doing that stuff for you, either. So if you compile a module and look inside its structure, it won't have any of the code for implementing the [Module](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/reflect/Module.x) interface in there. There are lots of reasons why -- from security, to versioning, to evolution of the language and runtime -- but regardless, this is the approach that we chose for the language.   

The `void run()` looks like a function definition in C, but it is actually a _method_ on the `HelloWorld` class. (We'll explain methods and functions in an upcoming chapter.) By convention, this particular method signature is the default _entry point_ on a module when the module is executed from the command line.

The "`@Inject Console console`" declares a property on the module. The property's name is `console`, its type is [Console](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/io/Console.x), and it is annotated such that its value is injected by its parent ("host") container. In other words, the [@Inject](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/annotations/InjectedRef.x) annotation indicates: "This property will magically have a value at runtime, and that value will be a `Console` object".

Support for injection is a fundamental component of the Ecstasy container model. From the original set of axioms, recall that "No native code can exist inside of an Ecstasy container." If it were not possible to _inject_ a console into a container, then it would be impossible to print "Hello World" (or anything else) to the screen. Furthermore, it would not be possible to create a socket, read or write a file, access a database, or anything else that would require talking to the operating system or other native code. All access to storage, the network, and literally **any** OS or hardware capability must be injected, because otherwise that functionality cannot be present within a container.

Finally, we get to that one remaining line of code in the module that calls `console.println`, which is fairly self-explanatory: It prints out the String "Hello World!", using the `Console` capability that was injected into the `console` property.
                                       
To compile and run this example, you will need the compile (`xtc`) and run (`xec`) commands that come with the Ecstasy Development Kit (XDK). If you haven't already installed the XDK, you can do so using a package manager:

* On macOS, the XDK is installed by [Homebrew](https://brew.sh/); if you don't already have Homebrew, we encourage you to install it, and then run the following command: `brew tap xtclang/xvm && brew install xdk-latest`

* On Linux, you can also use [Homebrew](https://brew.sh/) as described above for macOS. _Both `apt` and `sdk` support are coming soon. In the meantime, clone the [https://github.com/xtclang/xvm/] git repository and build the XDK using Gradle_.

* On Windows, _winget support is coming soon. In the meantime, clone the [https://github.com/xtclang/xvm/] git repository and build the XDK using Gradle_.

Assuming that this module is stored in a file `HelloWorld.x`, and that you are in a terminal/shell/command window with the current directory already configured to the location of `HelloWorld.x`, then compile the module using the following command:

    xtc HelloWorld.x

The `xtc` command will compile the `HelloWorld.x` source file to the `HelloWorld.xtc` compiled module file. To run the resulting `HelloWorld.xtc` file:

    xec HelloWorld.xtc
                           
Which should print out:

    Hello World!

When we run the `HelloWorld` module from the command line, as shown above, the following things happen:
      
* The Ecstasy runtime is started, and it creates its native container using a type system that includes the `ecstasy.xtclang.org` module.
* The Ecstasy runtime then creates the application container, loading the `HelloWorld` module, and sharing the `ecstasy.xtclang.org` module from the native container into the application container.
* The runtime instantiates the singleton instance of the `HelloWorld` module inside of the application container, and invokes the `run()` method on that singleton instance.
* Your "hello world" code runs inside that container.

Don't worry too much about the technical details in that list; the explanation is simplified as much as possible to help it make sense. The main points are that your Ecstasy code gets loaded inside of a secure software container, your module's `run()` method will be invoked, and your code is then executing inside of that new container.

When you stop and think about it, this really isn't too different from having the OS start a new process to run a C program, and the OS calls the `int main(int argc, char *argv[])` entry point function. The main difference is that the C program has access to:

* The C runtime library;
* Whatever other libraries the program is linked to;
* Whatever other libraries (`.so` or `.dll`) the program can load and link to dynamically;
* Everything on the hard drive and any other OS storage that isn't explicitly protected from the user who started the process;
* All of the local hardware that isn't explicitly protected from the user who started the process;
* Its own memory, including its own running code, which it may be able to alter on the fly unless specific protections are explicitly put in place to prevent that; and
* All of the computer's memory that isn't explicitly protected from the user who started the process.

While the Ecstasy HelloWorld.x module has access to:          

* A `Console`.

And that's it.

| Prev: [Creating your first module](./lang-module) 	| Next: [some awesome topic](./lang-???) 	 |
|--------------------	|------------------------------------------|