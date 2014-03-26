When you create a new repository in https://github.com/IBMStreams/, you are creating a place where you can share source code for IBM InfoSphere Streams with other developers.  To help others find your source code, and find their way around inside it, we suggest some guidelines here for naming and organizing your files and directories.

### some terminology used in these guidelines

These guidelines use a few keywords to mean similar but distinct layers of organization.  To be clear, this is what we mean:

- a github __repository__ is the top level of organization for your source code -- the 'root' for your directories and files.  All of the IBMStreams repositories are listed in its 'table of contents' at https://github.com/IBMStreams/.  When other github developers use  'git' to clone your repository, everything in it will be copied to their machine, and 'git' will keep track of changes between their copy and yours.

- an Eclipse __project__ is a directory containing a particular type of source code that Eclipse can compile and execute.  Most projects contain SPL, C/C++, or Java source code.  A github repository can contain many projects of different types.  When Streams developers download a ZIP package containing your repository to Streams Studio, they can choose which projects are imported.  

- an SPL __toolkit__ is a directory containing source code that the SPL compiler can compile, and the Streams runtime can execute.  An SPL toolkit directory is usually also an Eclipse project directory.  A github repository can contain many SPL toolkits.

### naming your repository

### these top-level files are required

### naming your top-level directories


