In future, the app will communicate with the cloud to sync data between the server & app. This allows for other clients to be implemented, i.e web. Some notes on this:

# The service layer and datastore will be hosted on AWS. 
# PostgreSQL will be used as the database 
# Docker will be used to containerise the application and docker swarm will be used for container orchestration
# The service layer will be a spring boot application, and expose an API which client applications can use
# The client will be an Android app created using Kotlin.
# Security/Authentication will be implemented to secure client/server communication, as well as authorise and verify users
