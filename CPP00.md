This mini-project is a brief introduction to the syntax and some new, basic concepts of the language and the OOP.

## EX 00

In this exercise, the aim is to understand what namespaces are and why are they used.

A namespace is an abstract container or environment that holds a set of identifiers, such as variable names, function names, or class names, and maps them to objects, ensuring that these identifiers are unique within the namespace. It helps to organize and manage the scope of these names, preventing naming conflicts in larger programs. For example, you could use two different functions named `putChar()`, as long as they belonged to different namespaces (p.e. `std::putChar()` and `myNamespace::putChar()`).

## EX 01

In this exercise, you are introduced to classes (how to declare them, what member functions are, access specifiers...), and, of course, to objects.

Classes are user-defined data types. A class acts as a model to create an object. Classes have access specifiers (private, public or protected), member functions (functions declared and defined within the class' scope) and data members (variables that belong to that class).

Imagine we have a public function. This means this function can be called from outside de class (p.e. through an object of that class, in the main). Now, imagine we have a private variable. This variable can be used as a normal variable within the class (you can manipulate it as usual), but it will be inaccessible from outside (p.e. your program won't compile if you try to call it).

The protected access specifier will be used and explained later, along with other concepts.

## EX 02

This exercise is a way to become more comfortable with the concepts learned in the previous exercise.