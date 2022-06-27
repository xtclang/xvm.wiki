# Understanding Classes

We've already seen a few classes; for example, the `HelloWorld` module is a class. The first thing to understand about classes is this: **Classes exist to help organize things**, just like files and directories help to organize a hard drive. So, before we even attempt to define what a class is, it would be helpful to imagine classes in your mind in much the same way you imagine files and directories on your hard drive. Sometimes, the hard drive organization makes sense: Good file names, obvious file types, and easily examinable file contents. (Of course, for most people, there are big parts of the hard drive that look like a huge and unintelligible mess!)

Nonetheless, all of your information is stored in files, and those files are organized into directories -- _because that is how operating systems store things_. Similarly, in an class-based Object Oriented language like Ecstasy, everything is part of a class because _that is how a class-based Object Oriented language organizes things_. Classes are not mystical magical beings; they exist first and foremost as simple organizational tools.

Continuing the analogy, a `module` is like the root directory on a hard drive, and a `package` is like a sub-directory. Both modules and packages are classes, but they also provide the high-level organization that is conceptually similar to the directory structure on a hard drive. In addition to `module` and `package`, there are six other keywords that Ecstasy uses to define classes:

* `interface` - a form of an abstract class that describes an _application programming interface_ (API); as such, it is a reusable building block for other classes. The meaning of this keyword in Ecstasy is largely consistent with its meaning in Java and C#.
* `mixin` - a class that can be _mixed into_ another class; a class can _incorporate_ a mixin. A mixin is a re-usable building block that can be added to other classes -- even classes that weren't designed to have such functionality added to them.
* `const` - a specialized form of a class that is immutable by the time it completes construction.
* `enum` - a `const` class that defines a list of enumerated values. The meaning of this keyword in Ecstasy is largely consistent with its meaning in Java and C#.
* `service` - a class that defines a (i) new domain of mutability, which is (ii) asynchronous, (iii) concurrent, and (iv) has an explicitly manageable lifecycle. The closest analog for a service is a Web Worker in JavaScript, or a Process in Erlang.
* `class` - the catch-all used to define any class that isn't covered by the previous keywords. The meaning of this keyword in Ecstasy is largely consistent with its meaning in C++, Java, and C#.

# Objects versus Classes

Classes are the blueprints for objects.

If an object exists, it exists because there was a blueprint that was used to create it. As in Java and C#, if an object of some class `C` exists, then it probably exists because some code that contains the expression "`new C()`" was executed. There are other ways to create objects, but for now, let's keep it simple, and just pretend that they were all created using `new`.

So, a blueprint for an object is called the object's _class_. And `new`-ing an object is called _instantiation_, as in:

* "_... the object was instantiated from the class_"
* "_instantiating the object_ ..."
* "... _a new instance of the class_"
* "_creating an instance of the class_ ..."
* etc.

A _concrete class_ is a set of blueprints that is complete enough to be used to instantiate an object. An _abstract class_ is a set of blueprints that lacks sufficient information on its own to instantiate an object. But don't think of an abstract class as a failure, like not finishing your homework! Instead, think about an abstract class as a useful design that you can use as a piece of a more complete design; in other words, abstract classes are reusable building blocks.

There are a few different reasons why a class may be abstract:

* A class that is declared with the `interface` keyword is always abstract, as is the name of an enumeration such as `Boolean`.
* A mixin is also considered to be abstract, because it needs to be _mixed into_ another class in order to form an instantiable class.
* A class can be annotated with the `@Abstract` annotation in order to explicitly mark it as abstract.
* A class may simply be missing some necessary information, in which case the compiler may mark it as abstract instead of producing a compilation error.

Regardless, all objects come from concrete classes; if an object exists, it has a concrete class.

In Ecstasy, everything is an object. Even classes. But don't let this confuse you: In Ecstasy, anything that exists and you can do something with is an object. Since classes exist, and you can do something with them, they are objects.

| Prev: [Your first "Hello World!"](./lang-helloworld)	| Next: [Understanding types](./lang-types)	|
|-----------------------------------------------------	|----------------------------------------------	|