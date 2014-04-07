This is a page describing how to put an existing toolkit into an empty repository (ie, for your first upload).  If you want to work with a toolkit you downloaded from IBMStreams, go NeedLink.  If you want to start a toolkit from scratch, go to NeedLink.

### First, establish the repository as an eclipse project.
1 Clone the repository into the local file system, either via eclipse or manually.

2 Create a new general project in Streams Studio.  Unselect "use default location", and navigate to your clone.  If you cloned via eclipse, you will the repository in `$HOME/git`. 

![Screenshot of unselecting use default location](https://cloud.githubusercontent.com/assets/5419652/2634316/23f99e18-be79-11e3-9dbb-c604059802c1.jpg)

### Add your toolkit 
1 Copy your toolkit into the git repository manually. 
2 In the git perspective, right click on the repository, and select import existing projects.

![Import projects from Eclipse](https://cloud.githubusercontent.com/assets/5419652/2634295/f9752450-be78-11e3-8852-bf3554f84944.png)

### Add the files
Next, you  need to add your files to the git repository.  You can do this by right clicking on team and selecting `add to index`.  Remember to add the `.project` file and other hidden files as well--they are necessary for anyone else who wants import a cloned version of the toolkit. 

![Adding files to the git repository](https://cloud.githubusercontent.com/assets/5419652/2634292/f53d83f0-be78-11e3-9c47-a02418ffa20f.png)

### Setting up the toolkit for distribution
If the the toolkit uses external libraries, it's best to refer to them via class path variables, so that they don't end up hard-coded in any of the .project files.

To create a classpath variable, in StreamsStudio, go to windows -> Preferences -> Java -> build path-> classpath variables.  

Then, in setting up the toolkit project's class path, you can refer to these variables.  

### The rest
Now you're ready to go.  If you need further instructions on navigating Egit, go to ...