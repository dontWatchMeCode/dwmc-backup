# Build or Run with Docker

The helper script must currently be run from the `scripts` directory:

```sh
cd scripts
./docker-deno.sh compile
./docker-deno.sh run backup
```

The container only mounts the project directory. A host `SOURCE_DIR` or `BACKUP_DIR` is unavailable inside the container unless the script is extended with the required volume mounts. The compiled binary is therefore the most practical Docker-generated artifact for normal host use.
