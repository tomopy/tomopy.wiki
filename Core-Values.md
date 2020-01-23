This document contains a description of TomoPy's core values which are listed alphabetically.

## Core Values

### Correctness

While various algorithms may have differing levels of effectiveness, our implementations of these algorithms are true to the claimed algorithmic approach. 

### Documentation

Our documentation provides at least complete descriptions of our algorithms, complete descriptions of their parameters, and citations to peer-reviewed papers that describe the algorithm if applicable. Due to the nature of our domain, providing example code in the documentation may be non-trivial. This is something that should be discussed.

### Modularity

Our code structure is modular to allow features to be avoided, extended, or swapped easily. We keep plaform-specific code separate from reusable code.

### Portability

Platform-specific language features are not used for critical portions of the code. However, they may be used to optionally improve the performance for certain platforms. 

### Speed

Speed is important for us, so we use compiled languages.
