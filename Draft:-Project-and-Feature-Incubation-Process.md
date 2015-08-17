IBM Streams Projects will have the following process for project and feature incubation.

There are two types of projects:
* Incubation Project - projects that are new and working towards graduating to production project. 
* Production Project - projects that have matured and ready for production environment.

<h2>Incubation Project</h2>
When a new project is first created, the project will be in incubation phase.  During incubation phase, committers are free to decide when new features are to be integrated into the main branch.  

<h3>Feature Integration in Incubation Project</h3>
During the incubation phase, the project need to be able to revolve and change rapidly.  During this phase, committers are free to deliver features to the main branch as needed.

<h2>Production Project</h2>
A production project is a project that has matured enough where it is ready for production environments.  A production project must meet the following criteria:
* Project must have at least one official and stable release
* Project must be properly documented
* Project must have samples and instructions to help clients get started easily
* Project must be officially tested (functional, stress, performance tests, etc.)
* Project must have instructions on how to get started with development and contributing to project
* Project must have an official website that contains information and documentation of the project (e.g. github.io pages)
* Project must have at least one active committer - where committer actively work on new features and/or provide support to defects in the project.

<h3> Feature Integration in Production Project </h3>
Feature integration into the master branch will be more tightly controlled compared to incubation project.  This ensures that the production project will remain stable, and does not break existing production clients.

In each of the production project, committers may set up an incubation branch where major features will be developed.  Committers are free to deliver changes to the incubation branch as they see fit.  To allow others to try out the features and also to gather feedback, pre-release builds can be made available from the incubation branch.
**[I assume there can be multiple branches for feature incubation, rather than a single one "the incubation branch", maybe just call them feature branches.]**

Major Feature will be integrated from the incubation branch to master branch when it is stable.  To integrate major feature into the master branch, a committer will open an issue in the project and initiate an integration vote. Project committers will vote on the integration.  If there is sufficient number of +1 votes, then the feature can be integrated into the main branch.  Otherwise, committers should work together to resolve any concerns or issues with the feature.

Minor features or bug fixes can be made directly to the main branch without the approval process. 

<h2>From Incubation Project to Production Project </h2>
To graduate from incubation to production project, project committers will:
* Open an issue in the IBM Streams Administration Repository 
* In the issue, describe how the project has met the Production Project criteria
* Managing Committee members will review the proposal and vote
* If there are enough +1 votes, then the project can graduate to become production project.

<h2>Tagging Projects</h2>
For each project, we will add a tag on the project page to identify if the project is in incubation or production phase.