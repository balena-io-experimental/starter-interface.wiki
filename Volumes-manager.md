A file manager is built into the UI. It can be used for any purpose you deem git, and by default is pointed at an empty directory where you can upload, access and delete files and folders. 

A useful use case however, is accessing the content of volumes from other containers. Simply point the docker-compose.yml file to the same volume as your other container uses, and you will see the volume container in the UI device manager:

```
volumes:
  - "your-existing-volume:/app/storage"

# If using the Volume Manager to access volumes on other containers, ensure the device UI container `depends_on` your
# other container using the below:
# depends_on:
#  - "your-other-container-name"
```