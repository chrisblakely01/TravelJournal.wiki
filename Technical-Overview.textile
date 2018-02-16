
h1. Technical Approach

h2. Overview

A high level technical overview of this project is as follows:

# The first instance, the app will run solely on the phone, with data being stored within the app itself.

In future, the app will communicate with the cloud to sync data between the server & app. This allows for other clients to be implemented, i.e web. Some notes on this:

# The service layer and datastore will be hosted on AWS. 
# PostgreSQL will be used as the database 
# Docker will be used to containerise the application and docker swarm will be used for container orchestration
# The service layer will be a spring boot application, and expose an API which client applications can use
# The client will be an Android app created using Kotlin.
# Security/Authentication will be implemented to secure client/server communication, as well as authorise and verify users


h2. Initial Data Model
<a href="https://ibb.co/etWewH"><img src="https://preview.ibb.co/cacKwH/Screen_Shot_2018_02_07_at_14_02_19.png" alt="Screen_Shot_2018_02_07_at_14_02_19" border="0"></a>

h3. Table Descriptions

h4. User

The User table contains information about the user which allows them to login. (Password will be encrypted in the database).

h4. Trip

This table contains the information about a Trip, such as name, description, duration, and geo_location. One Trip can have many Journal_Entrys

h4. Journal

Journal table contains information about the users Journal. Currently one user can have only one Journal at a time. Each Journal, can have many Journal_Entrys

h4. Tags

Stores the tags to store against a Journal_Entry. One tag can belong to many Journal_Entrys

h4. Journal_Entry

Contains individual Journal Entries. Each Journal Entry contains the text for that entry, and belongs to one trip. One Journal_Entry can have multiple Journal_Image's. One Journal_Entry can have multiple Tag's

h4. Journal_Image

Stores the image location of an image. One image can belong to many Journal_Entrys

h4. Journal_Entry_Image

Many-to-Many relationship between Journal_Entry and Journal_Image

h4. Journal_Entry_Tag

Many-to-Many relationship between Journal_Entry and Tags


h3. API (For future versions)

The following outlines the API which the service layer will expose.
```
POST /{userId}/journals/ - Create a journal if none exists

GET /{userId}/journals/{journal_id}/entries/ - Retrieves journal entries

GET /{userId}/journals/{journal_id}/entries/{journal_entry_id} - Retrieve a single entry

POST /{userId}/journals/{journal_id}/entries/ - Creates a journal entry

DELETE /{userId}/journals/{journal_id}/entries/{journal_entry_id} - Delete a journal entry
```
