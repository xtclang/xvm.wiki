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

| Prev: [Your first "Hello World!"](./lang-helloworld)	| Next: [Understanding types](./lang-types)	|
|-----------------------------------------------------	|----------------------------------------------	|