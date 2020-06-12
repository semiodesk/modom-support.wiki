# Introduction
This page describes the process of setting up modom.io as an on-premise solution using docker.

# Necessary files
These are the necessary files that will be provided by Semiodesk as part of an installation or evaluation.

## License File – license.lic
Without this file the software can’t be started. It not only contains license information but also data required to consume the services not included in this package like the modom.io knowledgebase.

## Settings File – settings.json
We provide a sample configuration file that needs to be filled. 

## Docker Compose File – docker-compose.yml
A preconfigured docker compose file for an installation using a virtuoso store.
As modom.io is still in development the access to the dockerhub repository is restricted. 
_Please contact Semiodesk if you haven’t been given the rights to pull the image._

# Preparations
As you can see in the docker compose file, only one container is necessary for the main app. The second container is a graph database that used to store user data. This guide uses the open source version OpenLink’s Virtuoso for this. Other stores should also possible but were not tested.
In total two directories for two volumes are necessary.
One volume is necessary to supply the main app with the configuration and license data. The other one contains the data from Virtuoso. The volumes can be configured directly in the docker_compose.yml file, but they need to be created on the host machine.
In Figure 1 you can see an example how the directories can be set up.  The following listing shows an example how the docker-compose.yml would look like if the directories are stored in /var/opt/modom. 

```yml
version: '3.4'

services:
  modom-io:
    image: "semiodesk/modom-op:latest"
    ports:
        - "80:80"
    volumes:
        - /var/opt/modom/settings:/app/config
    depends_on:
        - store
    entrypoint: ["./wait-for-it.sh", "store:1111", "--", "dotnet", "modom-io.dll"]

  store:
      image: "tenforce/virtuoso:latest"
      environment:
          DBA_PASSWORD: "dba" # Change to something more secure if you want.
          SPARQL_UPDATE: "true"
          DEFAULT_GRAPH: "http://modom.io/users"
      volumes:
          - -/var/opt/modom/store-data:/data

```

## Setting the license
The license file must be placed in the configuration volume. No further steps are necessary.

## Configuration
```json
{
  "Common": {
    "Host": "http://on-premise-modom",
    "EnableSetup": false,
    "UploadDir":  "data"
  },
  "Store": {
    "StoreConnectionString": "provider=virtuoso;host=store;port=1111;uid=dba;pw=dba",
    "UserManagementModel": "http://modom.io/users"
  },
  "Provider": {
    "Github": {
      "ClientId": "",
      "ClientSecret": "",
      "Endpoint": "https://api.github.com",
      "BackendEndpoint": "https://api.github.com", 
      "AccessTokenEndpoint": "https://github.com/login/oauth/access_token",
      "AuthorizeEndpoint": "https://github.com/login/oauth/authorize",
      "IgnoreCertificate": false
    },
    "Modom.io": {
      "Endpoint": "https://beta.modom.io"
    }
  },
  "Mail": {
    "Host": "smtp.gmail.com",
    "Port": 465,
    "From": "Modom.io",
    "FromAddress": "",
    "Username": "",
    "Password": ""
  }
}
```
### Common
**Host**  
The hostename where the modom.io instance is exposed and how it will be accessible for your user.
Example: https://my-modom-instance.
NOTE: set the port you configured in the port mapping in the docker-compose.yml

**SetupEnabled**  
Set this to true to enable a page where you can create a new Admin user. This should be done once when the system is installed for the first time. 


### Store
Use this to configure the connection to the graph database currently only used to manage the users.

**StoreConnectionString**  
The connection string that will be used to build the connection. The string should look something like this:
provider=virtuoso;host=store;port=1111;uid=dba;pw=dba
NOTE: Change the pw value if you have changed it in the docker_compose.yml file.
For more database options contact Semiodesk.

**UserManagementModel**  
The model where the users should be stored. This needs to be an URI.

### Provider
This section configures external resources that are used.
**Github**  
This needs a _ClientId_ and _ClientSecret_ of a valid [Github OAUTH app](https://developer.github.com/apps/building-oauth-apps/creating-an-oauth-app/). Further options might be necessary:  
_Endpoint:_ (string)  The endpoint where github can be accessed
_BackendEndpoint:_ (string) Optinal, use if the endpoint differs between backend and frontend (host and client).
_AccessTokenEndpoint:_ (string)  
_AuthorizeEndpoint:_ (string)  
_IgnoreCertificate:_ (boolean)  

Change this if you want to use modom.io with your on-premise version of GitHub.


**Modom.io**  
This configures the access to the modom.io services not included in this installation. The default of "https://beta.modom.io" should be kept.

### Mail
Here you can configure a mail account that will allow your users to sign up and reset passwords by themselves. 
**Host**  
Host name or ip address of the email server without scheme. For example: smtp. sender.com
**Port**  
Default smtp port is 465
**Username**  
Give the username that should connect to the mail server
Password
Password used to authenticate at the mail server.
**From**  
The name given as sender of the email.
**FromAddress**  
The email address sending the email.

# Starting 
Now you can start your modom.io instance by calling the following command from the directory where youre docker-compose.yml file is located.
```shell
> docker-compose up
```
This starts the containers for the graph database and the modom.io instance and should show some basic information about the license. The following steps show the user creation process.

## Setup
Got into the settings file and enable the setup by changing 
```
"EnableSetup": false,
```
 to
```
"EnableSetup": true,
```

When you navigate your browser to your instance, you will be guided through the setup process.

## Start over
If you want to clean everything and start over, you need to delete all files other than
- virtuoso.ini
- clean-logs.sh

## Update
To update to the latest version, use `docker-compose pull` in the directory where the docker-compose.yml file is located.

