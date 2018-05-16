HySDS provides capabilities to automatically manage, and continuously integrate the jobs that are in the system. In order to do that, it separates job and interface. The `job-spec` is used to specify a job type and the `hysds-io` is used to specify a job type's interface of input/output parameters. HySDS utilizes docker to encapsulate job types and execute them on workers.

## Job Specification (job-spec.json.*)
The `job-spec` contains the job specific information and points to the container specification that can run this job. There can be many job specifications to a single container specification.

The job specification is a JSON field and requires several metadata fields in order for the job to be used in the HySDS system.

### Job Metadata
| key | constraint | type | value | example |
| --- | --------- | ---- | ----- | ------- |
| `command` | required | string | executable path inside container | _/home/ops/verdi/ops/hello_world/run_hello_world.sh_ |
| `params` | required | array | list of parameter objects required to run this job | |
| `imported_worker_files` | optional | object | mapping of host file/directory into container | |


