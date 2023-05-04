The Hammurabi Project follows these design principles:

1. **Comprehensive** - The repository aims to include as many legal rules as can be rendered computable. This means rules from a wide variety of jurisdictions and topical areas. 

1. **Declarative** - Legal rules are expressed declaratively, as Python functions. Each rule includes all of the conditions required to establish the conclusion.

1. **Traceable** - It should be clear how each rule aligns with the legal source material it represents. Traceability is established through code comments and rule specification pages in the wiki.

1. **Temporal** - All conclusions are time series objects spanning all of time. This is a necessary ingredient for creating a large-scale system. For most conclusions, the value does not have to be defined for the entire timeline (for example, it could have the value `Stub` for parts of the timeline), but a time series object is still the result.

1. **Thoroughly tested** - Each rule set should have a robust set of unit tests that cover basic scenarios and edge cases.

1. **Reclusive** - Hammurabi is not intended to provide legal information directly to consumers. The expectation is that other applications will use Hammurabi as a knowledge base, providing a user-friendly wrapper around what is effectively middleware. 