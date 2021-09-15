# C99 Compliance

C99 compatibility is an undocumented feature, since the implementation is not complete. Use the -za99 switch to turn on the C99 extensions that are implemented (see below).

When and if other C99 features will be added depends purely on how much effort contributors want to invest. Some features are fairly esoteric and there appears to be little or no demand for them (eg. complex math). The features most likely to be implemented are the ones that add new functionality that cannot be achieved through other means (eg. hex floating-point constants).

| Feature | Support | Notes |
| ---------------------------------- | ----- | -------------------------------------------------------------------------------- |
| restricted character set support via digraphs and <iso646.h> (originally specified in AMD1) | - | digraphs not fully :> is used as OW operator |
| wide character library support in <wchar.h> and <wctype.h> (originally specified in AMD1) | yes |  |
| restricted pointers | yes |  |
| more precise aliasing rules via effective type | - |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
