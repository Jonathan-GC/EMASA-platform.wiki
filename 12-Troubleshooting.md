Docker logs can be visualized either through the Docker Engine container information using the docker logs <container name> command, by Checking container information on Docker Desktop
```sh
docker logs –-follow <docker container name>
```
or by accessing the log files directly on the host system. On Linux Ubuntu, logs are located at
```sh
/var/lib/docker/containers/<container_id>/<container_id>-json.log
```

ℹ️ For further support please use contact table described in [Project Stakeholders](https://github.com/Jonathan-GC/IOT_EMASA/wiki/02.-Introduction#technical-project-stakeholders)
