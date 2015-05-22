
C++ Library Status
==================

The list below, organized by header file, gives more details about how much of the C++ library
is currently available and what parts remain to be implemented (relative to the 1998 standard).
It also contains a few implementation notes that may be of interest to some users. Although
incomplete, this list is intended to eventually be a reference for OWCPPLIB users as well as a
TODO list for potential contributors.

None of the IOStreams header files are listed here. Open Watcom currently uses an "old-style"
IOStreams library that has been moved into namespace `std`. One consequence of this is that I/O
operators for STL components (notably `std::string`) have not yet been implemented. It is our
intention to modernize the IOStreams library in a future release but we consider that to be a
distinct project somewhat separate from the rest of the OWCPPLIB effort.

### `<algorithm>`

The following algorithms, shown in alphabetical order, are missing from `algorithm` and are
currently unimplemented. All other algorithms as specified by the 1998 standard should be
present.

    equal_range( Forward, Forward, const T& )
    equal_range( Forward, Forward, const T&, Compare )
    includes( Input1, Input1, Input2, Input )
    includes( Input1, Input1, Input2, Input2, Compare )
    inplace_merge( Bidirectional, Bidirectional, Bidirectional )
    inplace_merge( Bidirectional, Bidirectional, Bidirectional, Compare )
    lower_bound( Forward, Forward, const T& )
    lower_bound( Forward, Forward, const T&, Compare )
    merge( Input1, Input1, Input2, Input2, Output result )
    merge( Input1, Input1, Input2, Input2, Output result, Compare )
    nth_element( RandomAccess, RandomAccess, RandomAccess )
    nth_element( RandomAccess, RandomAccess, RandomAccess, Compare )
    partial_sort( RandomAccess, RandomAccess, RandomAccess )
    partial_sort( RandomAccess, RandomAccess, RandomAccess, Compare )
    partial_sort_copy( Input, Input, RandomAccess, RandomAccess )
    partial_sort_copy( Input, Input, RandomAccess, RandomAccess, Compare )
    partition( Bidirectional, Bidirectional, Predicate )
    rotate( Forward, Forward, Forward )
    rotate_copy( Forward, Forward, Forward, Output )
    set_difference( Input1, Input1, Input2, Input2, Output )
    set_difference( Input1, Input1, Input2, Input2, Output, Compare )
    set_intersection( Input1, Input1, Input2, Input2, Output )
    set_intersection( Input1, Input1, Input2, Input2, Output, Compare )
    set_symmetric_difference( Input1, Input1, Input2, Input2, Output )
    set_symmetric_difference( Input1, Input1, Input2, Input2, Output, Compare )
    set_union( Input1, Input1, Input2, Input2, Output )
    set_union( Input1, Input1, Input2, Input2, Output, Compare )
    stable_partition( Bidirectional, Bidirectional, Predicate )
    stable_sort( RandomAccess, RandomAccess )
    stable_sort( RandomAccess, RandomAccess, Compare )
    upper_bound( Forward, Forward, const T& )
    upper_bound( Forward, Forward, const T& , Compare )

The OWCPPLIB implementation of `unique` does not follow the precise letter of the 1998 standard.
This is common since the standard is defective in this regard. See
["Unique effects unclear when predicate not an equivalence relation"](http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#202)
in the WG21 library defects list. The Open Watcom library follows the proposed resolution in the
defect report. For maximum portability avoid using unique with a non-equivalence relation.

The OWCPPLIB's implementation of `sort` uses a QuickSort with a median-of-three pivioting
scheme. It is recursive and thus uses O(log(N)) stack space (in the average case).

### `<array>`

Not implemented.

### `<atomic>`

Not implemented.

### `<bitset>`

Mostly complete.

### `<chrono>`

Not implemented.

### `<codecvt>`

Not implemented.

### `<complex>`

Mostly complete. No I/O operators for `std::complex` have been implemented but essentially all
of the operations exist. This code needs to be reviewed by someone well versed in numerical
methods.

### `<condition_variable>`

Not implemented.

### `<deque>`

Partially complete. Enough functionality exists to be useful but many member functions are
missing. Version 1.8 contains an updated implementaion that guarantees references will not be
invalidated when inserting at front and back, as required by the standard. The following methods
are missing:

    deque(InputIterator, InputIterator, const Allocator&)
    operator=(const deque&)
    template assign(InputIterator, InputIterator)
    assign(size_type, const T& )
    insert(iterator, const T&)
    insert(iterator, size_type, const T&)
    template insert (iterator, InputIterator, InputIterator)
    erase(iterator, iterator)
    swap(deque&)
    clear()

### `<exception>`

Mostly complete.

### `<forward_list>`

Mostly complete.

### `<fstream>`

The old-style IOStreams library is in namespace `std`.

### `<functional>`

Complete.

### `<future>`

Not implemented.

### `<initializer_list>`

Not implemented.

### `<iomanip>`

The old-style IOStreams library is in namespace `std`.

### `<ios>`

The old-style IOStreams library is in namespace `std`.

### `<iosfwd>`

The old-style IOStreams library is in namespace `std`.

### `<iostream>`

The old-style IOStreams library is in namespace `std`.

### `<istream>`

The old-style IOStreams library is in namespace `std`.

### `<iterator>`

Mostly complete. The only significant missing components are the stream iterators. These will be
added once the new IOStreams library is sufficiently mature.

### `<limits>`

Mostly complete. Support for `numeric_limits` on the floating point types is marginal and not
complete. The current implementation of limits is based on the macros in the C header limits.h.
Including limits will cause limits.h to also be included, bringing the macros it defines into
view. This may not be desirable. However, this approach also means that corrections to limits.h
are automatically applied to limits as well.

### `<list>`

Partially complete. Enough functionality exists to be useful. The following methods are missing:

    template <InputIterator> ctor
    size_type max_size() const
    void resize(size_type, T = T())
    const_reference front() const;
    const_reference back() const;
    void remove_if( Predicate )
    void unique()
    void unique( BinaryPredicate )
    void merge( list& , Compare )

### `<locale>`

Not implemented.

### `<map>`

Partially complete. Enough functionality exists to be useful. The following methods are missing:

    template<InputIterator> ctor
    reverse_iterator
    const_reverse_iterator		
    rend() and rend() const		
    rbegin() and rbegin() const		
    max_size()		
    erase( iterator first, iterator last )		
    swap		
    key_comp()		
    value_comp()		
    find( key_type ) const		
    count()		
    equal_range( key_type ) and equal_range( key_type ) const		

### `<memory>`

Mostly complete. Note that (among other things) `std::auto_ptr` is not 100% compliant with the
standard, although it should be close enough for some applications. The C++ 2011 smart pointer
templates are partially complete. In particular, `std::unique_ptr` is not yet implemented.

### `<mutex>`

Not implemented.

### `<new>`

Mostly complete.

### `<numeric>`

Complete.

### `<ostream>`

The old-style IOStreams library is in namespace `std`.

### `<queue>`

Complete.

### `<random>`

Partially complete.

### `<ratio>`

Not implemented.

### `<regex>`

Not implemented.

### `<set>`

Partially complete. Enough functionality exists to be useful.

### `<sstream>`

The old-style IOStreams library is in namespace `std`.

### `<stack>`

Complete.

### `<stdexcept>`

Mostly complete.

### `<streambuf>`

The old-style IOStreams library is in namespace `std`.

### `<string>`

Mostly complete. Although there are no I/O operators, all other member functions and string
operations are available. OWCPPLIB's `std::string` implementation is not a copy-on-write
implementation. The OWCPPLIB developer's documentation (part of the source distribution) discuss
the reasons for this in more detail.

String objects always have a capacity that is a power of two in size. When the capacity is
increased (for example after a `push_back` that fills the current buffer) the size of the
internal buffer is doubled. The smallest capacity used is eight.

OWCPPLIB's `std::string` do not bother to null terminate their internal buffers. When `c_str` is
called, a null character is appended to the buffer at that time. At all times there will be
space for a null character. Thus, `c_str` never causes a reallocation and never throws an
exception.

### `<strstram>`

The old-style IOStreams library is in namespace `std`.

### `<system_error>`

Not implemented.

### `<thread>`

Not implemented.

### `<tuple>`

Not implemented.

### `<typeindex>`

Not implemented.

### `<typeinfo>`

Partially complete. Some features require compiler enhancements.

### `<type_traits>`

Partially complete. Some features require compiler enhancements.

### `<unordered_map>`

Not implemented.

### `<unordered_set>`

Not implemented.

### `<utility>`

Complete.

### `<valarray>`

Not implemented.

### `<vector>`

Partially complete. Enough functionality exists to be useful. Some member functions are known to
not yet be exception safe.
