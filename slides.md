---
marp: true
class:
  - lead
  - invert
---

# Trying Out Checked C And Towards Better Diagnostic Messages For Bounds Proof Failure

Yahui Sun

Mentor: Katherine Kjeer

---

## Background

Buffer overrun is the #1 source of security vulnerabilities.

Large number of CVEs

---

## Checked C: C With Bounds Safety

An extension to C.

Focus on spatial safety.

---

## Checked C features

ptr
array_ptr
nt_array_ptr

---

## My Internship Projects

- [5 weeks] Evaluation of Checked C compiler in a real-world application, musl.
- [6 weeks] Improve compiler error messages (make the compiler smarter)
  - Blame the assignment within a nested expression.
  - Explain why it is impossible to prove the declared bounds.

---

## Goal 1: Evaluation of Checked C in real-world applications

We pick musl, an implementation of the C standard library for Linux.

Azure Sphere business motivation?

I focused on converting the network library in musl (Why network?).

---

## Code Conversion Report

In ~5 weeks,

- Modified 54 files, converted 50 functions.
- **+729/-286** diff across 7 peer-reviewed PRs.
- ~1300 LOC under checked scope.
- Added comments for non-trivial translation.
- Tested on libc-test (1 added test).

---

### Code Conversion Report

| header         | \#functions converted/total | \#structs |
| :------------- | ----------: | --------: |
| sys/socket.h   |       18/18 |         3 |
| arpa/nameser.h |         9/9 |         2 |
| resolv.h       |         8/8 |         1 |
| netdb.h        |        9/20 |         1 |
| arpa/inet.h    |         6/9 |         0 |
| errno.h        |         1/1 |         0 |
| ifaddrs.h      |           0 |         1 |
| **Total**      |          50 |         8 |

---

## Findings

- 5 issues filed against the compiler.
  - 1 crash due to failed assertion, now fixed.
  - 1 undefined behavior not covered in current Checked C spec.
  - 2 bug reports with minimized reproduction tests.
  - 1 proposal for runtime error diagnostic messages.
- 3 bug reports filed for UMD's porting tool.

---

## Challenges

1. musl is _very_ poorly documented (mostly written by one developer).
1. Limited coverage of existing tests (libc-test).
1. Restrictive type system of Checked C. (Use variables in declared bounds with caution!)
1. Distinguishing `nt_array_ptr` v.s. `array_ptr`.

---

## Lesson 1: Leverage Checked C Type System

- On assignments, bounds cast, and passing arguments, source bounds must be wide enough.
- Check access pattern to determine the bounds of an array pointer.

<!-- ## Challenge 2: Lack of Tests

- libc-test has limited coverage.

Added 1 test for `dn_comp`. -->

---

## Lesson 2: Work Bottom-up

Start with _leaf functions_ (functions that do not call other functions),
then propagate the type information to the callers.

---

## Lesson 3: Heuristics

<!-- - Use standard libc documentation online.
  - Implementation not documented. -->
Guess pointer types and bounds using common code patterns, variable names, hints from comments, etc.
  - pointers not used in arithmetic => normal ptr
  - `f(char *buf, size_t len)` => `f(char *buf : count(len), size_t len)`
  - sweeping an array in a loop => array_ptr with the range swept as bounds


---

## Lesson 4: Use Variables in Declared Bounds with Caution

Modifying a variable used in the declared bounds may invalidate the declared bounds.

### Solution:

Use a temporary variable to avoid changing the original variable.

---

## Goal 2: Improve Compiler Diagnostic Messages

Important for developer experience.

---

## Part I: Target a Single Assignment within a Nested CFG Statement

In a bounds checking error message, highlight the target assignment embedded in a top-level CFG.

```
void f(array_ptr<int> p : count(len)) {
    other = 0, len = len * 2;
               ^~~~~~~~~~~~~
    ...
}
```

The assignment to `len` causes inferred bounds for 'p' to be unknown.

---

## Before v.s. After

**Before**: highlight the whole statement.

```
error: inferred bounds for 'p' are unknown after statement
  other = 0, len = len * 2;
  ^~~~~~~~~~~~~~~~~~~~~~~~~
```

**After**: blame the target assignment and print 'assignment' instead of 'statement':

```
error: inferred bounds for 'p' are unknown after assignment
  other = 0, len = len * 2;
             ^~~~~~~~~~~~~
```

---

# Demo

---

## Part II: Explain Bounds Proof Failure Caused by Free Variables

Explain to the programmer why the input code violates the Checked C type system.

- Programmer wants to understand why his code is rejected, and how to fix it.
- Better user-experience for C programmers.

---

## Part II: Explain Bounds Proof Failure Caused by Free Variables

Specifically, explain bounds proof failures that result because
- the inferred bounds of an expression `e` uses a variable `x`
- and there is no relational information between `x` and any variable used in the declared bounds of `e`.

---

## Part II: Explain Bounds Proof Failure Caused by Free Variables

Specifically, explain bounds proof failures that result because
- the inferred bounds of an expression `e` uses a variable `x`
- and there is no relational information between `x` and any variable used in the declared bounds of `e`.

#### Extends to free variables in declared bounds

---

## Part II: Explain Bounds Proof Failure Caused by Free Variables

Specifically, explain bounds proof failures that result because
- the inferred bounds of an expression `e` uses a variable `x`
- and there is no relational information between `x` and any variable used in the declared bounds of `e`.

#### Extends to free variables in declared bounds
#### Distinguish lower and upper bounds

---

## Why Declared Bounds for 'p' Cannot Be Proved?

```
warning: cannot prove declared bounds for 'p' are valid after statement
    array_ptr<int> p : count(2) = q;
    ~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~
note: (expanded) declared bounds are 'bounds(p, p + 2)'
note: (expanded) inferred bounds are 'bounds(q, q + a)'
```

The warning is not very helpful to the developer.

---

## What Programmers Want

```
error: it is not possible to prove that the inferred bounds of 'p' imply the declared bounds of 'p' after initialization
    array_ptr<int> p : count(2) = q;
    ~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~
note: the inferred upper bounds use the value of the variable 'a', and there is no relational information between 'a' and any of the variables used by the declared upper bounds
note: (expanded) declared bounds are 'bounds(p, p + 2)'
note: (expanded) inferred bounds are 'bounds(q, q + a)'
```

---

## What Programmers Want

```
error: it is not possible to prove that the inferred bounds of 'p' imply the declared bounds of 'p' after initialization
    array_ptr<int> p : count(2) = q;
    ~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~
note: the inferred upper bounds use the value of the variable 'a', and there is no relational information between 'a' and any of the variables used by the declared upper bounds
note: (expanded) declared bounds are 'bounds(p, p + 2)'
note: (expanded) inferred bounds are 'bounds(q, q + a)'
```

More informative, actionable!

<!--
## Free Variables

Chiefly speaking, a variable V that appears in the inferred bounds is _free_ if the compiler knows nothing about the relation between V and any variable used by the declared bounds.

---

## Free Variables

- Also applies to the declared bounds w.r.t. the inferred bounds.
- Position of V matters. Look at one component (lower or upper) of declared/inferred bounds at a time. -->

---

# Demo

---

# Future work

- Suggest potential fix for bounds proof failure, e.g. using bounds cast.
- Generalize free variables to *lvalue expressions*.
    - `(p, p + s->a)` equals `(p, p + t->a)`?
    - requires systematic pointer (alias) analysis.
- Diagnostic messages for failed runtime bounds check.


---

# Thank You!
