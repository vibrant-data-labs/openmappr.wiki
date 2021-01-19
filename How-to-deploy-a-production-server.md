> OpenMappr production is designed to run on Ubuntu 18.04.  Other operating systems have not been tested yet.

Requirements:
* Docker
* Docker Compose
* Nginx (if you want to set your OpenMappr instance to a certain domain)

First, clone the OpenMappr repository.
```bash
git clone https://github.com/vibrant-data-labs/openmappr
cd openmappr
```
Second, copy `.env.sample` to `.env` and edit it.
```bash
cp .env.sample .env
nano .env
```
After running the last command you will see the following:
```
ENVIRONMENT=latest
DB_HOST=
EMAIL_TO=
EMAIL_FROM=
SENDGRID_API_KEY=
```
Set the above values according to your needs:
| Property         | Description                                                                                          |
|------------------|------------------------------------------------------------------------------------------------------|
| ENVIRONMENT      | The version of OpenMappr you want to run.  In most every situation this should be `latest`           |
| DB_HOST          | The host for the MongoDB database.  This should be the IP or hostname of the server running MongoDB. Only used if you run the remote docker-compose file. |
| EMAIL_TO         | The email that the support widget should send emails to.                                             |
| EMAIL_FROM       | The email that the support widget should send emails from.                                           |
| SENDGRID_API_KEY | The sendgrid API key that allows emails to be sent out for the support widget.                       |

> A guide on how to integrate Sendgrid can be found [here](https://github.com/vibrant-data-labs/openmappr/wiki/How-to-integrate-Sendgrid-for-feedback)

After properly setting these values, you can run one of two docker-compose files, one for a local MongoDB database and one that relies on an external database.  Please read [this page](https://github.com/vibrant-data-labs/openmappr/wiki/How-to-use-a-local-or-remote-Mongo-host) on how to use a local or remote host.
### To start with a local database
```bash
docker-compose up -d
```
### To start with a remote database
```bash
docker-compose -f docker-compose.remote.yml up -d
```
After the docker stack finishes starting, OpenMappr should be available on port 8080 of the host machine.  This guide does not include how to set up a reverse proxy in Nginx to set up a domain.
### How to redeploy a server
To shutdown an OpenMappr instance, run the following commands:
```bash
docker-compose down
docker rmi $(docker images -a -q)
docker system prune
```
Then to bring it back up run the start command again, depending on if you are running locally or remotely.