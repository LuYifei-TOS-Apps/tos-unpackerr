# Unpackerr on TOS privacy policy

The NAS administrator operates this Unpackerr instance. Its local watch folder reads compressed archives and writes their contents to the extraction folder. Unpackerr records filenames, paths, extraction status and operational logs for queue and history views. The configuration, administrator credentials, retained history and output are stored in TOS application data.

The bundled configuration processes archives locally. Optional media-manager and webhook integrations contact endpoints configured by the administrator. A notification or media-manager request may include an archive name, path or extraction status according to the selected integration. Docker Hub receives connection metadata when the NAS downloads the container image.

The NAS administrator can access or remove files and manage the history, logs and backups in the application data directory. Archives and extracted files are initially retained until removed by the operator. The application uses a generated local password and runs under a dedicated non-root user. Contact the NAS administrator for data requests and use the [package repository](https://github.com/LuYifei-TOS-Apps/tos-unpackerr/issues) for packaging issues.
