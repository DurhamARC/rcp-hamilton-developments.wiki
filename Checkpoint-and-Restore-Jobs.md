If a program needs to run for longer than the queue will allow, one option is to use
a technique called checkpoint and restore. This is where a job saves its progress
shortly before it runs out of time, exits, and then a subsequent job restarts the
calculation from where it left off. This process can be repeated until the program
completes and means it is not limited to what it can achieve in 3 days (in the shared
queue) or 7 days (in the long queue).

The best checkpoint and restore is one built into the program you are running, and
many popular applications have this capability - however, not all do.

Hamilton has an experimental feature called *Checkpoint and Restore jobs*, where it
attempts to automatically save and restart a job when it reaches the queue limit,
without the application knowing about it.

As this is an experimental feature, we currently limit to specific people. If you
would like join the people testing it, please let us know.

How to use:

* To submit a Checkpoint and Restore job (the `chmod` command is only needed the
  first time):
  ```
  module load chkpt
  chmod u+x my_job_script.sh
  sbatch $CHKPT_HOME/chkpt_job ./my_job_script.sh
  ```

  By default, the job will run for up to 3 days, but will be checkpointed and
  requeued 1 hour before it is due to end. Other limitations, such as the
  number of CPU cores and memory available to the job, are the same as they
  usually are for non-checkpoint and restart jobs.

  **Important**: the files in use by the job when it is checkpointed need to
  be in `/nobackup`, otherwise checkpointing will fail (see Limitations, below).
  This includes job output files.
  The job script should `cd` to somewhere in /nobackup to avoid running in
  your home directory.

  **Important**: the contents of any `#SBATCH` lines in your job script will be ignored,
  and so need to be provided as a flag to sbatch. For example, if your job
  script included the line `#SBATCH -c 8` to request 8 CPUs, you would need to
  submit using:
  ```
  sbatch -c 8 $CHKPT_HOME/chkpt_job ./my_job_script.sh
  ```

* Changes to output files:

  A new file, `chkpt-<jobid>.out` will contain the output from your job script.
  The usual `slurm-<jobid>.out` file will contain the checkpoint/restore messages
  for the job, which we will find useful if you ask us to help you with a job
  that is not checkpointing or restarting.


Further usage details:

* Testing checkpoint and restart

  When using a new application with checkpoint and restart, we recommend testing
  it. While your job is running, execute this command:
  ```
  chkptproblems <jobid>
  ```

  If it reports a list of programs (under the "COMMAND" column) and files they have
  open (under the "NAME" column),
  then these files are stored in a location that will prevent your job from
  being successfully checkpointed. Please modify your job that it only uses files
  stored on /nobackup.

  Once your job only uses files on /nobackup, submit it again and force a checkpoint
  and restart to test:
  ```
  scancel --signal=USR1 --batch <jobid>
  ```

* To cancel a Checkpoint and Restore job completely:
  ```
  scancel <jobid>
  ```

* Retrieving details about a Checkpoint and Restore job

  When a checkpointed job restarts, its keeps its old jobid. As the `sacct`
  command only shows you the most recent run by default, the `-D` ("duplicates")
  flag needs to be used to see the entire execution of the job. For example, the
  following command shows some useful information:
  ```
  sacct -j <jobid> -o jobid,state,totalcpu,cputime,reqmem,maxrss --units=G -D
  ```

* Restarting a previous Checkpoint and Restore job

  Jobs run a maximum of 10 times by default, although this can be increased
  using the `-r <maxruns>` flag to `chkpt_job`. If you find that a checkpoint and
  restore job has stopped restarting because this limit has been reached, it can
  be restarted using:
  ```
  module load chkpt
  sbatch <sbatch_options> $CHKPT_HOME/chkpt_job -c <chkptid>
  ```

  Where `<sbatch_options>` are the flags you originally supplied to sbatch, and
  `<chkptid>` is the id of the checkpoint to resume (it takes the form of
  `<jobid>__<runid>`, where runid is incremented each time the job is restarted).

  Available checkpoint ids can be listed using the command:
  ```
  ls /nobackup/chkpt/$USER
  ```

Limitations:

* The job cannot use multiple compute nodes or slurm tasks, e.g. MPI applications.

* Files used by the job cannot be held in your home directory and should be copied
  to /nobackup first. Some advice for some common cases:

  * R libraries. If you have installed some R libraries, you can migrate
    your R library storage location to /nobackup, such that it can still be
    used by R, with:
    ```
    migrate-to-nobackup ~/R
    ```

    WARNING - your R library directory will no longer be backed up.

  * Python libraries. If you have installed some Python libraries using `pip`,
    you can migrate your pip library storage location to /nobackup, such that
    it can still be used by python, with:
    ```
    migrate-to-nobackup ~/.local/lib/python*
    ```

    WARNING - your Pip Python library directory will nolonger be backed up.

  We provide a tool to help identify any open files in your home directory.
  If you run a test job, the command `chkptproblems <JOBID>` run on a login
  node will report on any open files that are situated in your home directory.

* A job can only restore from a checkpoint if its open files are in the
  same state as at the time of the checkpoint, e.g. if a program modifies
  an output file after a checkpoint and then fails, it won't restart.

* All files used by the job must be available from all compute nodes - so
  the node local storage should not be used. Because of this, the TMPDIR
  environment variable is automatically set to `/nobackup/$USER/tmp` for
  checkpoint and restore jobs, so they will use this for temporary files.

  We provide a tool to help identify any open files on node local storage.
  If you run a test job, the command `chkptproblems <JOBID>` run on a login
  node will report on any open files that are situated on a compute node.

  A future development may allow you to stage data in/out of a job so that you
  can take advantage of the local disk space on a compute node. Please let
  us know if this is important to you.

* Old checkpoints will be automatically deleted if unused for 30 days.

