## Contents

1. <a href="#overview">Overview</a>
1. <a href="#cross-platform">Barriers to Cross-Platform Support</a> 
1. <a href="#building">Building other projects </a> 
1. <a href="#source_analysis">Source Analysis</a>
1. <a href="#instrumenting">Instrumenting code</a>
1. <a href="#tracing">Process tracing </a>
1. <a href="#reporting">Generating Reports</a>


<a name="overview"/>

## Overview

This section aims to layout some of the structure of Tarpaulin and provide a technical reference for the technologies underpinning it. In each specific section check the end for a list of files the section covers.

When Tarpaulin runs, the basic sequence of events is as follows (assuming the user is collecting coverage):

1. Build the tests for the project to cover with any user supplied options
2. Take the list of test binaries and for each one:
    - Run source analysis on the project identifying lines that can't be covered or will be absent from debug info but can be covered
    - Load the object file and parse to find lines that can be instrumented
    - Return a list of these lines and their addresses to populate with coverage stats
    - Fork the process, have the child run the test and the parent instrument it
    - The parent now steps through the code like a debugger logging coverage stats
3. Merge all the coverage statistics to get unified stats for the project 
4. Generate any reports and save or send them

We can split tarpaulin into a few function areas as a result
1. Interactions with the Rust build system (compiler, linker, Cargo)
2. Source code analysis: what lines are uncoverable (`#[derive(..)]`, what lines will be missed (unused templates)
3. Finding lines to instrument - understanding what's in the DWARF tables or x86_64 assembly
4. Tracing the process - ptrace in Linux, other tools for other operating systems
5. Coverage reports - codecov.io, coveralls.io, Cobertura.xml, HTML, other useful formats 
6. General usability/code quality

As well as these areas involving the implementation of Tarpaulin, work also has to be done in testing and documentation to ensure correctness and make Tarpaulin easy to use.

<a name="cross-platform"/> 

## Barriers to Cross-Platform Support

With only Linux support currently available there's obviously demand for support for other operating systems. The easiest to add support for is probably BSDs but thought should be given to Windows. To add support for another OS the following issues would have to be addressed.

1. Loading the test binaries and getting the debug information
1. Launching and tracing the test binaries (ptrace and the windows equivalent)
1. Disabling any OS level security features like ASLR that could prevent tracing

Tarpaulin also currently only supports x64 systems to AMD and Intel 64 bit processors. This is due to needing processor specific opcodes to add breakpoints and processor registers - the program counter. However, this in theory wouldn't be a large amount of work. But ptrace support can vary wildly between different operating systems and architectures.

<a name="building"/>

## Building Other Projects 

Tarpaulin uses Cargo as a library to manage the build systems of other projects and allow uses to configure what packages or features are included when they run coverage.

<a name="source_analysis"/>

## Source Analysis

Most coverage tools are designed to work with C which lacks a lot of abstractions that higher level languages have. This can cause language constructs which aren't actually executable code to be mistakenly included as misses and result in other code being omitted from results. Also multiple addresses may map to the same expression, and with some code where the expression is split over multiple lines you don't want that expression appearing more than once in the statistics. Below are some examples which Tarpaulin filters out, for more comprehensive examples look to the tests in the `source_analysis` module.

### Code That Shouldn't be Included

Derive macros, the generated code is mapped to the derive statement partially although the executable lines exist outside the project source causing it to be flagged as a missed line.

```Rust
#[derive(Debug}]
struct SomeStruct;
```

### Code That Should be Included

Unused meta-programming code doesn't generate any assembly so isn't included in the debug tables. This means unused traits and templated functions need to be included in the statistics via source analysis. Also, unused inline functions don't generate assembly or debug information.

```Rust
fn foo<T>(t: T) {
    // Some code
}
```

Relevant files:
* src/source_analysis.rs

<a name="instrumenting"/>

## Instrumenting Code

Tarpaulin currently only works on Linux where the tests are ELF files and debug information is kept in the DWARF (Debugging With Attributed Record Formats) format. Parsing the DWARF tables is done via [Gimli](https://github.com/gimli-rs/gimli) with [Object](https://github.com/gimli-rs/object) used to load the ELF file.

> Object is cross-platform with Linux, Mac and Windows support. Gimli would have to be replaced with an alternative for Windows, however it should work on Apple operating systems. 

Relevant files:
* src/test_loader.rs

<a name="tracing"/>

## Process Tracing 

TODO

Relevant files:
* src/breakpoint.rs
* src/ptrace_control.rs
* src/statemachine.rs
* src/traces.rs
* src/personality.rs

<a name="reporting"/>

## Generating Reports 

TODO