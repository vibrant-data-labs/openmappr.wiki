The default `docker-compose.yml` file includes a portion for a local MongoDB container.  This works well in some cases, but a simple docker instance is not sufficient for a production environment for a couple reasons:

* When the Mongo container's volume gets deleted, all the data is deleted, and any mapps are lost.
* Running the Mongo database on the same server as the web app introduces security concerns.

### How to deploy an instance with a remote Mongo host
You must first create a Mongo host running MongoDB v3.2.  Instructions on how to install version 3.2 can be found [here](https://docs.mongodb.com/v3.2/administration/install-community/).

Follow the normal instructions for getting started, and add the following line to your `.env`, filling in the value with a valid hostname or IP.
```bash
DB_HOST=
```
Then run the remote docker-compose file:
```bash
docker-compose -f docker-compose.remote.yml up -d
```
### How to deploy an instance with a local Mongo container
To accomplish this, simply set the `DB_HOST` variable to `mongo`, which is the name of the container in the compose file.

Then run the normal docker-compose file:
```bash
docker-compose up -d
```