## Introduction
Units is the name of the module of units of MagickScience. Inside MagickScience, it's referred as Units (with the uppercase U), and outside MagickScience it can be referred as MagickScience Units in order to don't use a confuse term.

The goal of Units is to allow the developer to work with scalar units and vector units without having to concern with all the conversion of dimensions, the projection of the vectors, and any other math related to the common use of units.

In general terms, Units is composed of the following structure of classes:
![Diagram of MagickScience Units](https://github.com/Iarfen/MagickScience/blob/master/docs/diagram%20of%20unit%20classes.png)

* unit (abstract class): base class of units.
* scalar_unit (abstract class): inherits unit.
* vector_unit (abstract class): inherits unit and hyper_spherical_coordinates.
* auto_unit (normal class): inherits unit: Has their own real dimensions and doesn't allows to change them after instantiating it.
* auto_scalar (normal class): inherits auto_unit and scalar_unit.
* auto_vector (normal class): inherits auto_unit and vector_unit.
* unit_crtp<T> (template class): inherits from unit and adds the static variables of dimensions to be usable by unit classes.
* scalar_unit_crtp<T> (template class): used to create new scalar units, to evade to use auto_scalar in order to save some memory. Explained below.
* vector_unit_crtp<T> (template class): as scalar_unit_crtp<T> but used for vector units.

## Basic units and dimensions
Units allows to create distance, length, mole, velocity, and any other scalar unit and vector unit that exists on science. There are all the basic units covered for that purpose, and are the following:

| Basic unit  | Dimensions | Type   |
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
wcout << (a + b); // prints '150 m'
wcout << (a + 20_m); // prints '120 m'
wcout << (a - b); // prints '50 m'
wcout << (a - 10_m); // prints '90 m'
wcout << (a * b); // prints '5.000 m2'
wcout << (a * 5_m); // prints '500 m2'
wcout << (a / b); // prints '2 [empty]'
wcout << (a / 2_m); // prints '50 [empty]'
wcout << (a ^ 2); // prints '10.000 m2'
```

The sum, substraction, multiplication, division and pow give for scalar units the expected result that is already defined on science, it doesn't change. vector units also gives the sum, substraction, dot product and cross product of vectors defined inside math.

There are more characteristics for scalar units and vector units: assignment operators (+=, -=, etc), comparison operators (<, >, <=, ==, etc), increment / decrement, abbreviations, unit conversion, among many others, all explained later.

## How to use Units
### The header
The header of Units is at the root folder of MagickScience, then it's just needed to include it as follows:

```cpp
#include "MagickScience/units.hpp"
```

It's needed also to have included MagickScience inside the toolchain.

### Unit literals
Literals of units are implemented for dimensions and abbreviations, including all the known prefixes they can have. An example of literals is the following:

```cpp
10_m;
100_N;
50_km / 20_MPa;
```

Literals of units can be used to initialize units (as is their most common use), math expressions, conditional expressions (inside if statements), as parameters to functions that request a unit.

Literals provide a very clean syntax to work with units, so use literals always you can, cause it's the most flexible way to program a big software that requires scientific calculations inside it.

### Initialization
A scalar unit can be instantiated by two different ways:

```cpp
length a = 100_m;
length a ("100 m");
```

A vector unit can be instantiated also by two different ways. An example for a 3D vector unit is:

```cpp
velocity a (100 _m / _s, 10, 50);
velocity a ("100 m/s", 10, 50);
```

A vector unit can also be instantiated with one angle in order to have a 2D vector, and with a direction in order to have a 1D vector.

The recommended way to instantiate is to use the literals (like _m and _s) for the cases of one dimension, and the string initialization for the cases of two or more dimensions, because, as illustrated on the example, to use two or more literals gives a worst sintaxis.

The value of the unit can also be calculated during initialization, as this example shows:

```cpp
density a = 100_m ^ 3 / 50_g;
```

The density of the example will be 2 m^3/g.

Dimensions can have more than one prefix at the same time, which inside this library is called multi-prefixes initialization. For example:

```cpp
volume a ("10 cm * mm * cm");
```

The volume of the example will have dimensions cm*mm*cm, or, when printed, cm2*mm. Comfortably, Units aren't restricted to one prefix at the same time. This multi-prefixes initialization can be used for both scalar and vector units.

Finally, units can be initialized with a different prefixes than the one that the operation gives. For example:

```cpp
length a = 10_m;
length b = 5_m;
area c (a * b); // gives an area with dimensions m2
area d (a * b,"cm2"); // gives an area with dimensions cm2
```

### Automatic dimensions
Not necessarily there exist a unit for every dimensional case. There are infinite cases on which the final dimension of a math calculation isn't covered by any unit provided by the library and, although as the final section of this document explains, new units of any dimension can be easily created with just two lines of code, not necessarily it's comfortable to create a new unit for every new math calculation done that doesn't has a unit with the proper dimensions.

In those cases, auto_unit, auto_scalar and auto_vector are the solution, which are special classes that provides automatic initialization of any dimension:

```cpp
auto_scalar a = 100_m * 50_s / 2000_MPa;
auto_vector b = (100_m * 50_s / 2000_MPa,10,150);
```

Here, a is a scalar_unit class and b a vector_unit class that will have the dimensions of the expression 100_m * 50_s / 2000_MPa given to initialize it.

auto_unit is not a class intended to be used if the result can be solved by auto_scalar or auto_vector, because auto_unit inherits directly from unit and isn't considered an scalar_unit or a vector_unit class, as auto_scalar (which is a scalar_unit) and auto_vector (which is a vector_unit).

A final consideration is that auto_scalar, auto_vector and auto_unit cannot change from dimensions once they are initialized, they can only change prefixes and abbreviations with the change_dimensions() function, as any other unit (of which no one can change their real dimensions).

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

Empty dimensions are displayed [empty], as the following example shows:

```cpp
length a = 100_m;
wcout << (a / 20_m); // prints '5 [empty]'
```

### Use of abbreviations
Abbreviations inside MagickScience allow to use N (of Newton), Pa (of Pascal), Da (from Dalton), and any other abbreviation that science knows. In order to use abbreviations normal dimensions have to be replaced by their respective abbreviation, equally as on math:

```cpp
pressure a ("100 Pa");
```

Abbreviations are displayed instead of dimensions. To change abbreviations, change_dimensions() is the function to use:

```cpp
pressure a("100 Pa");
a.change_dimensions("kg / s2 * m");
```

change_dimensions() also allows to change prefixes in order to use different prefixes:

```cpp
volume a ("100 m3");
a.change_dimensions("cm * m * m");
```

### Arithmetic operations
Arithmetic operations are done using units and / or number. Preferably, always it's best to use units in order to have clarity with the dimensions being used. Arithmetic operations are quickly explained for both cases in the following example:

```cpp
// Operations with other units:
length a = 100_m;
a += 10_m; // adds 10 meters
a -= 5_m; // substracts 5 meters
a = 200_m; // a now represents 200 meters
wcout << (a + 50_m); // outputs '150 m'
wcout << (a - 50_m); // outputs '50 m'
wcout << (a * 50_m); // outputs '5000 m2'
wcout << (a / 50_m); // outputs '2 [empty]'
wcout << (a ^ 2); // outputs '10.000 m2'
// Operations with numbers:
a += 10;
a -= 5;
a *= 2;
a /= 3;
a ^= 5;
```

All the operators work as math works, excepting ^= with numbers. The operators *=, /= and ^= aren't defined for units with units, because if they where, they would be changing the dimensions of the initial unit, which isn't the intention of the library, which at the opposite, provides dimensions-safety.

### Comparison operations
Comparison operations of units are done using the classical comparison operators of C++: ==, !=, <, >, <=, >=. Comparison operations can be done with units using the same literals of initialization, as the following example shows:

```cpp
length a = 10_m;
if (a < 20_m)
{
    wcout << "a is shorter than 20 m";
}
if (a == 10_m)
{
    wcout << "a is equal to 10 m";
}
if (a > 5_m)
{
    wcout << "a is larger than 5 m";
}
```

Comparison operations are intented do be done always with other units, not with numbers, in order to always have dimensions compared to other dimensions, otherwise an error with prefixes can happen, and the program then can give an unespected behavior. For that reason, comparison of units with numbers hasn't been implemented, and then the following code will not compile:

```cpp
length a = 10_m;
if (a < 20) // gives error at compile-time because the operator < (const unit&,int) is not implemented
{
    wcout << "a is shorther than 20 m";
}
```

Comparison operations can be done with strings if there's more than one dimension in the unit to compare on. The following example demonstrates it:

```cpp
velocity a ("50 m/s");
if (a < "100 m/s")
{
    wcout << "a is slower than 100 m/s";
}
```

### Testing dimensions
To know if a unit has some set of dimensions, the function has_dimensions() is used, which receives as parameter a well-formatted dimension structure string, identical to the one used for initialization:

```cpp
length a ("50 m");
if (a.has_dimensions("s"))
{
    /* this part won't get executed because a has dimensions 'm' */
}
```

To know if a unit has empty dimensions, the function has_empty_dimensions() is used:

```cpp
length a ("50 m");
length b ("20 m");
auto_scalar c = a / b;
if (c.has_empty_dimensions())
{
    /* some code here */
}
```

### Conversion of non-SI units
Units have a conversion feature to work with data that doesn't has SI dimensions. England units, among other systems, are supported. An example of a conversion is the following:

```cpp
length a ("100 in");
```

When performing a conversion, the dimension is automatically converted to their SI counterpart, and because of that reason the cause never has two dimensions system in their result, it only has one.

A list of all the supported conversion is provided inside the reference at the last of this chapter.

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
To create new units, two macros have been created for scalar units, and two macros have been created for vector units. The following example illustrates it:

```cpp
SCALAR_UNIT_HPP(unit_name); // inside a .hpp file
VECTOR_UNIT_HPP(unit_name); // also inside a .hpp file

/* ... */

SCALAR_UNIT_CPP(unit_name,"dimensions_string"); // inside the .cpp file counterpart
VECTOR_UNIT_CPP(unit_name,"dimensions_string"); // also inside the .cpp file counterpart
```

The dimensions_string has to be on the same format as the display of units, adding a number that represent the scale of the dimension after the symbol of it.

The macros has also been define to allow to define new functions specific for the new units, that doesn't have meaning for other units. Those macros are the following:

```cpp
SCALAR_UNIT_HPP_BEGIN(unit_name);
    void some_function() const;
SCALAR_UNIT_HPP_END();

VECTOR_UNIT_HPP_BEGIN(unit_name);
    void some_other_function() const;
VECTOR_UNIT_HPP_END();

/* ... */

SCALAR_UNIT_CPP(unit_name,"dimensions_string");

void unit_name::some_function() const
{
    /* implementation of the function */
}

VECTOR_UNIT_CPP(unit_name,"dimensions_string");

void unit_name::some_other_function() const
{
    /* implementation of the function */
}
```

User-defined units, as any other C++ object, can have any number of member-functions and member-variables defined using those macros, and so the user has no limit to create the units he needs, whatever that need is.

## Reference
All the topics to know about MagickScience Units are listed here, including all prefixes, abbreviations, literals, units and conversions.

### Prefixes list
All the SI prefixes are supported, listed here:

| Prefix  | Symbol | Factor |
| ------- | :----: | :----: |
| Yotta   | Y      | 10^24  |
| Zetta   | Z      | 10^21  |
| Exa     | E      | 10^18  |
| Peta    | P      | 10^15  |
| Tera    | T      | 10^12  |
| Giga    | G      | 10^9   |
| Mega    | M      | 10^6   |
| kilo    | k      | 10^3   |
| hecto   | h      | 10^2   |
| deca    | da     | 10     |
| deci    | d      | 10^-1  |
| centi   | c      | 10^-2  |
| milli   | m      | 10^-3  |
| micro   | μ      | 10^-6  |
| nano    | n      | 10^-9  |
| pico    | p      | 10^-12 |
| femto   | f      | 10^-15 |
| atto    | a      | 10^-18 |
| zepto   | z      | 10^-21 |
| yocto   | y      | 10^-24 |

### Abbreviations list
The abbreviations supported already inside MagickScience are the following:

| Abbreviation  | Symbol | Represents         | Dimensions |
| ------------- | :----: | :----------------: | :--------: |
| Hertz         | Hz     | Cycles             | 1/s        |
| Newton        | N      | Force              | g*m/s2    |
| Pascal        | Pa     | Pressure           | g/m*s2    |
| Joule         | J      | Energy             | g*m2/s2   |
| Watts         | W      | Power              | g*m2/s3   |
| Ampere        | A      | Electric current   | C/s        |
| Volt          | V      | Electric voltage   | g*m2/s3*A |
| Farad         | F      | Electric capacitance | s4*A2/g*m2 |
| Ohm           | Ω      | Electric resistance | g*m2/s3*A2 |
| Siemens       | S      | Electrical conductance | s3*A2/g*m2 |
| Weber         | Wb     | Electric voltage   | g*m2/s2*A |
| Tesla         | T      | Magnetic flux      | g/s2*A    |
| Henry         | H      | Electric inductance | g*m2/s2*A2 |
| Lumen         | lm     | Luminous flux      | cd         |
| Lux           | lx     | Illuminance        | cd/m2      |
| Becquerel     | Bq     | Radioactivity      | 1/s        |
| Gray          | Gy     | Ionizing radiation | m2/s2      |
| Sievert       | Sv     | Ionizing radiation | m2/s2      |
| katal         | kat    | Catalytic Activity | mol/s      |
| Angstrom      | Å      | Length             | 1/m10      |
| Litre         | L      | Fluid volumes      | dm3        |
| Minute        | min    | Time               | 60 s        |
| Hour          | h      | Time               | 3.600 s     |
| Day           | d      | Time               | 86.400 s    |
| Astronomical unit | AU | Universe distance  | 149.597.870.700 m |
| Parsec        | pc     | Universe distance  | 30.856.775.814.913.700 m |
| Electron-Volt | eV     | Energy             | 1.60217656535 e-19 J |
| Dalton        | Da     | Atomic mass        | 1.6605388628 e−27 kg |
| Atomic Mass Unit | amu | Atomic mass        | 1.6605388628 e−27 kg |
| barn          | b      | Area (nuclear physics) | 10^-28 m2 |
| Molarity      | M      | Concentration of particles | mol/L |
| Particles     | particles | Molarity by amount of particles | mol |
| Parts per million | ppm | Proportion of particles | 1/10^6 g/g |
| Parts per billion | ppb | Proportion of particles | 1/10^9 g/g |

### Units list
The units already defined inside MagickScience are the following:

| Unit          | Represents         | Type             | Science          | Dimensions |
| ------------- | :----------------: | :--------------: | :--------------: | :--------: |
| Area          | Amount of linear space an object has | Scalar | Physics - Mechanics | m2 |
| Volume        | Amount of space an object has | Scalar | Physics - Mechanics | m3 |
| Curvature     |  | Scalar | Physics - Mechanics | 1/m |
| Distance      | Distance between two points | Scalar | Physics - Mechanics | m |
| Velocity      | Change of position with time | Vector | Physics - Mechanics | m/s |
| Acceleration  | Change of velocity with time | Vector | Physics - Mechanics | m/s2 |
| Jerk          |  | Vector | Physics - Mechanics | m/s3 |
| Snap          |  | Vector | Physics - Mechanics | m/s4 |
| Angular velocity | Change of angular position with time | Vector | Physics - Mechanics | rad/s |
| Angular acceleration | Change of angular velocity with time | Vector | Physics - Mechanics | rad/s2 |
| Angular momentum     |  | Vector | Physics - Mechanics | m2*kg/s |
| Impulse       |  | Vector | Physics - Mechanics | m*kg/s |
| Force         |  | Vector | Physics - Mechanics | kg*m/s2 |
| Torque        |  | Vector | Physics - Mechanics | kg*m2/s2 |
| Pressure      |  | Vector | Physics - Mechanics | kg/m*s2 |
| Surface tension |  | Vector | Physics - Mechanics | kg/s2 |
| Stiffness     |  | Scalar | Physics - Mechanics | kg/s2 |
| Moment of inertia |  | Scalar | Physics - Mechanics | m2*kg |
| Volumetric flow |  | Scalar | Physics - Mechanics | m3/s |
| Diffusion coefficient     |  | Scalar | Physics - Mechanics | m2/s |
| Compressibility     |  | Scalar | Physics - Mechanics | m*s2/kg |
| Energy |  | Scalar | Physics - Thermodynamics | kg*m2/s2 |
| Action |  | Scalar | Physics - Thermodynamics | kg*m2/s  |
| Power  |  | Scalar | Physics - Thermodynamics | kg*m2/s3 |
| Power density       |  | Scalar | Physics - Thermodynamics | kg/m*s3 |
| Enthalpy            |  | Scalar | Physics - Thermodynamics | kg*m2/s2 |
| Entropy             |  | Scalar | Physics - Thermodynamics | kg*m2/K*s2 |
| Heat capacity       |  | Scalar | Physics - Thermodynamics | kg*m2/K*s2 |
| Heat flux density   |  | Scalar | Physics - Thermodynamics | kg/s3      |
| Thermal conductivity |  | Scalar | Physics - Thermodynamics | kg*m/K*s3 |
| Thermal diffusivity |  | Scalar | Physics - Thermodynamics | m2/s |
| Thermal resistance  |  | Scalar | Physics - Thermodynamics | K*s3/kg*m2 |
| Thermal expansion coefficient |  | Scalar | Physics - Thermodynamics | 1/K |
| Temperature gradient |  | Vector | Physics - Thermodynamics | K/m |
| Energy flux density |  | Scalar | Physics - Thermodynamics | kg/s3 |
| Electric current    |  | Scalar | Physics - Electromagnetism | A |
| Voltage             |  | Scalar | Physics - Electromagnetism | V |
| Electric displacement field |  | Vector | Physics - Electromagnetism | A*s/m2 |
| Electric charge density     |  | Scalar | Physics - Electromagnetism | A*s/m3 |
| Electric current density    |  | Scalar | Physics - Electromagnetism | A/m2 |
| Electric field strength     |  | Vector | Physics - Electromagnetism | Kg*m/A*s3 |
| Electron mobility   |  | Scalar | Physics - Electromagnetism | A*s2/kg |
| Inductance          |  | Scalar | Physics - Electromagnetism | H |
| Electrical conductivity |  | Scalar | Physics - Electromagnetism | A2*s3/kg*m3 |
| Electric resistance |  | Scalar | Physics - Electromagnetism | Ω |
| Electric conductance |  | Scalar | Physics - Electromagnetism | F |
| Capacitance         |  | Scalar | Physics - Electromagnetism | A2*s4/m2*kg |
| Permittivity        |  | Scalar | Physics - Electromagnetism | A2*s4/kg*m3 |
| Resistivity         |  | Scalar | Physics - Electromagnetism | kg*m3/A2*s3 |
| Linear charge density |  | Scalar | Physics - Electromagnetism | A*s/m |
| Frequency drift |  | Scalar | Physics - Electromagnetism | 1/s2 |
| Polarization density |  | Scalar | Physics - Electromagnetism | A*s/m2 |
| Magnetic permeability |  | Scalar | Physics - Electromagnetism | A2*s2/kg*m |
| Magnetization |  | Scalar | Physics - Electromagnetism | A/m |
| Magnetic flux |  | Scalar | Physics - Electromagnetism | Wb |
| Magnetic strength |  | Vector | Physics - Electromagnetism | Wb/m2 |
| Magnetic moment |  | Vector | Physics - Electromagnetism | A*m2 |
| Magnetic reluctance |  | Scalar | Physics - Electromagnetism | A2*s2/kg*m2 |
| Magnetic vector potential |  | Vector | Physics - Electromagnetism | kg*m/A*s2 |
| Magnetic rigidity |  | Scalar | Physics - Electromagnetism | kg*m/A*s2 |
| Magnetomotive force |  | Vector | Physics - Electromagnetism | A |
| Magnetic susceptibility |  | Scalar | Physics - Electromagnetism | A2*s2/kg*m |
| Specific angular momentum |  | Vector | Physics - Astronomy | m2/s |
| Wavenumber |  | Scalar | Physics - Waves | 1/m |
| Frequency  |  | Scalar | Physics - Waves | 1/m |
| Optical power |  | Scalar | Physics - Optics | 1/m |
| Luminance |  | Scalar | Physics - Optics | cd/m2 |
| Illuminance |  | Scalar | Physics - Optics | lx |
| Luminous flux |  | Scalar | Physics - Optics | lm |
| Luminous energy |  | Scalar | Physics - Optics | cd*sr*s |
| Luminous exposure |  | Scalar | Physics - Optics | cd*sr*s/m2 |
| Luminous efficacy |  | Scalar | Physics - Optics | lm/W |
| Ionizing radiation |  | Scalar | Physics - Optics | A*s/kg |
| Absorbed dose |  | Scalar | Physics - Optics | m2/s3 |
| Radioactivity |  | Scalar | Physics - Radiometry | Bq |
| Irradiance    |  | Vector | Physics - Radiometry | kg/s3 |
| Radiant exposure |  | Vector | Physics - Radiometry | kg/s2 |
| Radiant intensity |  | Scalar | Physics - Radiometry | kg*m2/s3 |
| Spectral intensity |  | Scalar | Physics - Radiometry | kg*m/s3 |
| Radiance      |  | Scalar | Physics - Radiometry | kg/s3 |
| Spectral radiance |  | Scalar | Physics - Radiometry | kg/m*s3 |
| Radiant flux  |  | Vector | Physics - Radiometry | kg*m2/s3 |
| Spectral flux |  | Vector | Physics - Radiometry | kg*m/s3 |
| Density |  | Scalar | Chemistry - General | g/m3 |
| Viscosity |  | Scalar | Chemistry - General | m2/s |
| Specific volume |  | Scalar | Chemistry - General | m3/g |
| Specific heat capacity |  | Scalar | Chemistry - General | m2/s2*K |
| Specific entropy |  | Scalar | Chemistry - General | m2/s2*K |
| Specific energy |  | Scalar | Chemistry - General | m2/s2 |
| Molar volume |  | Scalar | Chemistry - General | m3/mol |
| Molar mass |  | Scalar | Chemistry - General | g/mol |
| Molar heat capacity |  | Scalar | Chemistry - General | m2*g/s2*K*mol |
| Molar enthalpy |  | Scalar | Chemistry - General | m2*g/s2*mol |
| Molar entropy |  | Scalar | Chemistry - General | m2*g/s2*K*mol |
| Molar energy |  | Scalar | Chemistry - General | m2*g/s2*mol |
| Molar conductivity |  | Scalar | Chemistry - General | s3*A2/g*mol |
| Energy density |  | Scalar | Chemistry - General | g/m*s2 |
| Molarity |  | Scalar | Chemistry - General | mol/m3 |
| Molality |  | Scalar | Chemistry - General | mol/g |
| Concentration |  | Scalar | Chemistry - General | g/g |
| Linear mass density |  | Scalar | Chemistry - General | g/m |
| Area density |  | Scalar | Chemistry - General | g/m2 |
| Dynamic viscosity |  | Scalar | Chemistry - General | g/m*s |
| Mass flow rate |  | Scalar | Chemistry - General | g/s |
| Catalytic activity |  | Scalar | Chemistry - General | kat |
| Catalytic efficiency |  | Scalar | Chemistry - Biochemistry | m3/s*mol |
| Transfer speed | Amount of bytes transferred per time | Scalar | Informatics | B/s |

### Conversion list
All the conversions already supported inside MagickScience Units are listed as follows.

If you want to contribute with a new conversion that isn't yet supported, you can email us as shortly explained here: [Contributing to MagickScience](https://github.com/Iarfen/MagickScience/blob/master/CONTRIBUTING.md)

| Conversion  | Symbol | SI unit    |
| ----------- | :----: | :--------: |
| Hectare     | ha     | 1 hm2      |
| Light-Year  | ly     | 63.241 AU  |
| Dyne        | dyn    | 0.00001 N  |
| Barye       | Ba     | 0.1 Pa     |
| Bar         | bar    | 100.000 Pa |
| Atmosphere  | atm    | 101.325 Pa |
| mmHg        | mmHg   | 133.322387415 Pa |
| Torricelli  | Torr   | 101325 / 760 Pa  |
| Inches      | in     | 25.4 mm |
| Inches      | inch   | 25.4 mm |
| Foot        | ft     | 0.3048 m |
| Foot        | foot   | 0.3048 m |
| Yard        | yd     | 0.9144 m |
| Yard        | yard   | 0.9144 m |
| Mile        | mi     | 1.609 km |
| Mile        | mile   | 1.609 km |
| Acre        | acre   | 0.4047 hm2 |
| Gallon (US)  | gal(us) | 3.785 L |
| Gallon (US)  | gallon(us) | 3.785 L |
| Fluid ounce (US) | fluid_ounce(us) | 29.5735295641119 mL |
| Quart (US)  | quart(us) | 0.94635294605158 L |
| Pint (US)   | pint(us) | 0.47317647302579 L |
| Gallon (imperial) | gal(imperial) | 4.54609000011111 L |
| Gallon (imperial) | gallon(imperial) | 4.54609000011111 L |
| Fluid ounce (imperial) | fluid_ounce(imperial) | 28.4130625006944 mL |
| Quart (imperial) | quart(imperial) | 1.13652250002778 L |
| Pint (imperial)  | pint(imperial) | 0.568261250013888 L |
| Cup (US) | cup(us) | 236.588236512895 mL |
| Tablespoon (US) | tablespoon(us) | 14.7867647820559 mL |
| Teaspoon (US)   | teaspoon(us) | 4.92892159401865 mL |
| Cup (imperial)  | cup(imperial) | 284.130625014338 mL |
| Tablespoon (imperial) | tablespoon(imperial) | 17.7581640707895 mL |
| Teaspoon (imperial)   | teaspoon(imperial)   | 5.91938802359649 mL |
| Cup | cup | 250 mL |
| Tablespoon | tablespoon | 15.0000000147868 mL |
| Teaspoon | teaspoon | 5.00000000027252 mL |
| Barrel (US) | barrel(us) | 119.240471202499 L |
| Barrel (imperial) | barrel(imperial) | 163.659240008909 L |
| Barrel (US Fed) | barrel(us_fed) | 117.347765310396 L |
| Gill (US) | gill(us) | 118.294118256447 mL |
| Gill (imperial) | gill(imperial) | 142.065312507169 mL |
| Shot | shot | 44.3602943461678 mL |
| Ounce | oz  | 28.35 g |
| Ounce | ounce | 28.35 g |
| Pound | lb | 0.4536 kg |
| Pound | pound | 0.4536 kg |
| Quarter (US) | quarter(us) | 11.3398092595095 kg |
| Quarter (imperial) | quarter(imperial) | 12.7005863706506 kg |
| Ton | ton | 1000 kg |
| Ton (US) | ton(us) | 907.184740760757 kg |
| Ton (imperial) | ton(imperial) | 1016.04690965205 kg |
| Stone (US) | stone(us) | 5.66990462975473 kg |
| Stone (imperial) | stone(imperial) | 6.3502931853253 kg |
| Quintal | quintal | 100.000000083915 kg |
| Carat | carat | 0.2 g |
| Grain | grain | 0.0647989100543398 g |
| Pound-Force | lbf | 4,448 N |
| Pound-Force | pound_force | 4,448 N |
| Ton-Force | tnf | 8,896 kN |
| Ton-Force | ton_force | 8,896 kN |
| Psi | psi | 6.894,76 Pa |
| BTU | Btu | 1.055 J |
| Foot-Pound-Force | ft-lbf | 1.356 J |
| Foot-Pound-Force | foot_pound_force | 1.356 J |
| Kilowatt-Hour | Wh | 3.600 J |
| Kilowatt-hour | kWh | 3.600.000 J |
| Horsepower | HP | 0.7355 kW |
| Horsepower | hp | 0.7457 kW |
| Celsius scale | °C | 1 K |
| Fahrenheit scale | °F | 5/9 K |
| Bit | bit | 1/8 B |
| kBit | kbit | 125 B |
| MBit | Mbit | 125 kB |
| GBit | Gbit | 125 MB |
| TBit | Tbit | 125 GB |
| PBit | Pbit | 125 TB |
| EBit | Ebit | 125 PB |
| ZBit | Zbit | 125 EB |
| YBit | Ybit | 125 ZB |