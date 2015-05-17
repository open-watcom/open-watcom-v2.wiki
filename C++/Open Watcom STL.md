
Open Watcom STL
===============

Open Watcom STL (OWSTL) is a fresh implementation of the Standard Template Library. It is not a
port of any other STL implementation nor is it derived from any other implementation. OWSTL was
created specifically for Open Watcom. It takes advantage of Open Watcom's unique features while
specifically working around, if necessary, Open Watcom's limitations and bugs. See the
[Design Philosophy](#DesignPhilosophy) section below for more details about the design criteria
and goals for OWSTL.

This page currently describes the portion of OWSTL that supports the 1998 and 2003 standards.

Currently OWSTL is in an unfinished, immature state. Perhaps 50% of the STL is available,
depending on how one measures it. We believe that with the community's help OWSTL can become a
fully functional and high quality implementation. If you use OWSTL and find problems with it,
don't hesitate to report them in the Open Watcom issue tracker on GitHub.

<a name="DesignPhilosophy"></a>
Design Philosophy
-----------------

One might reasonably ask, "How is OWSTL different from other STL implementations?" In this
section we attempt to answer that question by making explicit the design criteria and goals for
the OWSTL project. The order of the items below is not significant.

+ *Clarity of Presentation*. Writing clear code is, of course, always good. In the case of an
  open source template library, where essentially all of the code is in header files, clarity
  seems especially important. We want OWSTL to invite study, not only to help improve its
  quality, but also to serve as an educational vehicle for novice C++ programmers. Templates
  that are easy to read also improves debugging in cases where you want to step into the library
  code. Several of the other criteria below are derived from the desire to make OWSTL as clear
  as possible.

+ *Specific to Open Watcom*. OWSTL does not attempt to be usable with other compilers -
  including earlier versions of Open Watcom. It was developed for the current version of Open
  Watcom only. This simplifies the implementation considerably because it is not necessary to
  clutter the code with `#ifdef` blocks to selectively work around bugs and quirks in multiple
  compilation systems. This also allows OWSTL to take advantage of Open Watcom specific features
  and extensions in a straight forward way.

+ *Conformance to the C++ Standard*. It is our priority to make OWSTL highly conformant to the
  standard.

+ *Good Support for 16-bit Programming*. Since Open Watcom C/C++ supports several 16-bit
  targets, we want OWSTL to be usable with such targets. This means the library needs to behave
  in a reasonable way even when used in programs with significant memory constraints. This is
  particularly important for a template library where "code bloat" is sometimes a problem.


Special Features
----------------

OWSTL contains a number of special features that we highlight in this section.

### Case Insensitive String Comparisons

After doing `#include <string>` a special instantiation of `std::basic_string` named
`watcom::istring` is available that does all comparisons in a case insensitive manner. For
example:

    #include <string>

    void f( )
    {
      watcom::istring s( "HELLO" );
      if( s == "hello" ) {
        // Matches "HELLO", "Hello", "HeLlO", etc.
      }
      watcom::istring::size_type result = find( s, "ell" );  // Returns 1.
    }

### Simple Local Names

OWSTL is written without the extensive use of underscore characters that one typically finds in
STL implementations. For example, consider OWSTL's version of `for_each`:

    template< class InputIterator, class Function >
    Function for_each( InputIterator first, InputIterator last, Function f )
    {
      while( first != last ) {
        f( *first );
        ++first;
      }
      return( f );
    }

This is to be contrasted with a more common style that looks like

    template< class __InputIterator, class __Function >
    __Function for_each( __InputIterator _first, __InputIterator _last, __Function _f )
    {
      while( _first != _last ) {
        _f( *_first );
        ++_first;
      }
      return( _f );
    }

We feel that the extensive use of underscores obscures the code and makes it difficult to read.
Thus we avoid them.

The underscores are normally used to protect the names from accidental modification due to user
defined macros. Since the preprocessor does not respect the usual C++ scope rules, such macros
might conflict with the simple names used in the first example. To avoid this, other template
libraries use implementation reserved names even for symbols that would otherwise be local.

We believe, however, that the correct way to protect template bodies from molestation by the
preprocessor is to provide the preprocessor with some sort of scope control facility. This has
not yet been done in Open Watcom partly because we are waiting to see if such a facility becomes
standard. In the meantime we take advantage of the fact that OWSTL is new and immature and thus
no existing Open Watcom users are relying on it (no legacy code to worry about). We provide
simple local names for easy comprehension and will deal with preprocessor issues later as they
arise.

Future Directions
-----------------

In this section we provide a rough road map describing the anticipated future work on OWSTL. If
you are interested in contributing to OWSTL you can consider this list as a "to do" list. The
items below are approximately in descending order of priority.

+ Obtain user feedback on the STL components that currently exist. Actively maintain the
  existing components.

+ Finish OWSTL by providing the remaining functionality as required by the C++ 2011 standard.
  This will also require updating the C++ compiler itself since it does not yet support all the
  necessary features for processing a fully standard STL.

+ Write user level documentation to augment the current C++ Library Reference manual.

+ Add extensions of interest to Open Watcom users (for example, near and far allocators, etc).

+ Perform detailed performance evaluations and then optimize the implementation.

+ Implement some sort of scope control facility in the preprocessor so that the simple local
  names used in OWSTL will be safe.

+ Experiment with alternative implementation methods, perhaps allowing the user to select from
  the alternatives at compile time (or run time?).

+ Add the new STL features as required by the upcoming revision of the C++ standard. Build a
  "debugging" version of OWSTL that includes additional run time (or compile time?) checks.
