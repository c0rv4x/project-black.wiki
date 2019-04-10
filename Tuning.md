## Parallel tasks inside worker

You can tune the amount of parallel tasks for each worker.

This is generally defined in a base class here https://github.com/c0rvax/black/blob/master/black/workers/common/async_worker.py#L19

Note how `AmassWorker` is initialized here https://github.com/c0rvax/black/blob/master/black/workers/amass/amass_worker.py#L13