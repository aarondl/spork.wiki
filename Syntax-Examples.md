Doing OOP properly in C++ is very annoying. To modify any object, changes are required in at least 3 files which are /mostly/ copy pasta, but have subtle differences that require each to be thought of separately. Example:

```c++

// base.h
class Base {
  virtual Foo<Blah> doSomething(Baz thing) = 0;
//                                  ^^^^^ unused var name adds confusion
}

// derived.h
class Derived : public Base {
    Foo<Blah> doSomething(Baz stuff) override;
//  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ copy pasta
//                            ^^^^^ unused var name that may not match the base name,
//                                  causing confusion and extra work refactoring
}

// derived.cpp
Foo<Blah> Derived::doSomething(Baz target) { .. }
//^^^^^^^          ^^^^^^^^^^^^^^^ copy pasta
//        ^^^^^^^^^ but signature has a different structural format than above
//                                 ^^^^^^ variable name can again be different
```