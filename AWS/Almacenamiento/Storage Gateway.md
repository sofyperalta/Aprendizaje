# Storage Gateway

**AWS Storage Gateway** conecta tu red **on-premises con el almacenamiento de AWS**. Tus servidores lo usan como si fuera almacenamiento local, pero los datos se guardan en la nube.

> **Analogía:** es como la carpeta de Google Drive en tu ordenador. Parece local, pero los archivos están en la nube.

- **File Gateway:** ofrece **carpetas compartidas** (NFS o SMB). Cada archivo se guarda como un objeto en S3.
- **Volume Gateway:** ofrece **discos** (iSCSI), con copias de seguridad en AWS como *snapshots* de EBS. Tiene dos modos:
	- **Cached:** los datos están en AWS, y en local solo los más usados.
	- **Stored:** todos los datos están en local, y se copian a AWS.
- **Tape Gateway:** ofrece **cintas virtuales** (*Virtual Tape Library*) que sustituyen a las cintas físicas de backup. Se guardan en S3 y se archivan en S3 Glacier.

## File vs. Volume vs. Tape

| | File Gateway | Volume Gateway | Tape Gateway |
|---|---|---|---|
| **Tus servidores ven** | Una carpeta compartida | Un disco | Una biblioteca de cintas |
| **Protocolo** | NFS o SMB | iSCSI | iSCSI |
| **Úsalo para** | Compartir archivos y guardarlos en S3 | Discos de aplicaciones y sus backups | Reemplazar cintas de backup |

**Para recordarlo:** carpetas → **File**. Discos → **Volume**. Cintas de backup → **Tape**.

Ver también: [[S3, EBS y EFS]] y [[VPC → AWS Public Zone → On Premise]].
