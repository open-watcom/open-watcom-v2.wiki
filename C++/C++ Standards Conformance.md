
C++ Standards Conformance
=========================

When the commercial Watcom C++ compiler was first released as open source it was significantly
behind in the area of standards conformance. The C++ project has evolved the compiler and its
libraries considerably since then, but much work remains. It is our (ambitious) intention to
bring the C++ compiler and library into conformance with the C++ 2011 standard. By skipping over
the 1998 and 2003 standards we avoid having to worry about supporting those standards as
distinct entities and we can use C++ 2011 features unconditionally in the library implementation
(for example `type_traits`).

Here we document unimplemented features to chart the progress towards C++ 2011 conformance. We
break the work on standards conformance into the following sections.

+ [**The C++ Language**](#C++Language). This refers to standards issues affecting the compiler
  itself and not the libraries. In some cases work on the libraries must wait until certain
  features in the language have been implemented. We do not typically try to work around
  language limitations in the library, instead preferring to update the compiler when necessary.

+ [**Open Watcom STL**](Open Watcom STL). Open Watcom's implementation of the C++ Standard
  Template Library. This includes most of the C++ library except for IOStreams and the C++ 2011
  support mentioned below.

+ [**Modernizing IOStreams**](#ModernizingIOStreams). Open Watcom's IOStream library is
  currently an "old-style" IOStream library. It needs to be overhauled.

+ **C++ 2011 Libraries**. We have started work on the other (non-template, non-IOStreams)
  library components described in the C++ 2011 standard, but much work remains. Open Watcom C++
  currently only supports a small subset of C++ 2011 language features and is still missing a
  few important features from C++ 1998. Many library components can only be partially updated to
  the new standard and must wait for significant compiler updates before a fully standard
  library can be provided.


<a name="C++Language"></a>
C++ Language
------------

In this section we document some (not all) areas in which the C++ compiler is known to be
standards deficient. This page does not consider library related issues. Note that the
information presented here is very incomplete right now.

### Templates

The current C++ compiler is lacking in several important (and also not so important) template
features. The following list shows some of these missing features sorted in approximate
decending order of priority.

+ Explicit template arguments for template functions.
+ Out-of-line member templates
+ Only members of a class template that are used should be instantiated (lazy instantiation).
+ Using "typename" to specify that a dependent name is a type (support incomplete).
+ Template friends.
+ Template template parameters.
+ Two phase lookup.
+ Using "template" to specify that a dependent name is a template.
+ Template function default arguments.
+ Exported templates (*will not implement*).

Very few C++ compilers support export and many believe that its inclusion in the C++ standard is
a mistake. While the C++ project intends to update the compiler to conform with the C++
standard, there are no plans to support the controversial export feature.

### Operator `new`

Open Watcom C++ currently follows the pre-standard practice of returning a null pointer if
`operator new` fails to find the necessary memory. In Standard C++ `operator new` should throw a
`std::bad_alloc` exception in such a case. In fact, the necessary exception is defined in the
library headers. This definition exists in part to pave the way for updating the library
implementation but also to allow programs that mention `std::bad_alloc` to compile without
error.

Some environments, in particular embedded systems, are very sensitive to issues of library
overhead. Users developing code for these environments may wish to retain the option of having
`operator new` return a null pointer in order to avoid the overhead of exception handling in
their programs. Although the C++ standard library needs exception support in order to conform
properly to the standard's requirements, embedded systems developers might be willing to avoid
using the standard library even while still wanting support for dynamic memory allocation.

### Argument Dependent Lookup

The C++ standard requires that functions (including operator functions) be looked up in the name
space of their arguments if they can't otherwise be located using simplier look up rules. This
behavior is called "argument dependent lookup" (ADL). Open Watcom C++ currently implements only
a limited form of ADL. In particular Open Watcom C++'s version of ADL only applies to operator
functions and then only to the name space of the function's first argument. Full support for
standard ADL rules needs to be added.

### C++ 2011 Features

Most features of C++ 2011 are not implemented. This includes rvalue references, new-style for
loops, lambda expressions, and many others.


<a name="ModernizingIOStreams"></a>
Modernizing IOStreams
---------------------

Open Watcom C++ is currently using a "classic" (old style) IOStreams library that is located in
namespace `std`. This is somewhat odd. One would normally expect a classic library to be in the
global name space and to only find a standard version of IOStreams in namespace `std`. However,
the current situation does allow Open Watcom to compile many simple I/O examples according to
the standard.

Standard IOStreams differs from the classic library in many respects and advanced users of the
library will quickly encounter the differences. Here are two of those differences:

+ Standard IOStreams are template based with separate instantiations for characters and wide
  characters. Classic IOStreams only support characters using ordinary (non-template) classes.

+ Standard IOStreams use standard locales to control formatting. Classic IOStreams does not have
  locales.

The purpose of this subproject is to upgrade Open Watcom's IOStreams library so that it will
conform to the standard. The approach we are taking is to, in effect, rewrite the entire library
from scratch. In particular, we will build the new library in a temporary name space so that it
does not interfer with the existing library while it is under construction. Although the new
library will be written "from scratch" we expect (hope) to be able to borrow significant
sections of logic, if not actual code, from the existing IOStreams library.

When the new library is ready the name spaces will be renamed to swap the new library into
namespace `std` and the old library into the temporary name space. If the result is a major
disaster, the libraries can be swapped back if necessary. Otherwise, once the new library has
stablized the old library can be, perhaps, eliminated entirely.

The new library will be built from the bottom up. Since standard IOStreams is heavily dependent
on locales, the first step will be to provide standard locales for Open Watcom (this can be done
directly in namespace `std` since there is no existing locale code to conflict). Once this is
done the IOStream class hierarchy can be built, starting with `ios_base` and working down the
inheritance graph toward `iostream`.
