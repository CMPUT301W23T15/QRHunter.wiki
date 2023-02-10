
# Player

| Responsibilities                 | Collaborators |
| -------------------------------- | ------------- |
| Scans a QRCode by using a camera | QRCode        |
| Creates a post including a score | Camera        |
| Deletes their post(s)            | Post          |
| Updates their post(s)            | Server    |
| Views posts                      |        |
| Comments on posts                |               |
| View other players' score history|               |




# Post

| Responsibilities                        | Collaborators |
| --------------------------------------- | ------------- |
| Has editable unique human readable name | QRCode        |
| Has an optional Photo                   | Photo         |
| Has comments                            |               |
| Generates visual image for QRCode       |               |



# Server

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Stores players    | Players       |
| Manages security | Post          |
| Stores Posts     | Photo     |
| Stores Comments  |         |




# QRCode

| Responsibilities           | Collaborators |
| -------------------------- | ------------- |
| Be scanned by Camera       | Player        |
| Has a score                | Score         |
| Be analyzed by RankingList | Camera        |
| Calculates a SHA-256 hash   |               |
| Calculates a score         |               |




# RankingList

| Responsibilities                         | Collaborators |
| ---------------------------------------- | ------------- |
| Rank the players by score                | Player        |
| Rank the posts by distance to a location | Location      |
| Ranks posts by score                     |               |




# Map

| Responsibilities                | Collaborators |
| ------------------------------- | ------------- |
| Maintains Location of difference | Location      |




# Location

| Responsibilities                                      | Collaborators |
| ----------------------------------------------------- | ------------- |
| Stores the location of a photo                        | Post          |
| Calcutes distance between itself and another location |               |




# Camera

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Scans a QR-Code  | QRCode        |
| Takes a photo    | Photo         |




# Owner

| Responsibilities   | Collaborators |
| ------------------ | ------------- |
| Owns the project   | Server        |
| Manages the server |               |




# QRCode
| Responsibilities                                                            |  Collaborators             |
| ----------------------------------------------------------------------------| -------------------------- |
| Be hashed  by HashSystem in order to gain the score                         |  Player                    |
| Be scanned by Camera so there is a way to convey information about the code |  ScoringSystem             |
| Be analyzed by RankingList                                                  |  Camera                    |
| Be scored by ScoringSystem                                                  |  HashSystem                |


# HashSystem
| Responsibility                                              | Collaborator  |
|-------------------------------------------------------------|---------------|
| Generates name for the QRcode                                | ScoringSystem |
| Generates a visual image(Photo) for the QRcode               | QRCode        |
| Passes the hashed value to ScoringSystem                     |  Photo        |
| Hashes the result from the scanned QRcode into a hashed value|               |


# ScoringSystem
| Responsibility                           | Collaborator  |
|------------------------------------------|---------------|
| Transfers the hashed value into scores   | HashSystem    |
| Matches the score with the player account| PlayerAccount |
|                                          |               |
|                                          |               |

# PlayerAccount
| Responsibility                                                  | Collaborator |
|-----------------------------------------------------------------|--------------|
| Interacts with Player                                           |  Player      |
| Has information about the player                                | Photo        |
| Keeps record of Photos taken by the Player in different Location| Location     |
| Posts comment to other players QRCode                           |              |
| Generates the php automatically|




