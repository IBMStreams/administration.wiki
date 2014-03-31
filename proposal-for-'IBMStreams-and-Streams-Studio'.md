If you use Streams Studio to develop your toolkits and applications, you will want to use the Eclipse Git tool (EGit) to share your source code in IBMStreams repositories.  This page offers step-by-step instructions for doing that.

_Note: This page is a work in progress.  Comments, criticisms, additions, and alternatives are all welcome._

***
#### understanding how Git works

Git is a scheme for managing software that allows many developers to collaborate without any central coordination.  It is described in loving detail by the [Pro Git book](http://git-scm.com/book).  You really should read at least "Chapter 2. The Basics", but if you're in a hurry to get started, here is a very summary:

Git keeps all of the source files related to a software project in a **repository**.  Each developer involved in a software project keeps a complete copy of the repository on their own machine.  Initially, you will create a **clone** some existing copy of the repository on your machine. As you work, Git will keep track of every change you make to your copy.  Meanwhile, Git will be keeping track of every change other developers make to their copies of the repository.  If you are working on several different tasks, Git encourages you to keep them in separate **branches** of your copy.  At any time, you can **pull** changes from some other copy of the repository into yours.  And, if you have permission, you can **push** your changes into another copy of the repository.  Or if not, you can request that someone else pull your changes into their copy.  

Git is implemented as a set of commands that can be typed at a Linux prompt, but if you use Streams Studio, you may never type them directly.  The Eclipse Git tool (EGit) provides a perspective and views that will show you the contents of your repository and issue the commands for you.  The exhaustive [EGit User's Guide](https://wiki.eclipse.org/EGit/User_Guide) and [EGit Tutorial](http://www.vogella.com/tutorials/EclipseGit/article.html) will tell you everything there is to know about it,..............

*** 
#### understanding what IBMStreams repositories are



***
#### create your SSH keys



***
#### install the Eclipse Git tool (EGit) 


***
#### clone an IBMStreams repository

***
#### develop your Streams toolkit

***