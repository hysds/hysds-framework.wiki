# Frequently Asked Questions

## hysds_cluster_setup
Note that the example output below may apply to the other HySDS instance types (`metrics`, `grq`, `factotum`, and `ci`).
### Warnings
- Shutdown of the `supervisord` daemon failed because it wasn't running in the first place:
   ```
   [172.31.4.210] Executing task 'mozartd_stop'
   [172.31.4.210] run: kill -TERM `cat mozart/run/supervisord.pid`
   [172.31.4.210] out: cat: mozart/run/supervisord.pid: No such file or directory
   [172.31.4.210] out: kill: usage: kill [-s sigspec | -n signum | -sigspec] pid | jobspec ... or kill -l [sigspec]
   [172.31.4.210] out: 


   Warning: run() received nonzero return code 1 while executing 'kill -TERM `cat mozart/run/supervisord.pid`'!


   Done.
   ```
   Okay to ignore if you're sure `supervisord` wasn't running, e.g. running a `restart_mozart.sh` after you called a `stop_mozart.sh`.
### Fatal errors
- `/data/work` needs to be created with read/write permissions and ownership of the ops account:
   ```
   [172.31.4.210] Executing task 'ln_sf'
   [172.31.4.210] run: ln -sf ~/mozart/log log
   [172.31.4.210] out: /bin/bash: line 0: cd: /data/work: No such file or directory
   [172.31.4.210] out: 


   Fatal error: run() received nonzero return code 1 while executing!

   Requested: ln -sf ~/mozart/log log
   Executed: /bin/bash -l -c "cd /data/work && ln -sf ~/mozart/log log"

   Aborting.
   run() received nonzero return code 1 while executing!

   Requested: ln -sf ~/mozart/log log
   Executed: /bin/bash -l -c "cd /data/work && ln -sf ~/mozart/log log"

   Done.
   ```

## supervisord