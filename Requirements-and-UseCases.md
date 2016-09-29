### Requirements
* REQ1 points 5
The System must always be available for users to Create a Swoop.
Required information includes:
Set type of user (e.g. Driver or Passenger)
Set locations (e.g. Current and Destination)
Set time and date
Set # of passengers
Set price / “agree on price” 

* REQ2 points 5
The System must always be available for users to Accept Swoops. 
Required information includes:
Both Driver and Passenger Accept a Swoop.

* REQ3 points 1
The System must email customer receipt to passenger if charged for Swoop.

* REQ4 points 2
The System must allow users to give reviews to other users (e.g. As a Passenger, I want to review my Driver and vice versa)

* REQ5 points 4
The System must allow users to modify (e.g. CRUD) Swoops. 

* REQ6 points 5
The System must support registering new users by Facebook login. Upon a successful registration, the system must set up and store Swoop account with all information.

* REQ7 points 3
The System must record the history of user’s carpooling history for later review. 

* REQ8 points 4
The System must be able to display Swoops according to the filtered data entered by the user.

* REQ9 points 1
The System must be able to authenticate user login with Facebook API

* REQ10 points 3
The System must be able to display Swoops from user, which are retrieved from database.

### Use Cases
          Actor                            Actor's Goal                         Use Case Name
    
    Passenger/Driver | To create Swoops                             | CreateSwoop(UC-1)
    Passenger/Driver | To view Swoops                               | ViewSwoop (UC-2)                      
    Passenger/Driver | To update Swoops                             | UpdateSwoop (UC-3)                         
    Passenger/Driver | To delete Swoops                             | DeleteSwoop (UC-4)
    Passenger/Driver | To create a new account using Facebook login | CreateAccount (UC-5)            
    Passenger/Driver | To view history                              | ViewHistory (UC-6) 
    Passenger/Driver | To review passenger/driver service           | ReviewService (UC-7)             
    Passenger/Driver | To accept Swoops                             | AcceptSwoop (UC-8)                          
    Passenger/Driver | To filter Swoop search query                 | FilterSwoopSearch (UC-9)       
    Passenger/Driver | To receive email Swoop receipt               | EmailSwoopReceipt (UC-10)       
    Passenger/Driver | To display map and Swoops accordingly        | DisplayMap (UC-11)           
    Passenger/Driver | To handle transactions between users         | HandleTransaction UC-12)              
    Passenger/Driver | To store user accounts                       | StoreAccountsUserAccounts (UC-13)
    Passenger/Driver | To store carpool data                        | StoreCarpoolData(UC-14)
    Passenger/Driver | To complete Swoop                            | CompleteSwoop(UC-15)


### Actors
1. Driver
2. Passenger
3. Google API
4. Venmo API
5. Database
6. Unregistered users

### Stakeholders
1. Developers
2. AWS
3. Google
4. Venmo

###Use Case UML Diagram
 [Image](https://drive.google.com/a/csumb.edu/file/d/0B0hwBNQOZBI8dlJPSlY1Q3pBQ2c/view?usp=sharing)
