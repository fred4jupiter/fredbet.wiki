# Installation on OpenShift Online

If you don´t want to pay anything for your self hosted football application you can use [OpenShift Online](https://manage.openshift.com/). It´s free for one project and you get up to 1024 MB memory and 1 GB storage. We use the storage to place our h2 file based database on it. You can create backups of your own with the build-in functionality.

Create a project with the released docker image from [Docker Hub](https://hub.docker.com/r/fred4jupiter/fredbet/) and these environment properties (example values):

* SPRING_PROFILES_ACTIVE = prod
* FREDBET_IMAGE_FILE_SYSTEM_BASE_FOLDER = /data/images
* SPRING_DATASOURCE_HIKARI_JDBC_URL = jdbc:h2:file:/data/fredbet/fredbetdb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
* SPRING_DATASOURCE_HIKARI_USERNAME = sa
* SPRING_DATASOURCE_HIKARI_PASSWORD = somePassword
* SPRING_DATASOURCE_HIKARI_DRIVER_CLASS_NAME = org.h2.Driver

Create a volume that points to `/data`. 