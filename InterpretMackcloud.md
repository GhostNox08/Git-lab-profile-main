# Interpret



## Interpret SPA

### Publishing in MackCloud

#### Adjust assets url to work with the reverse proxy

Edit the file vite.config.js (root directory of the interpret-SPA project) and set the _base_ paramenter. The value must match the location value set on the reverse proxy.
``` 
//  base: "/interpret",   //Uncomment if published behind a reverse proxy that maps to the location /interpret
```
#### Configure .env file

In order not to disclose sensitive information, configuration data is not published in this repo.

copy the .env.example file to .env file and set the paramenters.

TODO: the SPA should use only the BFF URI. Must remmove BACK URI from env file.

When publishing in the MackCloud, the http and https proxy must be configured.

#### Adjust Dockerfile

In Dockerfile uncomment the use of the environment variables HTTP_PROXY and HTTPS_PROXY.
```
## Uncomment if building image inside MackCloud. Must set those environment variables in .env file
#ARG HTTP_PROXY
#ARG HTTPS_PROXY
#ENV HTTP_PROXY=$HTTP_PROXY
#ENV HTTPS_PROXY=$HTTPS_PROXY
## 
```
Those variable values must be set on .env file.

## Create the docker image
Run the following command:
```bash
docker compose build
```

## Run the image
```bash
docker compose up -d
```
