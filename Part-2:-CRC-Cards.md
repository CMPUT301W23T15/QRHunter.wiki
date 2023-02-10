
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
| generates visual image for QRCode       |               |



# Server

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store players    | Players       |
| Manages security | Post          |
| Stores Posts     | Photo     |
| Stores Comments  |         |




# QRCode

| Responsibilities           | Collaborators |
| -------------------------- | ------------- |
| be scanned by Camera       | Player        |
| has a score                | Score         |
| be analyzed by RankingList | Camera        |
| Calculate a SHA-256 hash   |               |
| Calculates a score         |               |




# RankingList

| Responsibilities                         | Collaborators |
| ---------------------------------------- | ------------- |
| rank the players by score                | Player        |
| rank the posts by distance to a location | Location      |
| ranks posts by score                     |               |




# Map

| Responsibilities                | Collaborators |
| ------------------------------- | ------------- |
| Maintain Location of difference | Location      |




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
| owns the project   | Server        |
| Manages the server |               |




# QRCode
| Responsibilities                                                            |  Collaborators             |
| ----------------------------------------------------------------------------| -------------------------- |
| be hashed  by HashSystem in order to gain the score                         |  Player                    |
| be scanned by Camera so there is a way to convey information about the code |  ScoringSystem             |
| be analyzed by RankingList                                                  |  Camera                    |
| be scored by ScoringSystem                                                  |  HashSystem                |


# HashSystem
| Responsibility                                              | Collaborator  |
|-------------------------------------------------------------|---------------|
| generate name for the QRcode                                | ScoringSystem |
|  generate a visual image for the QRcode                     | QRCode        |
| pass the hashed value to ScoringSystem                      |               |
| hash the result from the scanned QRcode into a hashed value |               |


# ScoringSystem
| Responsibility                           | Collaborator  |
|------------------------------------------|---------------|
| transfer the hashed value into scores    | HashSystem    |
|  match the score with the player account | PlayerAccount |
|                                          |               |
|                                          |               |

# PlayerAccount
| Responsibility                                                  | Collaborator |
|-----------------------------------------------------------------|--------------|
| interacts with Player                                           |  Player      |
| has information about the player                                | Photo        |
| keep record of Photos taken by the Player in different Location | Location     |
| post comment to other players QRCode                            |              |




