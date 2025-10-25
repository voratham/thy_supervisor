# ThySupervisor

**This is project for proof of concept supervisor**

## How to run

```sh

{:ok , sup_pid} = ThySupervisor.start_link([])

{:ok , child_pid} = ThySupervisor.start_child(sup_pid , {ThyWorker, :start_link, []})

Process.info(sup_pid , :links)

self

Process.exit(child_pid , :crash) # in case if we down child_pid it should restart and create spawn new one
Process.info(sup_pid, :links)

ThySupervisor.which_children(sup_pid)
```
