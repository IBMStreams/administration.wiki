If you use Streams Studio to develop your toolkits and applications, you will want to use the Eclipse Git tool (EGit) to share your source code in IBMStreams repositories.  This page offers step-by-step instructions for doing that.

_Note: This page is a work in progress.  Comments, criticisms, additions, and alternatives are all welcome._

***

#### understanding how Git works

Git is a scheme for managing software that allows many developers to collaborate without any central coordination.  It is described in loving detail by the [Pro Git book](http://git-scm.com/book), and you really should read at least "Chapter 2. The Basics".  If you're in a hurry to get started, here's a summary:

Git keeps all of the source files related to a software project in a **repository**, and each developer involved in a software project keeps a complete copy of the repository on their own machine.  Initially, you will create a **clone** some existing copy of the repository. As you work, Git will keep track of every change you make to your copy.  Meanwhile, Git will be keeping track of every change other developers make to their copies of the repository.  If you are working on several different tasks, Git encourages you to keep them in separate **branches** of your copy.  At any time, you can **pull** changes from some other copy of the repository into yours.  And, if you have permission, you can **push** your changes into another copy of the repository.  Or if not, you can request that someone else pull your changes into their copy.  


You'll find more than you ever wanted to know about the Eclipse EGit tool in the [EGit User's Guide](https://wiki.eclipse.org/EGit/User_Guide) and [EGit Tutorial](http://www.vogella.com/tutorials/EclipseGit/article.html).  For details on 'git' itself, dive into the 

#### install the Eclipse Git tool (EGit) 
