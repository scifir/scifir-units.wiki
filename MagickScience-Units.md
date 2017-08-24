MagickScience Units is the name of the module of units of MagickScience. Their goal is to allow to the developer to work with scalar units and vector units without having to concern with all the conversion of dimensions, the projection of the vectors, and any other math related to the common use of units.

In general terms, MagickScience Units is composed of the following structure of classes:
* unit (abstract class): base class of units.
* scalar_unit (abstract class): inherits unit.
* vector_unit (abstract class): inherits unit and hyper_spherical_coordinates.
* auto_unit (normal class): inherits unit: Has their own real dimensions and doesn't allows to change them after instantiating it.
* auto_scalar (normal class): inherits auto_unit and scalar_unit.
* auto_vector (normal class): inherits auto_unit and vector_unit.
* scalar_unit_crtp<T> (template class): used to create new scalar units, to evade to used auto_scalar. Explained below.
* vector_unit_crtp<T> (template class): as scalar_unit_crtp<T> but for vector units.

Additional to that, MagickScience Units allows to create distance, length, mole, velocity, and any other scalar unit and vector unit that exists on science. The basic units covered are:
* length [m]
* mass [g]
* time [s]
* charge [C]
* temperature [K]
* mole [mol]
* data [B]
* light [cd]

These are, also, the 8 basic dimensions around which all the other units are constructed (as is common knowledge on science). There's a huge amount of more units covered, explained later.