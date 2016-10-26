# Project Proposal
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
* End to end system
* Application is deployed using AWS
* DB tables are set up for Carpools and Notifications
* User interaction is implemented with a focus on functionality and is demonstrated to do the following 
* User can create and view their Carpools
* Users can view global Carpools
* Users can view their request Carpools
* Users can update the status of a Carpool (e.g. request a Carpool, approve a Carpool, or delete a Carpool)
* Users can view Carpools near by

## Final Goals
* Users can login using Facebook
* User can receive notification when status of Carpool is changed
* User can filter Carpools according to destination within given radius 
* User can rate a Carpool (e.g. How was the driver? Cleanliness of car. Etc.)
* User can view others' profile (includes picture and average rating)
