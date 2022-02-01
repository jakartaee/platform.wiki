The `java`, `javax` and `jakarta` names are trademarked names that have restrictions on their usage. For Jakarta EE, the specification projects produce APIs that utilize the _jakarta.*_ namespace. The APIs produced by a specification project are the only artifacts that should make use of the _jakarta.*_ package namespace. Implementations and TCKs must utilize a non-jakarta namespace. 

## TCK Conventions
Starting with EE10, TCK packages must not make use of the _jakarta.*_ namespace. For EE10 that is the only requirement. A proposed standard package name of _ee.jakarta.tck.[spec]_ can be used safely by Jakarta EE TCK projects. Future versions of EE may impose additional requirements for TCK package naming.

## JakartaEE Maven Versioning Rules
For more details on expected naming conventions used in Maven artifacts, see: https://wiki.eclipse.org/JakartaEE_Maven_Versioning_Rules