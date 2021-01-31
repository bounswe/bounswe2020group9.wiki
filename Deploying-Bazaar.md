# Bazaar

Bazaar is a compatile, fast and user-friendly e-commerce website. 

## Deploying

### Source Code


We recommend you to clone the master branch of [our repository](https://github.com/bounswe/bounswe2020group9) and manually deploying the servers from the source code. In order to run Bazaar, one should deploy both **Frontend** and **Backend**.
* [Frontend Guide](https://github.com/bounswe/bounswe2020group9/blob/master/Projects/Frontend/bazaar-frontend/README.md)
* [Backend Guide](https://github.com/bounswe/bounswe2020group9/blob/master/Projects/Backend/readme.md) 
We recommend you to copy the given database (/db.sqlite3 and /media/) into ___/Backend/src/___ .

Note that extracting the given .tar.gz and .tgz files is also possible to work on, in order: Backend and Frontend servers.


### Using Docker

It is also possible to run Bazaar using docker.

**After you install docker to your computer ([you can use this guide](https://docs.docker.com/get-docker/)), it is possible to deploy Bazaar using:**

* `docker run --rm -p 3000:3000 ocebenzer/frontend:v1.0.0`
* `docker run --rm -p 8000:8000 ocebenzer/backend:v1.0.0`

Note that the database is included to the backend docker image.