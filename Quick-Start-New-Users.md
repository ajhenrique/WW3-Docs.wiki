## Quick Start for New Users

### [What is GitHub?](https://guides.github.com/introduction/flow/)

### [[What is WW3|About WW3]]

Given you know what WW3 and GitHub are (hint: check the two links above), this guide assumes the best way to get started is to get your hands dirty and learn on the job. 

Before you do that, note that the WW3 package has two parts that need to be combined so all runs smoothly: the GitHub repo itself, and a binary data file bundle that needs to be obtained from our ftp site. So first clone the WW3 repo, and then download additional binary files from our ftp site.

### Clone the WW3 Repo

`git clone https://github.com/NCEP-EMC/WW3`

### Download large/binary/netcdf files for regtests & other things: 

`cd WW3`

`sh model/bin/ww3_from_ftp.sh`

### Set up your model environment
`./model/bin/w3_setup model -c <comp> -s <switch>`

### A few Reminders 

* Please do not put any large/binary/netcdf/etc files in the git repo! This makes the git repo large & slow.  We use the ftp site for this. 
* See the "Overview" for instructions on how to sign up for the development group email list & info on the monthly development call (info on this sent through email list not through Vlab). 
* See the wiki tab for more in-depth information on any topic.  Feel free to update/add to the wiki pages.  
* We use the Roadmap to track upcoming versions.
* We use Issues to keep track of bugs and developments.   To create a new issue: