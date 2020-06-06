# Comparison with other code coverage tools
This page will aim to cover some common questions about the advantages/disadvantages of tarpaulin against other coverage tools. This page is very much a work in progress.

## kcov
Tarpaulin and kcov are both breakpoint based coverage tools, kcov has been around significantly longer and therefore has more resources on using it and more work on making coverage accurate. However, like a lot of coverage tools it's language agnostic and this gives tarpaulin some advantages when dealing with Rust code.

Kcov benefits
* Support for Apple and BSDs
* More resources on using it online
* Some form of embedded coverage support via patchelf

Tarpaulin benefits
* Analyses rust source code to remove false statistics i.e. `#[derive(..)]` lines
* Identifies generic code and will include it in results if it's never instantiated (kcov can't because the generic would have to be filled in with a type to appear in end compiled result)
* Easier coverage reporting of doc tests
* One step install (as opposed to 2 step install)
