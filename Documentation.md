# Documentation

## Building a Slurm-Replay container

Before to be able to build the container, an archive containing Slurm with the appropriate version should be located at the same directory as the Dockerfile (the root directory of the git repo)

One should define a Slurm user and a Slurm version to use, those, being arguments when building the container. 

Example:
```
$ ls
Dockerfile            README.md             configure_slurm.sh    distime               patch  
start_replay.sh       start_slurmdbd.sh     template.script.      LICENSE               TODO.md
daint_depend.txt      extractlog.py         slurm-17.02.9.tar.bz2 start_slurm.sh        submitter
tools

$ docker build -t mmxcscs/slurm-replay:maximem_slurm-17.02.9 \ 
  --build-arg REPLAY_USER=maximem SLURM_VERSION=17.02.9 .
```

Note about the container:
* `sudo` is not enabled inside the container, HPC-aware container technology does not allow to be root inside the container for security reason
* the replay user will be the user that will start the replay, however, on an HPC-aware container technology such user is the user starting the job launching the replay


## Creating a workload from a Slurm database

There are several steps to create a workload of jobs from Slurm:
1. Create a file with job dependencies and utilisation of the `switch` submission option
2. Create a workload from the aforementioned file and a Slurm database
3. Create `/etc/passwd` and `/etc/group` files from the workload



* The list of job dependencies and switch option usage has the following format:
```
jobid|dependency|switch|

6648808|afterany:6648804||
6650372|afterok:6650371||
6650473|afterok:6645906|1|
6650768|afterok:6646046|1|
6650896||1|
```
A python script `extractlog.py` can be used to obtain such information from logs stored by an ElasticSearch service.
The logs should contain the scripts executed by the submitted jobs for all jobs.
Please look into the python script to set it up for your ElasticSearch service.

* To obtain a workload of jobs from a Slurm database one need to use the program `trace_builder_mysql`.
This program will connect to the remote or local database to extract the data (using mysql).
For instance:
```
./trace_builder_mysql -p my_password -u my_user -s '2018-01-01 01:00:00' -e '2018-01-01 01:30:00' \
 -d slurmdbd_prod -h my_db_host -P my_port -c my_cluster -f output.trace -x dependency_switch.txt
```
will connect to `my_db_host` on port `my_port` using the credential `my_user` and `my_password` for the database `slurmdbd_prod`. Data will be extracted for the Slurm cluster `my_cluster` between `2018-01-01 01:00:00` and `2018-01-01 01:30:00` using the job dependencies and switch option provided by the file `dependency_switch.txt`
Output is written in `output.trace`, two extra files are also written: `output.trace_group` and `output.trace_passwd` which are used in the next step to generate `/etc/group` and `/etc/passwd`.

* Generating `/etc/group` and `/etc/passwd`:
To be able to launch jobs, Slurm impersonate the users that had submitted the job.
Therefore, the users should exist inside the container.
To avoid creating thousands of users and groups, we change `/etc/passwd` and `/etc/group` inside the container by mount binding the generated `passwd` and `group` files from the workload.
```
python ./create_group_passwd.py -passwd output.trace_passwd -group output.trace_group -name my_new
```
will generate `my_new_etc_group` and `my_new_etc_passwd`.
This new files will be used when instantiating the container.

Note that job names, users and groups are anonymised to `jobJOBID`, `userUID` and `acctGID` respectively.

## Configuring Slurm inside Slurm-Replay

## Starting a replay experiment