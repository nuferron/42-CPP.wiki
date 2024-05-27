The aim of this mini-project is to get introduced to casts in C++, their syntax, types and purposes.

C++ supports 4 types of casts:

* `static_cast`:  It will convert between built-in types, even when there is a loss of precision. In addition, the `static_cast` operator can also convert between related pointer types.

* `const_cast`: It changes the _const-ness_ of the expression. It can make something _const_ what was not _const_ before, or it can make something volatile/changeable by getting rid of the _const_.

* `reinterpret_cast`: It can convert from any built-in type to any other, and from any pointer type to another pointer type. It is a very powerful cast, but it is very dangerous too, so it should be avoided when possible.

* `dynamic_cast`: It is exclusively used for handling polymorphism. You can cast a pointer or reference to any polymorphic type to any other class type (a polymorphic type has at least one virtual function, declared or inherited). You can use it to cast downwards, sideways or even up another chain. The `dynamic_cast` will seek out the desired object and return it if possible. If it can't, it will return `nullptr` in the case of a pointer, or throw `std::bad_cast` in the case of a reference.
