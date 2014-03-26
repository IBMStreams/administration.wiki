When you create a new repository in https://github.com/IBMStreams/, you are creating a place where you can share source code for IBM InfoSphere Streams with other developers.  To help others find your source code, and find their way around inside it, we suggest some guidelines here for naming and organizing your files and directories.

_Note: This page is a work in progress.  Comments, criticisms, alternatives, and discussion are all welcome._

### some terminology used in these guidelines

These guidelines use a few keywords to mean similar but distinct layers of organization.  To be clear, this is what we mean:

- an IBMStreams __repository__ is the top level of organization for your source code -- the 'root' for your directories and files.  All of the IBMStreams repositories are listed in its 'table of contents' at https://github.com/IBMStreams/.  Some repositories contain a toolkit of SPL functions and operators that Streams developers can use when composing their own applications.  Other repositories contain a complete application that demonstrates how to solve a problem with Streams.  When other github developers clone your repository, everything in it will be copied to their machine, and github will keep track of changes between their copy and yours.  For example, https://github.com/IBMStreams/xxxxxx and https://github.com/IBMStreams/yyyyyy are IBMStreams repositories.

- a Streams __toolkit__ is a repository containing source code for a collection of related SPL types, functions, operators, and documentation that Streams developers can use when composing their applications.  You should place all of that source code in one SPL project, and place that project in the 'root' of your repository.  Your toolkit may also have projects containing sample applications, test data, or other types of source code.  For example, https://github.com/IBMStreams/xxxxxx is a toolkit repository.

- a Streams __demo__ is a repository containing source code for a complete application that demonstrates how to solve a problem with Streams.  Your demo repository should contain at least one SPL project, and may have many more.  It may also contain other projects containing C/C++ source code, Java source code, documentation, and data needed to complete the demo.  Your demo may depend upon one or more Streams toolkits that users must obtain and install separately.  For example, https://github.com/IBMStreams/yyyyyy is a demo repository.

- an Eclipse __project__ is a directory containing a particular type of source code that Streams Studio can compile and execute. Most projects contain SPL, C/C++, or Java source code.  Your repository can contain many projects of different types.  All of your projects should be located in the top level of your repository, that is, at its 'root'.  When Streams developers download a ZIP package containing your repository into Streams Studio, they can choose which projects are unpacked into their Eclipse workspace. For example, <https://github.com/IBMStreams/yyyyyy/com.ibm.streamsx.zzzzzz> is an SPL project.

- an SPL __namespace__ is a string that uniquely identifies a set of related source code files.  Streams uses namespaces to identify the collection of functions and operators in a toolkit, and the main composite of a demo application.  Streams Studio uses namespaces to name the subdirectories containing source files in SPL projects.  IBMStreams follows the Java convention of hierarchical namespaces.  For example, `com.ibm.streamsx.zzzzzz` is an IBMStreams namespace.

### naming your repository

The name of your repository will appear in the IBMStreams 'table of contents' at https://github.com/IBMStreams/.  It will also be used in the URL for all of the directories and files in your repositories, and in the name of the ZIP package that Streams developers download into Streams Studio.  We suggest that you give your repository a descriptive name that reads the way you will talk about it.  

For example, a toolkit of operators for parsing network packets is in the repository named `StreamsNetworkPacketToolkit` at <https://github.com/IBMStreams/StreamsNetworkPacketToolkit/>. Streams developers can download the toolkit from <https://github.com/IBMStreams/StreamsNetworkPacketToolkit/archive/master.zip>.  

For another example, an application that uses the toolkit to demonstrate network traffic monitoring is in the repository named `StreamsNetworkTrafficDemo` at <https://github.com/IBMStreams/StreamsNetworkTrafficDemo/>. Streams developers can download the demo from <https://github.com/IBMStreams/StreamsNetworkTrafficDemo/archive/master.zip>.



### these top-level files are required

### naming your top-level directories


