## Introduction
Units is the name of the module of units of MagickScience. Inside MagickScience, it's referred as Units (with the uppercase U), and outside MagickScience it can be referred as MagickScience Units in order to don't use a confuse term.

The goal of Units is to allow the developer to work with scalar units and vector units without having to concern with all the conversion of dimensions, the projection of the vectors, and any other math related to the common use of units.

In general terms, Units is composed of the following structure of classes:
* unit (abstract class): base class of units.
* scalar_unit (abstract class): inherits unit.
* vector_unit (abstract class): inherits unit and hyper_spherical_coordinates.
* auto_unit (normal class): inherits unit: Has their own real dimensions and doesn't allows to change them after instantiating it.
* auto_scalar (normal class): inherits auto_unit and scalar_unit.
* auto_vector (normal class): inherits auto_unit and vector_unit.
* scalar_unit_crtp<T> (template class): used to create new scalar units, to evade to used auto_scalar. Explained below.
* vector_unit_crtp<T> (template class): as scalar_unit_crtp<T> but for vector units.

## Basic units and dimensions
Units allows to create distance, length, mole, velocity, and any other scalar unit and vector unit that exists on science. There are all the basic units covered for that purpose, and are the following:

| Units       | Dimensions | Type   |
| ----------- | :--------: | :----: |
| length      | m          | scalar |
| mass        | g          | scalar |
| time        | s          | scalar |
| charge      | C          | scalar |
| temperature | K          | scalar |
| mole        | mol        | scalar |
| data        | B          | scalar |
| light       | cd         | scalar |

These are, also, the 8 basic dimensions around which all the other units are constructed (as is common knowledge on science). There's a huge amount of more units covered, explained later.

## Quick example
The use of the scalar units is very simple. An example explains it fully (using the scalar unit length):

```cpp
using namespace physics::units;
/* ... */
length a = 100_m;
length b = 50_m;
wcout << (a + b);
wcout << (a - b);
wcout << (a * b);
wcout << (a / b);
wcout << (a ^ 2);
```

The output will be, as can be deduced: 150 [m], 50 [m], 5000 [m2], 2 [empty], 10000 [m2]. The sum, substraction, multiplication, division and pow give for scalar units the expected result that is already defined on science, it doesn't change. vector units also gives the sum, substraction, dot product and cross product of vectors defined inside math.

There are more characteristics for scalar units and vector units: assignment operators (+=, -=, etc), comparison operators (<, >, <=, ==, etc), increment / decrement, abbreviations, unit conversion, among many others, all explained later.

## How to use Units
### The header
The header of Units is at the root folder of MagickScience, then it's just needed to include it as follows:

```cpp
#include "MagickScience/units.hpp"
```

It's needed also to have included MagickScience inside the toolchain.

### Initialization
A scalar unit can be instantiated by two different ways:

```cpp
length a = 100_m;
length a ("100 m");
```

A vector unit can be instantiated also by two different ways. An example for a 3D vector unit is:

```cpp
velocity a (100 _m/_s, 10, 50);
velocity a ("100 m/s", 10, 50);
```

The recommended way is to use the literals (like _m and _s) for the cases of one dimension, and the string initialization for the cases of two or more dimensions, because, as illustrated on the example, to use two or more literals gives a worst sintaxis.

The value of the unit can also be calculated during initialization, as this example shows:

```cpp
density a = 100_m^3/50_g;
```

The density of the example will be 2 m^3/g.

The last topic to know about initialization is that dimensions can have more than one prefix at the same time, for example:

```cpp
volume a ("10 cm*mm*cm");
```

The volume of the example will have dimensions cm*mm*cm, or, when printed, cm2*mm. Comfortably, Units aren't restricted to one prefix at the same time.

### Display of units
The display of units is done to an std::ostream class using the classical operator <<. An example for displaying units is:

```cpp
length a = 50_m;
wcout << a << endl; // prints '50 m'
volume b ("10 cm*mm*cm");
wcout << b << endl; // prints '10 cm2*mm'
```

Always, units are displayed with a number followed by the actual dimensions being used (actual dimensions are covered in the following subsection). As the example of the volume shows, different prefixes are all printed, as needed.

When it's needed a shortcut to print quickly, print() is the best function to use:

```cpp
length a = 100_m;
a.print();
```

### Use of abbreviations
Abbreviations inside MagickScience allow to use N (of Newton), Pa (of Pascal), Da (from Dalton), and any other abbreviation that science knows. In order to use abbreviations normal dimensions have to be replaced by their respective abbreviation, equally as on math:

```cpp
pressure a ("100 Pa");
```

Abbreviations are displayed instead of dimensions. To change abbreviations, change_dimensions() is the function to use:

```cpp
pressure a("100 Pa");
a.change_dimensions("kg/s2*m");
```

change_dimensions() also allows to change prefixes in order to use different prefixes:

```cpp
volume a ("100 m3");
a.change_dimensions("cm*m*m");
```

### Arithmetic operations
Arithmetic operations are done using units and / or number. Preferably, always it's best to use units in order to have clarity with the dimensions being used. Arithmetic operations are quickly explained for both cases in the following example:

```cpp
// Operations with other units:
length a = 100_m;
a += 10_m;
a -= 5_m;
wcout << (a + 50_m);
wcout << (a - 50_m);
wcout << (a * 50_m);
wcout << (a / 50_m);
wcout << (a ^ 2);
// Operations with numbers:
a += 10;
a -= 5;
a *= 2;
a /= 3;
a ^= 5;

All the operators work as math works, excepting ^= with numbers.

### Comparison operations

### Conversion of non-SI units

### User-defined functions
The first additional topic to know about scalar units and vector units is the way to define functions with them. They're always a reference inside the parameters of the function that uses them (or a const-reference):

```cpp
void some_function_with_scalar_units(const scalar_unit& a, const scalar_unit& b)
{
    /* ... */
}
```

As seen above, because scalar_unit is an abstract class it has to be declared as a reference inside the function declaration, it can never be instantiated as a normal class. For vector units it's the same:

```cpp
void some_function_with_vector_units(const vector_unit& a, const vector_unit& b)
{
    /* ... */
}
```

It's never needed to use scalar_unit_crtp<T> and vector_unit_crtp<T> as a parameter. The reason of that is, besides of those classes being a template-class, the fact that if that's done then auto_scalar and auto_vector will not work inside that function, and those classes are needed if there isn't a specific unit class of some dimension (as length, velocity, as any other unit class are). Because of a similar reason, auto_scalar and auto_vector can't be part of a function signature, because then that function won't allow normal units as length and velocity, to be passed as parameters there.

If it's needed to have a function that works with scalar units and vector units at the same time, it's needed to use a unit class parameter there. An example of that is:

```cpp
void some_function_with_vector_and_scalar_units(const unit& a, const unit& b)
{
    /* ... */
}
```

This example function allows both scalar and vector units to be used inside.

### Creation of new units

## Abbreviations list

## Units list

## Conversion list