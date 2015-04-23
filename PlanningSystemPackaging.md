# Requirements

1. The capability to buld system packages: in the first instance RPMs, but not limited.
1. Enforced consistency between system package and conda package when installed.
1. System package metadata shall be sourced from conda recipes.
1. Run time user customisation of the system package metadata will be available.
1. Dependency resolution, enabling the construction of multiple system packages based on conda dependencies.

# Discussion

There is a Conda mailing list thread for discussion of this work:
https://groups.google.com/a/continuum.io/forum/#!topic/conda/KD6lc2JzZo0

# User Interface design

# Customisation and Templating

### Customisations

1. Installation location
1. Package name prefix

# Constraints

1. A system package is uniquely identified by its name, version and release.  Once a system package is built and accessible, it should not be rebuilt, as the new one is indistinguishable from the old from the perspective of a package manager.
1. Care is required that installation location and package name prefix and maintained together by the user.