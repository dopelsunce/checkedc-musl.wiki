This page describes my experience in converting the network subdirectory in musl from C to Checked C. I spent about 5 weeks on the code conversion project, after ramping up on Checked C.

__Summary.__ In total, I modified 54 C source and header files in the network module, and converted 50 fuctions and 8 structs.

The changes are made across 7 Github peer-reviewed pull requests.
The actual lines of diff are __+729/-286__ (including comments & blank lines). The number of LOC under the checked scope is about 1300 (excluding headers), while more functions that are partially converted do not use the checked scope.

## Changes breakdown

In these 54 files, 7 are standard libc header files in the `include` folder, and the rest are in `src/network` (43 converted out of 79), `src/include` (3), and `src/internal` (1).

The number of functions/structs converted for each musl header is shown below.

| header         | \#functions | \#structs |
| :------------- | ----------: | --------: |
| sys/socket.h   |          18 |         3 |
| arpa/nameser.h |           9 |         2 |
| resolv.h       |           8 |         1 |
| netdb.h        |           9 |         1 |
| arpa/inet.h    |           5 |         0 |
| errno.h        |           1 |         0 |
| ifaddrs.h      |           0 |         1 |
| **Total**      |          50 |         8 |

I also added one test for function `dn_comp` in the checkedc-libc-test repo.

## What remains to be converted

43 files (estimated to contain over 2k LOC) in network folder are converted, which account for the majority of network code (~3.5k LOC). Although there are 79 files in the network folder, many of them are internal header files or are very short and do not need to be converted. Those that remain to be converted are mainly related to `netdb.h`, `net/*` and `netinet/*`.

Functions/structs in the following headers are not converted at all:
- `netinet/*`
- `arpa/ftp.h` `arpa/telnet.h` `arpa/tftp.h`
- `net/*`
- `netpacket/packet.h`

Functions/structs in the following headers are not all converted:
- `netdb.h`
- `ifaddrs.h`

## Challenges and lessons learned

During code conversion I encountered the following challenges.

### Poorly commented and documented code

musl is poorly commented so I spent extra time understanding the code in order to assign correct bounds and checked pointer types to pointers.

Here are some of my strategies for addressing poorly commented code:
- Most commonly used libc functions have documentation on the internet, though the implementation details are left out.
- Variable names and function parameter patterns are hints for assigning bounds. For example, `f(char *buf, size_t len)` is a common pattern for passing a buffer of size `len`.
- To assign appropriet bounds for array_ptr, we look at its usage. It needs to comply to the type systems: (1) on assignments, the size cannot be smaller than the source size; (2) on passing arguments, the size cannot be smaller than the parameter size; (3) when dereferenced, e.g. accessed in a loop, we deduce its length using loop invariants, or other clues.
- String processing functions that take a null-terminated pointer without its size information may be impossible to convert to safe Checked C. We can (1) explicitly pass the size information by adding extra parameters, (2) rely on the compiler's automatic bounds widening for specific cases, (3) use unsafe bounds cast if we can assume its size, or (4) leave these functions unconverted.

### Lack of tests for libc

There is no unit tests that specifically target musl. The most relavent test suit we can find is libc-test, which mostly targets libc APIs and has limited coverage for musl functionns.
During conversion I added one test for function `dn_comp` to the checkedc-libc-test repo.

### Using Nt_array_ptrs

Deciding when to use Nt_array_ptr v.s. array_ptr can be hard. Furthermore, sometimes we need to convert one array poiter type to the other. Here are my lessons.
1. Consider code semantics. Struct members and function parameters that point to a string can typically use nt_array_ptr.
1. nt_array_ptr is a sub-type of array_ptr. Where an array_ptr is sufficient, an nt_array_ptr usually works. (`nt_array_ptr<T> a : count(n)` can be converted to `array_ptr<T> a : count(n+1)`. Notice the differences in their sizes.) However, array_ptr cannot be safely converted to nt_array_ptr.
1. When the length of a `char *` pointer is not known, we typically use Nt_array_ptr  with the default 0 prefix length. We then rely on the bounds widening analysis in the compiler, or use (unsafe) bounds cast to widen its bounds.

### Pay attention to bounds context

The compiler now checks the validity of the declared bounds on assignments and passing arguments. The bounds of a variable that are valid at initialization may be invalidated by subsequent assignmets, and thus rejected by the compiler. Such compiler errors can be fixed by introducing temporary variables so the original variables in the declared bounds are not directly modified. (See [PR#9](https://github.com/microsoft/checkedc-musl/pull/9), [PR#12](https://github.com/microsoft/checkedc-musl/pull/12))


