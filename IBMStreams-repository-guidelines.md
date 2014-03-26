When you create a new repository in https://github.com/IBMStreams/, you are creating a place where you can share source code for IBM InfoSphere Streams with other developers.  To help others find your source code, and find their way around inside it, we suggest some guidelines here for naming and organizing your files and directories.

### some terminology used in these guidelines

These guidelines use a few keywords to mean similar but distinct layers of organization.  To be clear, this is what we mean:

- a github __repository__ is the top level of organization for your source code -- the 'root' for your directories and files.  
All of the IBMStreams repositories are listed in its 'table of contents' at https://github.com/IBMStreams/.  Some repositories contain a toolkit of SPL functions and operators that Streams developers can use when composing their own applications.  Other repositories contain a complete application that demonstrates how to solve a problem with Streams.
When other github developers clone your repository, everything in it will be copied to their machine, and 'git' will keep track of changes between their copy and yours.

- a Streams Studio __project__ is a directory containing a particular type of source code that Eclipse can compile and execute. Most projects contain SPL, C/C++, or Java source code.  Your github repository can contain many projects of different types, and they should all be top-level directories, located in the 'root'.  When Streams developers download a ZIP package containing your repository and import it into Streams Studio, they can choose which projects are unpacked into their Eclipse workspace.  

- an Streams __toolkit__ is a repository containing source code for a collection of related SPL types, functions, and operators that Streams developers can use when composing their applications.  Your toolkit may also contain small sample applications that illustrate how to its functions and operators can be used.  Your toolkit should contain documentation that describes how to use your functions and operators.   An SPL toolkit directory is also a Streams Studio project directory.  

- a Streams __demo__ is a

### naming your repository

### these top-level files are required

### naming your top-level directories


