HySDS provides capabilities to automatically manage, and continuously integrate the jobs that are in the system. In order to do that, it separates job and interface. The `job-spec` is used to specify a job type and the `hysds-io` is used to specify a job type's interface of input/output parameters. HySDS utilizes docker to encapsulate job types and execute them on workers.

## Job Specification (job-spec.json.*)
The `job-spec` contains the job specific information and points to the container specification that can run this job. There can be many job specifications to a single container specification.

The job specification is a JSON field and requires several metadata fields in order for the job to be used in the HySDS system.

### JSON Parameters
| key | constraint | type | description |
| --- | ---------- | ---- | ----------- |
| `command` | required | string | executable path inside container |
| `params` | required | array | list of parameter objects required to run this job |
| `imported_worker_files` | optional | object | mapping of host file/directory into container |
| `dependency_images` | optional | array | list of dependency image objects |
| `recommended-queues` | optional | array | list of recommended queues |
| `disk_usage` | optional | string | minimum free disk usage required to run job specified as "\\d+(GB\|MB\|KB)", e.g. "100GB", "20MB", "10KB" |
| `soft_time_limit` | optional | int | soft execution time limit in seconds; worker will send a catchable exception to task to allow for cleanup before being killed |
| `time_limit` | optional | int | hard execution time limit in seconds; worker will send an uncatchable exception to the task and will force terminate it |
| `pre` | optional | array | list of strings specifying pre-processor functions to run; behavior depends on `disable_pre_builtins` |
| `disable_pre_builtins` | optional | boolean | if set to true, default builtin pre-processors (currently [`hysds.utils.localize_urls`]) are disabled and would need to be specified in `pre` to run; if not specified or set to false, list of pre-processors specified by `pre` is appended after the default builtins |
| `post` | optional | array | list of strings specifying post-processor functions to run; behavior depends on `disable_post_builtins` |
| `disable_post_builtins` | optional | boolean | if set to true, default builtin post-processors (currently [`hysds.utils.publish_datasets`]) are disabled and would need to be specified in `post` to run; if not specified or set to false, list of post-processors specified by `post` is appended after the default builtins |

### Syntax
```
{
  "command": "string",
  "recommended-queues": [ "string" ],
  "disk_usage":"\d+(GB|MB|KB)",
  "imported_worker_files": {
    "string": "string",
    "string": [ "string" ],
    "string": [ "string", "ro" | "rw" ]
  },
  "dependency_images": [
    { 
      "container_image_name": "string",
      "container_image_url": "string",
      "container_mappings": {
        "string": "string",
        "string": [ "string" ],
        "string": [ "string", "ro" | "rw" ]
      }
    }
  ],
  "soft_time_limit": int,
  "time_limit": int,
  "disable_pre_builtins": true | false,
  "pre": [ "string" ],
  "disable_post_builtins": true | false,
  "post": [ "string" ],
  "params": [
    { 
      "name": "string",
      "destination": "positional" | "localize" | "context"
    }
  ]
}
```
