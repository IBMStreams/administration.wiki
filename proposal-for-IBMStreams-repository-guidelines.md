When you create a new repository in <https://github.com/IBMStreams>, you are creating a place where you can share source code with other developers to extend IBM InfoSphere Streams.  To help others find your source code, and find their way around inside it, we suggest some guidelines here for naming and organizing your files and directories.

_Note: This page is a work in progress.  Comments, criticisms, additions, and alternatives are all welcome.  Please [contribute to the discussion](../issues/4)._

***

### some terminology used in these guidelines

These guidelines use a few keywords to mean similar but distinct layers of organization.  To be clear, this is what we mean:

- an IBMStreams __repository__ is the top level of organization for your source code -- the 'root' for your directories and files.  All of the IBMStreams repositories are listed in its 'table of contents' at <https://github.com/IBMStreams>.  Some repositories contain a toolkit of SPL functions and operators that Streams developers can use when composing their own applications.  Other repositories contain a complete Streams application that demonstrates how to solve a problem.  When other github developers clone your repository, everything in it will be copied to their machine, and github will keep track of changes between their copy and yours.  For example, [NetworkPacketToolkit](https://github.com/IBMStreams/NetworkPacketToolkit) and [NetworkTrafficDemo](https://github.com/IBMStreams/NetworkTrafficDemo) are IBMStreams repositories.

- a Streams __toolkit__ is a repository containing source code for a collection of related SPL types, functions, operators, and documentation that Streams developers can use when composing their applications.  You should place all of that source code in one SPL project, and place that project in the 'root' of your repository.  Your toolkit may also have projects containing sample applications, test data, or other types of source code.  For example, [NetworkPacketToolkit](https://github.com/IBMStreams/NetworkPacketToolkit) is a toolkit repository.

- a Streams __demo__ is a repository containing source code for a complete application that demonstrates how to solve a problem with Streams.  Your demo repository should contain at least one SPL project, and may have many more.  It may also contain other projects containing C/C++ source code, Java source code, documentation, and data needed to complete the demo.  Your demo may depend upon one or more Streams toolkits that users must obtain and install separately.  For example, [NetworkTrafficDemo](https://github.com/IBMStreams/NetworkTrafficDemo) is a demo repository.

- an Eclipse __project__ is a directory containing a particular type of source code that Streams Studio can compile and execute. Most projects contain SPL, C/C++, or Java source code.  Your repository can contain many projects of different types. When Streams developers download a distribution package containing your repository into Streams Studio, they can choose which projects are unpacked into their Eclipse workspace. For example, [com.ibm.streamsx.networkpacket](https://github.com/IBMStreams/NetworkPacketToolkit/com.ibm.streamsx.networkpacket) is an SPL project.

- an SPL __namespace__ is a string that uniquely identifies a set of related source code files.  Streams uses namespaces to identify the collection of functions and operators in a toolkit, and the main composite of a demo application.  Streams Studio uses namespaces to name the subdirectories containing source files in SPL projects.  You should choose a unique namespace for the toolkit or demo in your repository to ensure that the names of your operators or composites don't conflict with someone else's.  IBMStreams follows the Java convention of hierarchical namespaces, which makes it easy to choose unique namespaces without a central registry.  Within IBMStreams, namespaces (and Java packages) should start with `com.ibm.streamsx.`, for example, `com.ibm.streamsx.networkpacket` and `com.ibm.streamsx.linuxshell` are the namespaces for the Network Packet toolkit and Linux Shell toolkit, respectively.

***

### naming your repository

The name of your repository will appear in the IBMStreams 'table of contents' at <https://github.com/IBMStreams>.  It will be used in the URL for your repository, in the path of its directories and files, and in the distribution package that Streams developers download into Streams Studio.  We suggest that you give your repository a descriptive name that reads the way you will talk about it.  

For example, a toolkit of operators for parsing network packets is in the repository named `NetworkPacketToolkit`.  The toolkit's home page is at <https://github.com/IBMStreams/NetworkPacketToolkit>. Streams developers can download the toolkit's distribution package from <https://github.com/IBMStreams/NetworkPacketToolkit/archive/master.zip>.  

For another example, an application that uses the toolkit to demonstrate network traffic monitoring is in the repository named `NetworkTrafficDemo`.  Its home page is  <https://github.com/IBMStreams/NetworkTrafficDemo>, and Streams developers can download its package from <https://github.com/IBMStreams/NetworkTrafficDemo/archive/master.zip>.

***

### these top-level files are required

When the IBMStreams administrators create a new repository for you, it will be empty except for these files  at its top level, that is, in its 'root' directory:

- The __LICENSE.md__ file states that the contents of your repository can be distributed and used under the terms of the Apache License, version 2.0, and it contains a link to the full text of the license.  You should not alter this file, and you should copy it into each SPL project you add to your repository.

- The __README.md__ file should describe what your repository contains, how it is organized, and what dependencies it has.  This file will be displayed on the repository's home page.  Initially, it will contain only some skeletal text.  You should replace that with details other Streams developers will need to use your repository.  You can use 'markdown' to format the file's contents for display.

- the __.gitignore__ file specifies files and directories that should not be uploaded to IBMStreams when you synchronize your repository, that is, when you push your changes back to IBMStreams.  Initially, it will exclude temporary files and directories commonly associated with Streams development.  If your work yields other temporary files that should not be uploaded to IBMStreams, you should add their names here.

You will want to immediately 'clone' your new repository, that is, make a copy of it on the machine where you will develop your toolkit or demo application.  You can use the [Eclipse Git tool (EGit)](https://wiki.eclipse.org/EGit/User_Guide) to do this from within Streams Studio.  There are instructions for adding EGit to Streams Studio on ... _another page in this wiki that I haven't written yet_ ...

As an example, lets assume that the IBMStreams administrators have created a new repository for you named `MyNewToolkit`.  You can see your new repository's home page at <https://github.com/ejpring/MyNewToolkit>.  Note that the README.md file is prominently displayed there.  

To clone your new repository into Streams Studio, first copy its 'clone URL' by clicking this button on your repository's home page:

![image](https://cloud.githubusercontent.com/assets/4257805/2550190/7f6fc692-b680-11e3-9239-24f2d6db7213.png)

Then clone your repository into Streams Studio by clicking this button in the 'Git Repositories' view of Eclipse:

![image](https://cloud.githubusercontent.com/assets/4257805/2550201/90e656b6-b680-11e3-90b6-51a6a0ed283b.png)

After cloning your repository into Streams Studio, you will see the required files in the 'Git Repositories' view of Eclipse, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2550214/a56f5ac4-b680-11e3-9168-ac45b6060b6a.png)

This would be a good time to edit your README.md file and replace its contents with a description of what your repository will contain.  If you are not familiar with 'markdown', [skim the basics](https://help.github.com/articles/markdown-basics) first.  If you are, [review the dialect](https://help.github.com/articles/github-flavored-markdown) used here.

***

### naming directories and files in toolkit repositories

Your repository should have at least one directory in its 'root' that is an SPL project.  For toolkit repositories, we suggest that you put all of your types, functions, and operators in one SPL project, and use your namespace as your project's name. 

Continuing our example, lets assume that you want to create a new operator named `MyNewOperator`, and you have chosen the namespace `com.ibm.streamsx.mynew` for your work.  In that case, we suggest that you begin by creating an SPL project named `com.ibm.streamsx.mynew`.  After creating your namespace and operator, your project should contain these files and subdirectories:

- the `com.ibm.streamsx.mynew` directory itself, which will contain the SPL project for your toolkit's types, functions, operators, documentation, and sample applications.

- the `com.ibm.streamsx.mynew/.project` file, created automatically by Eclipse, which identifies the directory as an Eclipse project containing SPL source code.

- the `com.ibm.streamsx.mynew/info.xml` file, created automatically by Streams Studio, which identifies the SPL types, functions, and operators in your toolkit.

- the `com.ibm.streamsx.mynew/LICENSE.md`, a copy of the `LICENSE` file from the 'root' directory of your repository.  You should copy the license file into each project you create.  It will then be imported into your users' workspaces, along with your source code,.

- the `com.ibm.streamsx.mynew/com.ibm.streamsx.mynew` subdirectory, created automatically by Streams Studio when you create the namespace `com.ibm.streamsx.mynew`, which will contain the source code for your toolkit's types, functions, and operators.

- the `com.ibm.streamsx.mynew/com.ibm.streamsx.mynew/MyNewOperator` subdirectory, created automatically by Streams Studio when you create the `MyNewOperator` operator, which will contain the source code for the operator.

- the `com.ibm.streamsx.mynew/com.ibm.streamsx.mynew/MyNewOperator/MyNewOperator.xml` file, created automatically by Streams Studio when you create the `MyNewOperator` operator, which describes the operator's input and output ports, parameters, window options, and library dependencies.

- the `com.ibm.streamsx.mynew/doc` subdirectory, which we suggest you create manually for your toolkit's documentation. SPLDOC (spl-make-doc command) can be used to create documentation for your toolkit from comments in the source, similar to Javadoc for Java code.

You will see these files and directories (and many more) in the 'Project Explorer' view of Eclipse, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2550778/f7cbda8a-b686-11e3-8a25-cf750cc12f81.png)

(Please note that our example is not complete.  Your SPL project will contain lots of other subdirectories and files.)

To add your new project to the repository, right-click it in the 'Project Explorer' view, select 'Team > Share Project...', like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2552868/d3a0a10a-b69e-11e3-9281-2d9ac5b5e1fa.png)

Then, in the 'Configure Git Repository' dialog, select your repository in the 'Repository' field, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2551416/77998198-b68e-11e3-909d-473e7bffb703.png)

When you click 'Finish' in this dialog, Eclipse will move your project's files from your Eclipse workspace directory (the 'Current Location' in the dialog) to your cloned repository directory (the 'Target Location' in the dialog).  You won't notice this move in the 'Project Explorer' view, but you will when you look at your directories with a Linux file explorer such as Nautilus.

Now develop your new operator.  As you add more files and directories to your SPL project, they will be stored in the cloned repository's directory on your machine. Eclipse will add small 'question marks' to their icons in the 'Project Explorer' view to remind you that they have not yet been committed your cloned repository, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2553279/8fa44876-b6a3-11e3-85e5-a1c3f58fdcea.png)

You can commit your new directories and files to your cloned repository by clicking 'Team > Commit...' on their pop-up menus in the 'Project Explorer' view, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2555521/a31fd312-b6c0-11e3-9267-98ddd242bbb4.png)

As you develop your operator, Eclipse will remind you of uncommitted changes by adding 'greater than' symbols to their icons, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2556246/ec38ecce-b6ce-11e3-87a4-5fafe48334f3.png)

Eventually, you will want to push the changes you have committed to the cloned repository on your machine back up to IBMStreams.  You can do this by clicking 'Team > Push to Upstream' on the pop-up menu in the 'Project Explorer' view, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2556166/8b99e6f4-b6cc-11e3-853b-02ec1885a33c.png)

Later, when you are collaborating with other developers, you can pull their changes from IBMStreams down into the cloned repository on your machine by clicking 'Team > Pull from Upstream' on the pop-up menu in the 'Project Explorer' view, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2556183/2e0de53e-b6cd-11e3-8139-fdd7850d4371.png)

You'll find more than you ever wanted to know about the Eclipse EGit tool in the [EGit User's Guide](https://wiki.eclipse.org/EGit/User_Guide) and [EGit Tutorial](http://www.vogella.com/tutorials/EclipseGit/article.html).  For details on 'git' itself, dive into the [Pro Git book](http://git-scm.com/book).

***

### sample applications

As you develop your new operator, you will undoubtedly also develop some small SPL applications for your own testing.  Those test applications will be helpful to other developers who will use your operator.  We encourage you to include them in your repository as sample applications.

We suggest that you create additional SPL projects for your sample applications, separate from the project that contains your new operator.  When SPL developers download your toolkit into their workspaces, Eclipse will allow them to choose which projects projects to import, and which to skip.

Continuing our previous example, let's assume that you have developed a sample application in an SPL project named `MyNewOperatorSample` in the namespace `com.ibm.streamsx.mynew.sample`.  When you add this project to your repository, enter 'samples' in the 'Path within repository' field of the 'Configure Git Repository' dialog, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2556854/196fe210-b6e3-11e3-94a4-ac94940c135a.png)

When you click 'Finish' on this dialog, Eclipse will move the directory containing your test project into the 'samples' directory of your repository's 'root'.  As with your toolkit project, you won't notice this change in the 'Project Explorer' view, but you will see it in the 'Git Repositories' view, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2556863/1ccfb006-b6e4-11e3-986a-b0ffd4deb6c9.png)

***

#### a word about version numbers 

Each SPL project has a version number composed of three digits, which the Streams compiler uses to ensure that all of the dependencies of an application are compatible.  Streams Studio displays version numbers in brackets after each project's name in the 'Project Explorer' view, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2556920/a0293966-b6e6-11e3-857a-bc37537ea5c6.png)

You can set the version number of your toolkit by selecting 'Edit Toolkit Information...' from its pop-up menu in the 'Project Explorer' view and changing the 'Toolkit version' field, like this:

![image](https://cloud.githubusercontent.com/assets/4257805/2556917/83242af6-b6e6-11e3-85d4-4bf33db51ea2.png)  

_Discussion for versioning is in [Issue 5](https://github.com/IBMStreams/toolkits/issues/5)._

The version number is set to `1.0.0` automatically when you create a new SPL project.  We suggest that you follow this convention when assigning the digits of your toolkit's version number:

- increment the first digit of the version number when you make changes that are incompatible with the previous version, and will break applications that depend upon your code.  For example, if you change the name or namespace of your operator, or add a required parameter to an operator, or delete a deprecated function, then your users will need to change their applications when they upgrade to your new version.  A change in the first digit is a cue that this version may require some rework on their part.

- increment the second digit whenever you add new capabilities that are compatible with previous versions.  For example, if you add a new function or operator to your toolkit, or add an optional parameter to an old operator with a default value that does not change the operator's behavior, then your users will not need to change their applications when they upgrade to your new version, but they may want to, to take advantage of its new capabilities.  A change in the second digit is a cue to review its documentation.

- increment the third digit whenever you make changes that don't require any attention from your users.  For example, if you fix a bug in a function, or improve the performance of an operator, then your users can upgrade to your new version without revising their code or reviewing your documentation.

Sample applications are in their own toolkit (as is any SPL application) and thus have version numbers that are independent of the main toolkit. Their version should follow the same policy.
**Question**: 

_Since toolkits can be taken and used at any point in time, without a release, should there be a autogenerated mechanism or a policy like odd numbers imply in development, even numbers release versions. See the versioning proposal page._

_Personally, I like the convention Eclipse uses of appending the build date to version numbers.  I imagine this would be straight-forward to implement in the Streams compiler, but then there would be a lot of changes needed in Streams Studio and the documentation. -- Ed_

*** 

#### demo repositories

_to be done_ ..............

***