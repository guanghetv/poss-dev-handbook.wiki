Control project version with [Sequence-based identifiers scheme](https://en.wikipedia.org/wiki/Software_versioning#Sequence-based_identifiers). Use git tag and the version of package.json to record the version.

major.minor.patch

> Semantic Versioning[1] is a formal convention for specifying compatibility using a three-part version number: major version; minor version; and patch. The patch number is incremented for minor changes and bug fixes which do not change the software's application programming interface (API). The minor version is incremented for releases which add new, but backward-compatible, API features, and the major version is incremented for API changes which are not backward-compatible. For example, software which relies on version 2.1.5 of an API is compatible with version 2.2.3, but not necessarily with 3.2.4.

--From [Wikipedia](https://en.wikipedia.org/wiki/Software_versioning#Sequence-based_identifiers)

## How

Use '[npm version](https://docs.npmjs.com/cli/version)' command to control version.
