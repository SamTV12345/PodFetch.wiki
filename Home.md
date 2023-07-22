# PodFetch

PodFetch is a podcast downloading tool. It was created out of the need that Podgrab didn't move forward and seems unmaintained till now. 


## Supported features
- Everything that Podgrab can do
- GPodder sync support
- SSO authentication with e.g. Keycloak, Google etc.

### Tutorials

- [How to setup Basic Auth](https://github.com/SamTV12345/PodFetch/wiki/Setting-up-Basic-auth-and-user-management)

- [How to setup OIDC/OAuth2](https://github.com/SamTV12345/PodFetch/wiki/Setting-up-Basic-auth-and-user-management)

- [How to setup PodFetch with AntennaPod](https://github.com/SamTV12345/PodFetch/wiki/GPodder-API)


### FAQ: Known issues people run into

#### 1. Wrong permissions. 
It may appear that the container only shows the line `debug file located at xxx`. In that case it tries to connect to the database which it cannot reach. Especially in the SQLite database type this can cause trouble. So you need to create a Linux user with id 1000 and chown the db and podcasts dir to that user. 

#### 2. Podcasts cannot be written to disk
This also means your permissions are wrong. Please take a look at #1 of this FAQ


## Third party tutorials

- https://mariushosting.com/how-to-install-podfetch-on-your-synology-nas/