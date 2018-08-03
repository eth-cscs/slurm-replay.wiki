Here is an example of a step by step process to run a Slurm-Replay experiment.

# Some parameters:
- Cluster name is `daint`
- replay user is `replayuser`
- Slurm version is `17.02.9`
- data directory is `../data`

# Prepare the workload 
  * obtain the list of dependency and switch
```
$ python ./extractlog.py > daint_jobdependency.txt
```
  * create the workload
```
$ submitter/./trace_builder_mysql \
              -p XXX -u YYY -s '2018-01-01 01:00:00' \
              -e '2018-01-01 01:30:00' -d slurmZZZ \
              -h AAA.BBB.com -P 1234 -c daint -x daint_jobdependency.txt \
              -f daint.20180101T010000_20170101T013000.trace 
```
  * create the `passwd` and `group` file
```
$ python ./create_group_passwd.py \
           -passwd daint.20180101T010000_20170101T013000.trace_passwd \
           -group daint.20180101T010000_20170101T013000.trace_group \
           -n daint.20180101T010000_20170101T013000
```
 * copy the relevant files to the data directory
```
$ mv daint.20180101T010000_20170101T013000.trace ../data
$ mv daint.20180101T010000_20170101T013000_etc_passwd ../data
$ mv daint.20180101T010000_20170101T013000_etc_group ../data
```

# Prepare Slurm configuration

* generate a dump of the database production
```
mysqldump -u XXX -p -P 1234 -h AAA.BBB.com slurmZZZ \
  acct_table acct_coord_table qos_table tres_table \
  user_table daint_assoc_table > slurmdb_tbl_slurm-17.02.9.sql
```
* clone you repo containing the Slurm configuration in the data directory
```
$ git clone https://XXXX ../data/slurmcfg
$ ls -1 ../data/slurmcfg/*.conf
slurmcfg/gres.conf
slurmcfg/slurm.conf
slurmcfg/slurmdbd.conf
slurmcfg/topology.conf
```
 * copy the relevant files to the data directory
```
$ mv slurmdb_tbl_slurm-17.02.9.sql ../data
```
 * create an extra configuration and command-to-execute scripts if it is required
```
$ echo '#sed -i -e \
     "/TopologyParam[[:space:]]*=/ s/TopologyParam[[:space:]]*=.*/TopologyParam=TopoOptional/" etc/slurm.conf' \
      > ../data/extra_configure_slurm.sh && chmod +x ../data/extra_configure_slurm.sh
$ echo '# scontrol update partition=large maxnodes=7000 minnodes=500' \
      > ../data/extra_command_slurm.sh && chmod +x ../data/extra_command_slurm.sh
```

# Check that the data repository contains everything

The data repo should look like:
```
$ ls -1 ../data
daint.20180101T010000_20170101T013000.trace
daint.20180101T010000_20170101T013000_etc_group
daint.20180101T010000_20170101T013000_etc_passwd
extra_command_slurm.sh
extra_configure_slurm.sh
slurmcfg
slurmdb_tbl_slurm-17.02.9.sql
```

# Build and start the container
* copy the Slurm archive to the root of the git repo (where the file Dockerfile is)
```
$ wget https://download.schedmd.com/slurm/slurm-17.02.9.tar.bz2
```
* build the container and provide a tag, here `mmxcscs/slurm-replay:replayuser_slurm-17.02.9`
```
docker build -t mmxcscs/slurm-replay:replayuser_slurm-17.02.9 \
             --build-arg SLURM_VERSION=17.02.9 .
```
* start the container using Docker, provide mounting point for the data directory, `passed` and `group` file
```
docker run --rm -it --volume /mydir/data:/replayuser/data \
           --volume /mydir/data/daint.20180101T010000_20170101T013000_etc_passwd:/etc/passwd \
           --volume /mydir/data/daint.20180101T010000_20170101T013000_etc_group:/etc/group \
           mmxcscs/slurm-replay:replayuser_slurm-17.02.9
```
* start the container using Shifter, some directories require to be temporary writable
```
shifter run --writable-volatile=/replayuser/slurmR/log \
            --writable-volatile=/replayuser/slurmR/etc \
            --writable-volatile=/replayuser/var \
            --writable-volatile=/replayuser/var/lib \
            --writable-volatile=/replayuser/run \
            --writable-volatile=/replayuser/run/mysqld \
            --writable-volatile=/replayuser/tmp \
            --writable-volatile=/replayuser/slurm-replay/submitter \
            --mount=source=/mydir/data/daint.20180101T010000_20170101T013000_etc_passwd,destination=/etc/passwd,type=bind \
            --mount=source=/mydir/data/daint.20180101T010000_20170101T013000_etc_group,destination=/etc/group,type=bind \
            --mount=source=/mydir/data,destination=/replayuser/data,type=bind \
            mmxcscs/slurm-replay:replayuser_slurm-17.02.9 /bin/bash
```

# Start an experiment (from inside the container)
* initiate one experiment named SR1 with a frequency 20 times faster than the real clock
```
./start_slurm.sh -w ..data/daint.20180101T010000_20170101T013000.trace \
                 -r 0.05
                 -n SR1
```
* output is:
```
Preset=1 - Preset jobs (priority=1, hostlist=0, reservation=1, node_controller=1)
current date: Fri Aug  3 17:25:56 CEST 2018
Set time to 2017-12-31 23:55:00
Slurm configuration from git:
HEAD is now at XXX YYY ZZZ
Starting mysql... done.
Starting slurmdbd... done.
Populating database... done.
Starting slurmctld and slurmd... done.
Slurm is configured and ready:

PARTITION AVAIL  TIMELIMIT   NODES(A/I/O/T)  NODELIST
XXX YYY ZZZZ
Start submitter and node controller... Submitter using no special option ...done.
Replay tentative ending time is Fri Aug  3 18:39:39 CEST 2018
Clock: njobs=583 start='2017-12-31 23:55:00', end='2018-01-02 00:01:25', duration=86785[s], rate=0.05000[s] for 1 replayed second
```

when the run is over you get this extra output:
```
```

* the result is written in a workload file

* use custom program to extract data and metrics of the workload