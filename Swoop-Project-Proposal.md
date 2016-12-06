# Project Proposal (Tentative)
## Description
Peer-to-peer carpooling app where Drivers and Passengers can approve or request carpools in real-time or in advanced with the scheduling feature.

## User Features
### Live Feature
Use Case: A Driver can turn on the app, set their Current Location & Destination, and pick up Passengers to carpool with. Once they reach their destination, the Fees will be paid (Driver charges x amount of money when they set their Location & Destination)

### Schedule Feature
Use Case: A Driver and Passenger can set their carpool schedule in advance and their requests will be displayed for either Driver or Passenger to ping the other to organize a carpool

## Technologies
* Venmo API - The Venmo API will handle user transactions 
* Google Maps API - Road map/navigation
* Amazon Web Services - We will utilize DynamoDB to store accounts and user-related information such as reviews given to each user, history of carpools, etc.
* Android Studio (Java) - Developing an android app
* FaceBook/Gmail - Users will be able to login with their FB or Gmail

## Midpoint Milestone Goals
* End to end system and interactions (request and approve carpools) are built and the application is deployed using AWS
* DB tables are set up for Accounts, history of carpools, and Reviews
* User interaction is implemented with a focus on functionality (missing style/polish etc.) and is demonstrated to do the following 
* Driver and Passenger can set their Destination 
* Driver can set Fee for carpool
* Passenger can approve Fee
* Passenger can request carpool based on best match


## Final Goals
* Login in implemented using Facebook Login API (100%)
* Store information per user (100%)
* Database tables are capturing user level information (100%)
* History of carpools are marked are captured in the DB (100%)
* Reviews of Drivers and Passengers are stored in DB (33.3%)
* Information stored in the database is demonstrated by showing data captured in the raw tables (100%)
* User Profile is fully implemented (100%)
* Profile picture, 5-star rating (Rate my driver feature) (100%)
* Look and feel of the UI is improved and polished to make it demo-ready (100%) 

## Extra Features
* View list of requested carpools (100%)
* Carpools have geolocation (100%)

