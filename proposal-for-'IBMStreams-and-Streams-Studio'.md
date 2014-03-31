If you use Streams Studio to develop your toolkits and applications, you will want to use the Eclipse Git tool (EGit) to share your source code in IBMStreams repositories.  This page offers step-by-step instructions for doing that.

_Note: This page is a work in progress.  Comments, criticisms, additions, and alternatives are all welcome._

***
#### understanding how Git works

Git is a scheme for managing source code that allows developers to collaborate on a software project without any central coordination.  It is described in loving detail by the [Pro Git book](http://git-scm.com/book).  You really should read at least "Chapter 2. The Basics", but if you're in a hurry to get started, here is a very brief summary:

Git keeps all of the source files related to a software project in a **repository**.  Each developer involved in a software project keeps a complete copy of the repository on their own machine.  Initially, you will create a **clone** some existing copy of the repository on your machine. As you work, Git will keep track of every change you make to your copy.  Meanwhile, Git will be keeping track of every change other developers make to their copies of the repository.  If you are working on several different tasks, Git encourages you to keep them in separate **branches** of your copy.  At any time, you can **pull** changes from some other copy of the repository into yours.  And, if you have permission, you can **push** your changes into another copy of the repository.  Or if not, you can request that someone else pull your changes into their copy.  

Git is implemented as a set of commands that can be typed at a Linux prompt, but if you use Streams Studio, you may never type them directly.  The Eclipse Git tool (EGit) provides a perspective and views that will show you the contents of your repository and issue the commands for you.  The exhaustive [EGit User's Guide](https://wiki.eclipse.org/EGit/User_Guide) and [EGit Tutorial](http://www.vogella.com/tutorials/EclipseGit/article.html) will tell you everything there is to know about it.  

The instructions on this page will get you started with Git and EGit, but then you really do need to read the documentation.

*** 
#### understanding what IBMStreams is

IBMStreams is a collection of Git repositories containing toolkits for the IBM [InfoSphere Streams](http://www-01.ibm.com/software/data/infosphere/stream-computing/) product.  They extend its capabilities beyond the [standard toolkit](http://pic.dhe.ibm.com/infocenter/streams/v3r2/topic/com.ibm.swg.im.infosphere.streams.spl-standard-toolkit-reference.doc/doc/splstdtlkt-container.html) and [specialized toolkits](http://pic.dhe.ibm.com/infocenter/streams/v3r2/topic/com.ibm.swg.im.infosphere.streams.spl-language-specification.doc/doc/tlkt-container.html) that are packaged with the product.

The IBMStreams repositories are hosted by [GitHub](https://github.com/), and provided as open source under the [Apache License, version 2.0](http://www.apache.org/licenses/LICENSE-2.0).  They are administered by IBM employees, and are free to all.  We encourage you to use the toolkits in these repositories, collaborate with us on improving them, and contribute your own toolkits to the community of Streams developers.

***
#### create your SSH keys on your machine

You will need a Secure Shell (SSH) public/private key pair to identify yourself to [GitHub](https://github.com/).  If you do not already have them, you should create your SSH keys now before proceeding.  Follow these instructions to [create SSH keys on your machine](http://pic.dhe.ibm.com/infocenter/streams/v3r2/topic/com.ibm.swg.im.infosphere.streams.cfg.doc/doc/ibminfospherestreams-user-configuring-secureshellaccess.html?resultof=%22%73%73%68%22%20) using a Linux command prompt.


***
#### install the Eclipse Git tool (EGit) in Streams Studio


***
#### clone an IBMStreams repository

***
#### develop your Streams toolkit

***