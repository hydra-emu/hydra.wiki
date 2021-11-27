# Coding style
Any changes to `/include`, `/src` and any emulators that are not cloned from a different project must follow the coding style demonstrated below.    
You can ensure the maintenance of this style by going through files and looking for style errors, and making a pull request containing any of your changes.

As with every wiki page, this can be edited for proofreading or if a change needs to be added to the coding style.

## Table of contents
 - [Basic rules](#basic-rules)
 - [Naming conventions](#naming-conventions)
 - [Casting](#casting)
 - [Inheritance](#inheritance)
 - [Commenting](#commenting)
 - [Header files](#header-files)
 - [Portability](#portability)
---
### Basic rules
This project uses a `cpp20` compiler. Do not use `cpp2x` features in your code.
Every separate emulator must be in its own folder, do not add emulator source code in `/include` or `/src`.
Any code that was copied from websites must include a link to said code.
Write code that matches the style of the existing project code.

---

### Naming conventions
Classes use CamelCase:
````cpp
class ExampleClassName;
````
Nested namespaces use the C++17 syntax:
````cpp
namespace Foo::Bar {
	class Quux;
}
````
If you want to use an object from a different namespace, use type aliases.
````cpp
// Never do 'using namespace Foo::Bar'
class Foo {
private:
	// Do this instead
	using Quux = Foo::Bar::Quux;
public:
	// You can now type Quux instead of Foo::Bar::Quux
}
````
Private member variables use snake_case with a leading underscore,
public member variables use CamelCase:
````cpp
class Foo {
public:
    bool IsLogging;
private:
	int member_var_;
}
````
Public member functions use CamelCase and private member functions use snake_case.    
Arguments use snake_case
````cpp
class Foo {
public:
	Foo* CreateFooFromBar(const Bar& bar_ref, int size);
private:
	void calculate_data();
}
````
Variables within functions use snake_case.

---
### Casting
Do not use C style casts. Avoid casts in general.
If you have to use a cast, use a `static_cast` almost always and `dynamic_cast` whenever you must.
`const_cast` and `reinterpret_cast` should be avoided.
````cpp
// Even when converting a base to a derived class pointer,
// use a static_cast if you're sure that the conversion is possible
std::unique_ptr<Base> p_base = std::make_unique<Derived>();
// This works. We know p_base can be converted to Derived*,
// no need to use dynamic_cast
Derived* p_derived = static_cast<Derived*>(p_base.get());
//////////////////////////////////////////////////////
std::unique_ptr<Base> p_base = get_random_derived();
Derived* p_derived = dynamic_cast<Derived*>(p_base.get());
if (p_derived) {
	// do stuff with p_derived
} else {
	// could not cast Base* to Derived*
}
````

---
### Inheritance
Avoid using private inheritance.
Virtual functions in base classes should be declared `private` whenever possible
````cpp
// Suggestion: private virtual functions should be named with a leading 'v_'
// however this is not necessary
class Base {
private:
	// Despite being private, this function can still be overriden in derived classes
	// If you need to use this function in derived classes, declare it protected instead
	void v_draw();
}
````
Whenever you need to override a virtual function, declare the derived function `override` as a guarantee that
the function signature is correct:
````cpp
class Derived : public Base {
private:
	void v_draw() override;
}
````


---
### Commenting
Implement this section and close issue #9

---
### Header files
Almost every header file should have its corresponding `.cpp` file. Short classes or ones that use templates can be an exemption to this rule.    
Use both `#pragma once` and include guards
The include guards should be named according to the namespace, but this is not necessary.
````cpp
#pragma once
#ifndef TKPEMU_GAMEBOY_BUS_H
#define TKPEMU_GAMEBOY_BUS_H
namespace TKPEmu::Gameboy::Devices {
	// ...
}
#endif
````

---
### Portability
Code written should run in Windows and Linux alike.    
Do not use OS specific libraries such as `windows.h` or `unistd.h`

---