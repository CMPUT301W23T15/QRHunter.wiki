
# Player

| Responsibilities                 | Collaborators |
| -------------------------------- | ------------- |
| Scans a QRCode by using a camera | QRCode        |
| Creates a post including a score | Camera        |
| Deletes their post(s)            | Post          |
| Updates their post(s)            | Server        |
| Views posts(ranked by scores)    | PlayerAccount |
| Comments on posts                | |
| Views other players' profiles and scanned histories||
| Grants privacy authorization||
| Views the score sum of posts||
| Competes with other players|




# Post

| Responsibilities                        | Collaborators |
| --------------------------------------- | ------------- |
| Hashes the QRcode included in the post directly | QRcode|
| Generates editable unique human readable name | Location|
| Generates a visual image for QRCode     | Photo         |
| Has comments                            | PlayerAccount |
| Has an optional Photo                   | HashSystem    |
| Has an optional Location||
| Published by a player account||

# Server

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Stores PlayerAccounts| PlayerAccount       |
| Manages security | Post          |
| Stores Posts     | Photo     |
| Stores Comments  ||



# QRCode

| Responsibilities           | Collaborators |
| -------------------------- | ------------- |
| Has content that can be hashed by HashSystem| Owner        |
| Has certain properties(repeated nibbles or bits)|HashSystem|
| Copyright belongs to Owner||
| Scannable by Zebra crossing libraries/google QR code scanning libraries||






# RankingSystem

| Responsibilities                         | Collaborators |
| ---------------------------------------- | ------------- |
| Rank the posts by the sum of QRcode scores         | PlayerAccount |
| Ranks the posts by the scores of QRcodes in a region| Location      |
| Ranks the posts by the scores of QRcodes in all regions | Post        |
| Ranks the posts by the amount of scanned QRcode||
| Ranks the posts of the Player by the scores||
| Generate a list after ranking||





# Map

| Responsibilities                | Collaborators |
| ------------------------------- | ------------- |
| Maintains Location of difference | Location      |
| Shows all Post at different locations| Post  |




# Location

| Responsibilities                                      | Collaborators |
| ----------------------------------------------------- | ------------- |
| Stores the location of a photo                        | Post          |
| Calcutes distance between itself and another location | PlayerAccount |




# Camera

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Scans a QR-Code  | QRCode        |
| Takes a photo of object/location | Photo         |



# Owner

| Responsibilities   | Collaborators |
| ------------------ | ------------- |
| Owns the project   | Server        |
| Manages the server | QRCode        |
| Generates QRcodes ||


# HashSystem
| Responsibility                                              | Collaborator  |
|-------------------------------------------------------------|---------------|
|  Hashes the result from the scanned QRcode into a hashed value| ScoringSystem |
|  Passes the hashed value to ScoringSystem    | QRCode     |
|  Passes the related Post to the ScoringSystem| Post|



# ScoringSystem
| Responsibility                           | Collaborator  |
|------------------------------------------|---------------|
| Transfers the hashed value into scores   | Post          |
| Passes the score to Post          |        |


# PlayerAccount
| Responsibility                                                  | Collaborator |
|-----------------------------------------------------------------|--------------|
| Interacts with Player                                           |  Player      |
| Has information about the player(unique name and contact info)  | Photo        |
| Keeps records of Photos taken by the Player in different Locations| Location    |
| Posts comments to other players QRCode                           |  Post        |
| Generates the head portrait automatically (low quality)|
| Keeps records of scores of posts|




