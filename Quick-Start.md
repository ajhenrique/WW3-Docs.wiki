## Quick Start

There are three essential things you need to know to get started as a WW3 developer:
* This is the most obvious one: [[what is WW3|About WW3]].
* That our development portal is [GitHub?](https://guides.github.com/introduction/flow/)
* And that we are adopting GitFlow as the framework for WW3 Code Management, 
  * But... [[What is GitFlow?|WW3 Gitflow]].

Given you know what WW3, GitHub and GitFlow are, this crash-course-style guide assumes the very best way to get started is to get your hands dirty and learn on the job. 

Before you do that, note that the WW3 package has **two parts** that need to be combined so all runs smoothly: the GitHub repo itself, and a binary data file bundle that needs to be obtained from our ftp site. To do that follow the steps below.

### Step 1 _Clone the WW3 Repo_

`git clone https://github.com/NCEP-EMC/WW3`

### Step 2 _Download and expand large/binary/netcdf files_

`cd WW3`

`sh model/bin/ww3_from_ftp.sh`

### Step 3 _Set up your model environment_
`./model/bin/w3_setup model -c <comp> -s <switch>`

### Good Getting-Started Ideas 

* Once you become familiar with the code and are ready to become a developer, read the [[Developer Guide]]
* If you decide to start adding stuff to the WW3 repo before reading the [[Developer Guide]] (NOT recommended), we are assuming that you are committing to the following rules shared by our development community
  * We shall not put any large/binary/netcdf/etc files in the git repo! This makes the git repo large & slow.  We use the ftp site for this (let us know if you need to add large/binary files as part of your contribution),
  * See the "Overview" for instructions on how to sign up for the development group email list & info on the monthly development call (info on this sent through email list not through GitHub). 
  * See the wiki tab for more in-depth information on any topic. Feel free to update/add to the wiki pages.  
  * We use the Roadmap to track upcoming versions.
  * Use [Issues](https://github.com/ajhenrique/WW3/issues) to keep track of bugs and developments.