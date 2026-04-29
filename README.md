# lamp_server_setup_kubernetes

This is from the kodekloud practice question on setting up lamp service.

Command to copy files from local to kubernetes pod:
- kubectl cp <filename> <pod-name>:<path in container> -c <container-name>

concepts learnt:
- how to use secrets in env
- how to mount configmaps as files(take note of subPath)
- copying files from local to container in kubernetes pod


