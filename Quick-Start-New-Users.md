## Quick Start for New Users

### What is GitHub?
* [Understanding](https://guides.github.com/introduction/flow/)

### Clone the WW3 Repo

<git clone https://github.com/NCEP-EMC/WW3>

### Set things up 

<pre>
cd EMC_ww3_master
# download all the large/binary/netcdf files for regtests & other things:
sh model/bin/ww3_from_ftp.sh  # download all the large/binary/netcdf files for regtests & other things
# set up your model environment: 
./model/bin/w3_setup model -c <comp> -s <switch>
</pre>

### A few Reminders 

* Please do not put any large/binary/netcdf/etc files in the git repo! This makes the git repo large & slow.  We use the ftp site for this. 
* See the "Overview" for instructions on how to sign up for the development group email list & info on the monthly development call (info on this sent through email list not through Vlab). 
* See the wiki tab for more in-depth information on any topic.  Feel free to update/add to the wiki pages.  
* We use the Roadmap to track upcoming versions.
* We use Issues to keep track of bugs and developments.   To create a new issue: https://vlab.ncep.noaa.gov/redmine/projects/emc-ww3/issues/new