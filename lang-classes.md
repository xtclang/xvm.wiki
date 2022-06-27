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

A blueprint for an object is called the object's _class_. And `new`-ing an object is called _instantiation_, as in:

* "_... the object was instantiated from the class_"
* "_instantiating the object_ ..."
* "... _a new instance of the class_"
* "_creating an instance of the class_ ..."
* etc.

A _concrete class_ is a set of blueprints that is complete enough to be used to instantiate an object. An _abstract class_ is a set of blueprints that lacks sufficient information on its own to instantiate an object. But don't think of an abstract class as a failure, like not finishing your homework! Instead, think about an abstract class as some useful piece of design that you can use in a more complete design; in other words, abstract classes are reusable building blocks.

There are a few different reasons why a class may be abstract:

* A class that is declared with the `interface` keyword is always abstract.
* The class representing an entire enumeration, such as `Boolean`, is always abstract. (The enumeration values, like `True` and `False`, are singleton const concrete sub-classes of the enumeration.)
* A mixin is abstract, because it needs to be _mixed into_ another class in order to form an instantiable class.
* A class can be annotated with the `@Abstract` annotation in order to make it explicitly abstract.
* Instead of producing a compilation error, the compiler may mark a class as abstract if the class is missing some necessary design information, but no one is attempting to instantiate it.

There are two truisms related to objects and classes:

* All objects are instantiated from concrete classes; if an object exists, it is an instance of a concrete class.
* Everything is an object -- even classes! But don't let this confuse you: In Ecstasy, anything that exists and you can do something with is an object. Since classes exist, and you can do something with them, they are objects.

And finally, there are only a few ways that classes are used:

* Classes are used for organization. That means that the name of a class can be used to tell the compiler where to look for another name. For example, the compiler understands that `FPNumber.PI` refers to the named value `PI` that is defined within the class `FPNumber`.
* Classes are used to instantiate objects, such as in the code: `return new User(id);`.
* Classes are actual objects, such as the name `Boolean` in the code: `Class boolclass = Boolean;`.
* A class with a singleton value makes that value available via the name of the class. Two obvious examples that we have already discussed are a module class, `Module m = HelloWorld;`, and the values of an enumeration: `Boolean value = True;`.
* The name of a class can be used to indicate the corresponding _type_. In the example immediately above, `Boolean value = True;`, the class name `Boolean` is used to specify the _type_ of a variable. We'll cover the concept of types in the next chapter.

# Composing Classes: How to build a blueprint

TODO

| Prev: [Your first "Hello World!"](./lang-helloworld)	| Next: [Understanding types](./lang-types)	|
|-----------------------------------------------------	|----------------------------------------------	|