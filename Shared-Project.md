# Shared Project

**source: <http://developer.xamarin.com/guides/cross-platform/application_fundamentals/shared_projects/>**
***
####Definition
Shared projects let you write common code that is referenced by a number of different application projects. The code is compiled as part of each referencing project and can include compiler directives to help incorporate platform-specific functionality into the shared code base.

Unlike most other project types a shared project does not have any output (in DLL form), instead the code is compiled into each project that references it. Conceptually the entire contents of the Shared Project is "copied into" each referencing project and compiled as though it was a part of them. The code in a Shared Project can contain compiler directives that will enable or disable sections of code depending on which application project is using the code.

A Shared Project does not get compiled on its own, it exists purely as a grouping of source code files that can be included in other projects. When referenced by another project, the code is effectively compiled as part of that project. Shared Projects cannot reference any other project type (including other Shared Projects).