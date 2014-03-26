When you create a new repository in https://github.com/IBMStreams/, you are creating a place where you can share source code for IBM InfoSphere Streams with other developers.  To help others find your source code, and find their way around inside it, we suggest some guidelines here for naming and organizing your files and directories.

_Note: This page is a work in progress.  Comments, criticisms, alternatives, and discussion are all welcome._

### some terminology used in these guidelines

These guidelines use a few keywords to mean similar but distinct layers of organization.  To be clear, this is what we mean:

- a github __repository__ is the top level of organization for your source code -- the 'root' for your directories and files.  All of the IBMStreams repositories are listed in its 'table of contents' at https://github.com/IBMStreams/.  Some repositories contain a toolkit of SPL functions and operators that Streams developers can use when composing their own applications.  Other repositories contain a complete application that demonstrates how to solve a problem with Streams.  When other github developers clone your repository, everything in it will be copied to their machine, and github will keep track of changes between their copy and yours.

- an Eclipse __project__ is a directory containing a particular type of source code that Streams Studio can compile and execute. Most projects contain SPL, C/C++, or Java source code.  Your repository can contain many projects of different types.  All of your projects should be located in the top level of your repository, that is, at its 'root'.  When Streams developers download a ZIP package containing your repository into Streams Studio, they can choose which projects are unpacked into their Eclipse workspace.  

- a Streams __toolkit__ is a repository containing source code for a collection of related SPL types, functions, operators, and documentation that Streams developers can use when composing their applications.  You should place all of that source code in one SPL project, and place that project in the 'root' of your repository.  Your toolkit repository may also have projects containing sample applications, test data, or other types of source code.

- a Streams __demo__ is a repository containing source code for a complete application that demonstrates how to solve a problem with Streams.  Your demo repository should contain at least one SPL project, and may have many more.  It may also contain other projects containing C/C++ source code, Java source code, documentation, and data needed to complete the demo.  Your demo may depend upon one or more Streams toolkits that users must obtain and install separately.  


### naming your repository

### these top-level files are required

### naming your top-level directories


