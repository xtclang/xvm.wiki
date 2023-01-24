# Defining "type system"

The Ecstasy type system, language, compiler, and core libraries are designed to work in harmony to securely and effectively deliver the capabilities described in this guide. The term "type system" is often simultaneously vague and overused, so this chapter is intended to bring the concepts down to earth, and to illustrate the purpose of the design, and the value that it delivers to the programmer.

First, in Ecstasy there is actually such a thing as a [TypeSystem](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/reflect/TypeSystem.x) class, so we're going to quickly stop using that word in the general programming language sense, other than to explain what it means in the generic sense: A language's _type system_ refers to the abstractions and their classifications that a language provides around the raw data that the language machinery manages on behalf of the programmer. In a good design, those abstractions and classifications are used to efficiently avoid or constrain undesirable behavior, and to simplify and streamline the actual desired behavior.

In other words: At some level that it's all ones and zeros, but a type system helps the developer pretend instead that it's actually [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x), [`Boolean`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/Boolean.x), [`String`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/text/String.x), [`Map`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/collections/Map.x), and `ShoppingCart` (etc.) objects, with lots of rules about what is legal or illegal to do with each of them.

So let's get the type system basics out of the way:

* The Ecstasy type system is _static_. That simply means that the compiler "statically" (i.e. at compile-time) enforces language type rules. Not all of the rules can be enforced at compile time, but as many as can be enforced at compile time, are enforced at compile time. Some rules that cannot be enforced at compile time are enforced at _load-and-link-time_ instead. And some rules are enforced at runtime, only because they cannot be enforced any earlier.
* The Ecstasy type system is _strong_. That simply means that Ecstasy doesn't allow running code to ever mistakenly use an object of one type in a place that requires a different type. For example, assigning an [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x) value to a [`String`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/text/String.x) variable will always fail, and that failure is prevented by the compiler as a compile-time error, or if that isn't possible then it is prevented by the linker as a link-time error, or if that isn't possible then it is detected at runtime -- and if it is detected at runtime, the illegal operation is prevented before it can do any harm to our precious ones and zeros!
* The Ecstasy type system carries complete runtime type information. At runtime, the class of every object is known, and the type of every reference is known. Detailed structural information about the class is also known, and is available via _reflection_. Furthermore, the compiler embeds specific compile-time type information that cannot otherwise be reconstructed at runtime; for example, when two objects are being compared for equality, the types that those references were "known to be of" by the compiler are included in the compiled form of the code, so that the runtime can make use of that information. Finally, type information is not erased, such as in the case of generic data types; this is referred to as a "reified type system", or as "reified types" -- which literally means "types made real".
* The Ecstasy type system is based on nominative types. This over-complicated term just means that types can be identified by their names, and their composition is formed by referring to other types by their names. For example, a class of one name may extend another class by specifying the other class' _name_. (An example from an earlier chapter is when the `Point3D` class extended the `Point` class.) To construct an instance of a type, the _name_ of class being instantiated must be specified, such as `new Point(0,0)`. And so on.
* The Ecstasy type system also supports "duck typing", but only for interfaces. This hilarious term is a play on the saying: _"If it looks like a duck, swims like a duck, and quacks like a duck, then it probably is a duck."_ What this means is that if a class provides all of the members of an interface, then the class automatically implements that interface, even if the class does not specify that interface by name in its `implements` list. This exception to the nominative typing rule is permitted because the class "looks like" that interface and "swims like" that interface and "quacks like" that interface. Duck typing is useful for representing functionality from an existing class as an interface -- especially when you aren't able to change the class to add an explicit `implements` clause. It turns out that this is quite common in the real world, such as when that class is in a module that is already deployed to production, or when that class is in someone else's module and you want to or need to work with that module -- but you're not able to change _their_ class in _their_ module.
* Other than the explicit duck typing support for interfaces, Ecstasy does not support _structural typing_. This just means that two classes are **not** considered to be of the same type just because they happen to have the same number of properties of the same types, for example.
* Ecstasy supports a _type algebra_ that includes parameterized types; union, intersection, and difference types; tuple types; explicitly immutable types; access-controlled types; and annotated types.
* In Ecstasy, "everything is an object", and therefore everything is of an object type. Every bit is an object, of the [`Bit`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Bit.x) class. Every integer is an object, of the appropriate [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x) class. And so on. There is no separate "primitive type system" that the language pre-defines and hard-codes, like in C++, Java, or C#. This Ecstasy type system design is called the _"turtles type system"_, because it's turtles the whole way down; it has no external references or dependencies on types outside of its own object type system. For example, an [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x) is built on an array of [`Bit`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Bit.x), which in turn is built on an [`IntLiteral`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/IntLiteral.x), which in turn is built on a [`String`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/text/String.x), which in turn is built on an array of [`Char`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/text/Char.x), which in turn is built on a [`UInt32`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/UInt32.x) code point, which in turn is built on an array of [`Bit`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Bit.x), and it just keeps going, recursively, forever.
* Ecstasy separates _types_ from _classes_. This is a simple concept in some ways, and a terrifyingly complex concept in other ways. So let's try to keep it simple: The _class_ of an object is what the object actually _is_. But in Ecstasy, an object can never be directly "touched" or "held" by the programmer; instead, **every interaction with an object is via a _reference_ to that object**. When we "assign an object to a variable", what we really mean is that we are storing a _reference-to-that-object_ in that variable. When we "set a property to a value", what we are actually doing is storing a _reference-to-the-value_ in that property (and by "value", we mean "some object"). When we "pass an object to a method", we are actually passing a _reference-to-the-object_ to the method. Even from within an object, the object's own interactions with itself are performed via its `this` _reference_; an object can't even touch itself! But in each case, it is the reference that _has a_ type; the type is part of the reference, while the class is part of the object. And since this is Ecstasy, everything is an object, _including every reference_.

# Defining a "type"

So now that we have defined what a type system is, or at least what it's supposed to do, we need to define what a type is. This is a bit harder than it sounds, so we're going to approach it from three different directions:

1. A type is about its _composition_. Ecstasy types are defined by how they are formed:

  * **Nominative**. If there is a class called [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x), then there is a type called [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x). This includes any `class`, `interface`, `mixin`, `const`, `enum`, `module`, `package`, `service`, or `typedef` name.
  * **This Type**. Within a class, when a method or property declaration refers to its own class name, the implied type is the "_auto-narrowing this type_", which is a special form of a nominative type. For example, the `toUnchecked()` method on [`Int64`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int64.x) returns an `@Unchecked Int64`, which means "this type, unchecked".
  * **Access**. With a nominative type, the default type view of the class is the _public interface_, but it is possible to specify any of four pre-defined types exposed by a class: `public`, `protected`, `private`, and `struct`. The first three of these are self-explanatory; the `struct` access refers to the structure type of the class, which provides the underlying passive field storage for each property of the class that may hold a value. For example, the type "`(private Person)`" refers to the "private view" of the `Person` class. 
  * **Immutable**. A type can be indicated to be explicitly immutable. For example, the type `Map<String, Int>` can refer to either a mutable or immutable [`Map`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/collections/Map.x), but the type `immutable Map<String, Int>` refers explicitly to the immutable form of the class.
  * **Annotated**. A type annotation in Ecstasy is when a mixin is used to add information to another type. For example, the [`Unchecked`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/annotations/UncheckedInt.x) mixin can be applied to an [`Int64`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int64.x) using an annotation: `@Unchecked Int64`.
  * **Parameterized**. A parameterized type is parameterized using other types. For example, the [`List`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/collections/List.x) interface is declared as parameterized by an `Element` type, so parameterizing the nominative [`List`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/collections/List.x) type with the nominative [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x) type results in the `List<Int>` parameterized type.
  * **Tuple**. A [`Tuple`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/collections/Tuple.x) is a specially parameterized type form, which supports zero or more fields, each of which is identified by a zero-based index and is defined with its own type. For example, a `Tuple<Int, String>` is a tuple with two fields (also called a _pair_), with field `[0]` being an [`Int`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int.x) and field `[1]` being a [`String`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/text/String.x).
  * **Union**. A _union type_ is used to refer to one of two different types, as in "type A _or_ type B". For example, [`String`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/text/String.x) is a `const` class, and [`Nullable`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy.x#L21) is an `enum` class. If a variable can hold either the `Null` value or a [`String`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/text/String.x), we say that the variable type is a union `Nullable|String`, pronounced as "nullable or string". Because that "`Nullable|`" prefix is so common, there exists a short-hand that means the same thing: `String?`.
  * **Intersection**. An _intersection type_ is used to refer to the combination of two different types, as in "type A _plus_ type B", or "both type A _and_ type B". As mentioned above, [`List`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/collections/List.x) is parameterized by `Element`. There is also an interface called [`Freezable`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/Freezable.x); an `Element` that is also known to be [`Freezable`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/Freezable.x) can be asserted to have the intersection type `Element+Freezable`; you can see this type at work in the [`ListFreezer`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/collections/ListFreezer.x) implementation.
  * **Difference**. A _difference type_ is used to refer to the absence of a type, as in "type A _minus_ type B", or "type A _and not_ type B". For example, the `toChecked()` method on [`Int64`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/numbers/Int64.x) returns the `(Int64 - Unchecked)` type, which means "this type, and not `Unchecked`".

2. A type is about its _capabilities_. Ecstasy types are defined by what they can do:

  * A type contains _type members_. To simplify slightly, the members are the properties and the methods of the type.
  * If the type of a reference has a readable property (the property, exposed as a [`Ref`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/reflect/Ref.x)), then anyone with that reference can use it to read the value of that property on the object.
  * If the type of a reference has a writable property (the property, exposed as a [`Var`](https://github.com/xtclang/xvm/blob/master/lib_ecstasy/src/main/x/ecstasy/reflect/Var.x)), then anyone with that reference can use it to read and write the value of that property on the object.
  * If the type of a reference has a method, then anyone with that reference can use it to invoke that method on the object.
  * In each of these cases, it doesn't matter if the members are `public`, `protected`, or `private`; these keywords are used for organization, and not for security. The actual type of the reference is what determines what is allowed to be done using the reference.

3. A type is about _constraints_ and _guarantees_. Here are the most common examples:

  * If a property or a variable has a certain type, then only references of that type can be stored in that property or variable, and it is guaranteed that any reference obtained from the property or variable will be of that type.
  * If a method or function declares a parameter of a certain type, then only arguments of that type can be passed, and from the method or functions point of view, it is guaranteed that the arguments will be of the defined types.
  * If a method or function declares a return value of a certain type, then only values of that type can be returned by the code in the method or function, and from the caller's point of view, it is guaranteed that any returned values will be of the defined type.
  * If a class defines a type parameter with a type constraint, then the class can only be parameterized by types that match that type constraint. For example, in the definition `class NumList<Element extends Number> extends List<Element>`, it is guaranteed that the type `Element` _is a_ `Type<Number>`, which is an excellent segue to the next topic ...

# Defining _"is a"_ and _"assignable to"_

We've already explained that assigning a `Null` value to a non-`Nullable` type is not legal:

    String s = Null;     // error: String required; Nullable found

It's also obvious that you can't do things like this:

    Int n = "Hello!";    // error: Int required; String found
    if (n) {...}         // error: Boolean required; Int found

Yet some similar code would be legal:

    // even though the variable is not declared explicitly as being Nullable,
    // it is declared as being an Object, and the Null value is an Object
    // (because "everything is an Object")
    Object o = Null;

    // similarly, since Nullable is an enum containing the single value Null,
    // the Null value is an Enum value
    Enum e = Null;

    // the String class doesn't now anything about this interface,
    // but the String class does have a "size" property of type Int
    interface HasASizeProperty { @RO Int size; }
    HasASizeProperty example = "Quack!";

There are two fundamental relationships that define which of the above are legal vs illegal, and why:

* The _is-a_ relationship defines a relationship between two types, such that if type `B` _is-a_ type `A`, then an reference of type `B` can be used anywhere that a reference to type `A` is required. The cliché example of an _is-a_ relationship in a an object-oriented language is when type `B` is a sub-class of type `A`, but that is just one of many examples of an _is-a_ relationship in Ecstasy.
* The _assignable-to_ relationship defines a relationship between two types, such that for type `B` to be _assignable-to_ type `A`, that either (1) type `B` _is-a_ type `A`, or (2) type `B` has an `@Auto` conversion method that returns a type that _is-a_ type `A`. Just like there are no "primitive" hard-wired types in the language, there are also no compiler "hard wired" conversions; the only way that an object can be converted to a different type is for the class of that object to define a method that performs the conversion.

With that information, let's review the above examples to understand why each was either legal or illegal:

* The assignment `String s = Null` is illegal, because `Null` is not a `String`, and `Null` has no `@Auto` conversion method to `String`.
* The assignment `Int n = "Hello!"` is illegal, because `String` is not an `Int`, and `String` has no `@Auto` conversion method to `Int`.
* The statement `if (n) {...}` is illegal, because `Int` is not a `Boolean`, and `Int` has no `@Auto` conversion method to `Boolean`.
* The assignment `Object o = Null` is legal, because `Null` _is-a_ `Object`.
* The assignment `Enum e = Null` is legal, because `Null` _is-a_ `Enum`.
* The assignment `HasASizeProperty example = "Hello!"` is legal, because the `String` type _is-a_ `HasASizeProperty` (by duck typing).

| :warning: WARNING          |
|:---------------------------|
| Technically advanced topic |

The full definition of the _is-a_ relationship is technically complex, but we can cover 99% of its complexity in a small number of statements; for two types, `A` and `B`, type `B` _is-a_ type `A` if any of the following are true:

* `A` and `B` are the same exact type;
* `A` and `B` are both class types, and `B` is a sub-class of `A`;
* `A` is an interface, and `B` implements or delegates an interface that _is-a_ `A`;
* `A` is an interface, and `B` _duck-types_ that interface;
* `A` is a mixin, and `B` is annotated by (or _incorporates_) that mixin;
* `B` is a mixin, and it mixes _into_ a type that _is-a_ `A`
* `A` is an union type of two types `A1` and `A2`, and `B` _is-a_ `A1` and/or `B` _is-a_ `A2`;
* `A` is an intersection type of two types `A1` and `A2`, and `B` _is-a_ `A1` **and** `B` _is-a_ `A2`;
* `A` is an explicitly `immutable A1`, and `B` _is-a_ `A1` **and** `B` is implicitly immutable (a `const`, `enum`, `package`, or `module`);
* `B` is an explicitly `immutable B1`, and `B1` _is-a_ `A`;
* `B` specifies a public/protected/private access such as `(protected B1)` and `A` does not specify an access, and `B1` _is-a_ `A`;
* Both `A` and `B` specify a public/protected/private access on `A1` and `B1` respectively, and the level of access specified for `B` is greater than or equal to the level of access specified for `A` **and** `B1` _is-a_ `A1`;
* `B` specifies a `struct` access and `A` does not specify an access, and the type `Struct` _is-a_ `A`;
* Both `A` and `B` specify a `struct` access on `A1` and `B1` respectively, and `B1` _is-a_ `A1`;
* `B` is a parameterized `B1` and `A` is not parameterized, and `B1` _is-a_ `A`;
* `B` is a parameterized `B1` and `A` is a parameterized `A1`, and `B1` _is-a_ `A1` **and** for each parameter `Pb` of `B`, either `A` has no corresponding parameter `Pa`, or `Pa` and `Pb` are the same exact type.

# Type Variance

With each of the above rules, it is possible to prove _absolutely_ that some type `B` _is-a_ type `A`. There are are also cases in which it is possible to _weakly_ prove that some type `B` _is-a_ type `A` at compile time; it is a _weak_ proof because it may actually be proven wrong at runtime. The technical reason why such a condition is permitted to exist is known as _type variance_; variance occurs when a type is permitted to vary, including (1) in a sub-class, (2) when an interface is implemented, (3) when a type is parameterized. Let's look at an example in which type variance is extremely safe:

    interface Lookup
        {
        Object find(String key);
        }

    class StringCache
            implements Lookup
        {
        @Override
        String find(String key) {...}
        }

The interface defined a `find()` method that returned _any_ `Object`, but the class (which implemented the interface) explicitly narrowed the return type to `String`. The simple rule involved here is that variance is generally considered to be safe when _narrowing_ a return type or _widening_ a parameter type; this seems to agree with Postel's law: "Be liberal in what you accept, and conservative in what you send." Another "law" states: "Contra-variant parameters; covariant returns", which means: When narrowing a type, such as by extending a class or implementing an interface, method parameters can safely widen and return values can safely narrow.

* **Invariance** - When a type narrows (e.g. when a class is subclassed) and the parameter and return types do not change, they are considered _invariant_.
* **Covariance** - When a type narrows and either the parameter and/or return types narrow as well, they are considered _covariant_ (because they are varying in the same direction).
* **Contra-variance** - When a type narrows and either the parameter and/or return types widen, they are considered _contra-variant_ (because they are varying in the opposite direction).

| :warning: WARNING          |
|:---------------------------|
| Technically advanced topic |

Ecstasy defines two supporting terms to help clarify the variance rules:

 * **Consumes**: A type _consumes_ another type `T` iff it contains a method or property that consumes `T`. A method consumes `T` iff (i) it has a parameter of type `T`; (ii) it has a parameter of a type that produces `T`; or (iii) it has a return of a type that consumes `T`. A property consumes `T` iff (i) the type of the property is `T` and the property is settable; (ii) the type of the property produces `T` and the property is settable; or (iii) the type of the property consumes `T`.
 * **Produces**: A type _produces_ another type `T` iff it contains a method or property that produces `T`. A method produces `T` iff (i) it has a return of type `T`; (ii) it has a parameter of a type that consumes `T`; or (iii) it has a return of a type that produces `T`. A property produces `T` iff (i) the type of the property is `T`; (ii) the type of the property consumes `T` and the property is settable; or (iii) the type of the property produces `T`.

TODO  the compiler cannot prove type incompatibility, but also cannot _absolutely_ prove type compatibility. In most cases, the compiler raises an error when it cannot prove type compatibility, but there are several common use cases in which type variance at runtime is both desirable and correct, so the compiler chooses to defer the remaining portion of the type compatibility proof until run-time (or earlier at link-time, if possible). These purposeful instances of compiler rule-bending are created to allow some common and useful programming practices, without dramatically increasing the complexity of the source code.

    static void sort(List<Orderable> list)

* `B` is a parameterized `B1` and `A` is a parameterized `A1`, and `B1` _is-a_ `A1` **and** for each parameter `Pb` of `B`, either `A` has no corresponding parameter `Pa`, or `Pa` _is-a_ `Pb` ... TODO explain co-variance and contra-variance, and consumes/produces

| Prev: [Understanding classes](./lang-classes)	| Next: [Basic building blocks](./core-types)	|
|----------------------------------------------	|----------------------------------------------	|
