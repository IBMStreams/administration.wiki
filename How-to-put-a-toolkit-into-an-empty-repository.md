This is a page describing how to put an existing toolkit into an empty repository (ie, for your first upload).  If you want to work with a toolkit you downloaded from IBMStreams, go NeedLink.  If you want to start a toolkit from scratch, go to NeedLink.

### First, establish the repository as an eclipse project.
1 Clone the repository into the local file system, either via eclipse or manually.
2 Create a new general project in Streams Studio.  Unselect "use default location", and navigate to your clone.  If you cloned via eclipse, you will the repository in `$HOME/git`. 

### Add your toolkit 
1 Copy your toolkit into the git repository manually.
2 In the git perspective, right click on the repository, and select import existing projects.

### Add the files
Next, you  need to add your files to the git repository.  You can do this by right clicking on team and selecting `add to index`.  Remember to add the `.project` file and other hidden files as well--they are necessary for anyone else who wants import a cloned version of the toolkit. 

### The rest
Now you're ready to go.  If you need further instructions on navigating Egit, go to ...