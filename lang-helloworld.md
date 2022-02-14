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
        // paste in reams of code here to implement the entire Module interface
        // ...

        // and here's the four lines of code for doing "Hello World!"
        @Inject Console console;
        void run()
            {
            console.println("Hello World!");
            }
        }

But instead of writing all of that (including the who-knows-how-many lines of code implied by the "..."), we just use the keyword `module`, and let the compiler _verify_ all of the rules around what a `module` can and cannot do. Then the linker or the runtime automatically provides an implementation of the [Module](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/reflect/Module.x) interface for us. In other words, just by using the `module` keyword, we get an entire `Module` implementation, but it's not somehow "generated" at compile-time. This is a fairly typical approach in Ecstasy: You shouldn't have to hard-code and/or cut & paste stuff, and the compiler shouldn't be doing that stuff for you, either. So if you compile a module and look inside its structure, it won't have any of the code for implementing the [Module](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/reflect/Module.x) interface in there. There are lots of reasons why -- from security, to versioning, to evolution of the language and runtime -- but regardless, this is the approach that we chose for the language.   

The `void run()` looks like a function definition in C, but it is actually a _method_ on the `HelloWorld` class. (We'll explain methods and functions in an upcoming chapter.) By convention, this particular method signature is the default _entry point_ on a module when the module is executed from the command line.

The "`@Inject Console console`" declares a property on the module. The property's name is `console`, its type is [Console](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/io/Console.x), and it is annotated such that its value is injected by its parent ("host") container. In other words, the [@Inject](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/annotations/InjectedRef.x) annotation indicates: "This property will magically have a value at runtime".

Support for injection is a fundamental component of the Ecstasy container model. From the original set of axioms, recall that "No native code can exist inside of an Ecstasy container." If it were not possible to _inject_ a console into a container, then it would be impossible to print "Hello World" (or anything else) to the screen. Furthermore, it would not be possible to create a socket, read or write a file, access a database, and anything else that would require talking to the operating system or to a native library or application. All access to storage, the network, and literally **any** OS or hardware capability must be injected, because otherwise that functionality cannot be present within a container.

Finally, we get to that one remaining line of code in the module that calls `console.println`, which is fairly self-explanatory: It prints out the String "Hello World!", using the `Console` capability that was injected into the `console` property.
                                                                                                                                  
Assuming that this module is stored in a file `HelloWorld.x`, and that you are in a terminal/shell/command window with the current directory already configured to the location of `HelloWorld.x`, then compile the module using the following command:

    xtc HelloWorld.x

The `xtc` command will compile the `HelloWorld.x` source file to the `HelloWorld.xtc` compiled module file. To run the resulting `HelloWorld.xtc` file:

    xec HelloWorld.xtc
                           
Which should print out:

    Hello World!

Note: If you do not have the handy `xtc` and `xec` commands already configured, then the equivalent command lines would be as follows, assuming that your current directory (`pwd`) is the `./xdk/examples` directory:

    java -Xms256m -Xmx1024m -ea -jar ../javatools/javatools.jar xtc -L ../lib -L ../javatools/javatools_bridge.xtc HelloWorld.x

    java -Xms256m -Xmx1024m -ea -jar ../javatools/javatools.jar xec -L ../lib -L ../javatools/javatools_bridge.xtc HelloWorld.xtc

When we run the `HelloWorld` module from the command line, as shown above, the following things happen:
      
* The Ecstasy runtime is started, and it creates its root container using a type system that includes the `ecstasy.xtclang.org` module. 
* The Ecstasy runtime then creates the host container, which will run the host module (which is [host.x](https://github.com/xtclang/xvm/blob/master/lib_host/src/main/x/host.x) in the prototype). The root container _shares_ the `ecstasy.xtclang.org` module into the host container.
* The host module then loads the `HelloWorld` module, and constructs a new type system that includes the `HelloWorld` module; to form the new type system, the host also _shares_ the `ecstasy.xtclang.org` module that the root container shared with it.
* The host constructs a new container using that newly constructed type system.
* The runtime automatically instantiates the singleton instance of the `HelloWorld` module in that type system.
* The host invokes the method named `run()` on that singleton instance.
* Your "hello world" code then runs inside that container.

Don't worry too much about the technical details in that list; the explanation is simplified as much as possible to help it make sense. The main point is the there is some Ecstasy code running in a container, and it will create a new container for your code and then call the `run()` method on your module, and that `run()` method executes inside that new container.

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