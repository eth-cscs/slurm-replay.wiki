# Documentation

## Building a Slurm-Replay container

Before to be able to build the container, an archive containing Slurm with the appropriate version should be located at the same directory as the Dockerfile (the root directory of the git repo)

One should define a Slurm user and a Slurm version, those, being arguments when building the container. 

Example:
```
$ ls
Dockerfile            README.md             configure_slurm.sh    distime               patch  
start_replay.sh       start_slurmdbd.sh     template.script       LICENSE               TODO.md
daint_depend.txt      extractlog.py         slurm-17.02.9.tar.bz2 start_slurm.sh        submitter
tools

$ docker build -t mmxcscs/slurm-replay:maximem_slurm-17.02.9 \ 
  --build-arg REPLAY_USER=maximem --build-arg SLURM_VERSION=17.02.9 .
```

Note about the container:
* `sudo` is not enabled inside the container, HPC-aware container technology does not allow to be root inside the container for security reason
* the replay user will be the user that will start the replay, however, on an HPC-aware container technology such user is the user starting the job launching the replay

To be able to provide configuration information to Slurm outside of the container, an external directory will be bind mounted inside the container to `/${REPLAY_USER}/data`.
The scripts of Slurm-Replay assume that configuration files are located inside that directory. 
Such directory can also include other data such as the workload.
We refer to this directory as the data directory.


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
python ./create_group_passwd.py -passwd output.trace_passwd \
                                -group output.trace_group -name my_new
```
will generate `my_new_etc_group` and `my_new_etc_passwd`.
This new files will be used when instantiating the container.
If you used a custom Replay User which is not already a user inside the workload, you need to specify it `-replayuser`, to make it available in the container.

Note that job names, users and groups are not anonymised, to do it one will require to change the Slurm database.

## Configuring Slurm and Slurmdb used by Slurm-Replay

The Slurm instance inside Slurm-Replay should have its configuration files outside of the container.
Slurm configuration files are expected to be inside an sub-directory in the data directory named `slurmcfg`, this directory should include: `slurm.conf`, `slurmdbd.conf`, `gres.conf` and `topology.conf`.
The data directory will be mounted inside the container.
When the replay starts it will copy the configuration files and edit them to configure mandatory Slurm options and disable useless ones.
Configuration files are expected to be inside a git repository, git will checkout the proper revision matching the starting date of the workload.

An extra configuration could be made by creating the file `extra_configure_slurm.sh`.
That file should be in the data directory and therefore outside the container.

Once Slurm daemons are running one can execute extra commands by creating the file `extra_command_slurm.sh`.
Like for the previous file, that file should be in the data directory and therefore outside the container.


The Slurm database used by Slurm-Replay will be pre-filled from some data obtained from the production Slurm database.
A dump of the production database should be made using the following command:
```
mysqldump -u <user> -p <password> acct_table acct_coord_table qos_table \
tres_table user_table <cluster>_assoc_table > slurmdb_tbl_slurm-${SLURM_VERSION}.sql
```
The obtained file `slurmdb_tbl_slurm-${SLURM_VERSION}.sql` should be placed in the data directory.

## Starting a replay experiment

* start the container by using:
```
docker run --rm -it -v /my_dir/slurm-replay/data:/replayuser/data \
           --volume /my_dir/slurm-replay/data/new_passwd:/etc/passwd \
           --volume /my_dir/slurm-replay/data/new_group:/etc/group \
           cscs/slurm-replay:replayuser_slurm-17.02.9 /bin/bash
```
where the in that case the replay user is `replayuser`, the data directory that contains the configuration is located at `/my_dir/slurm-replay/data` and the `passwd` and `group` files are `/my_dir/slurm-replay/data/new_passwd` and `/my_dir/slurm-replay/data/new_group`.

Once the container has started you will get a shell inside the container.
To start the replay you need to execute the script `start_replay.sh`:
```
./start_replay.sh -w /replayuser/data/my_workload -r 0.05 -n my_experiment
```
with `my_workload` being the workload located in the data directory, `-r` provides the inverse of the frequency of  the clock used inside the replay (a value of 0.05 means 0.05 replay seconds for 1 second, 20x faster) and `-n` the name of your experiment.

For a step by step example please refer to [here](https://github.com/eth-cscs/slurm-replay/wiki/example)