
# Player

| Responsibilities                 | Collaborators |
| -------------------------------- | ------------- |
| Scans a QRCode by using a camera | QRCode        |
| Creates a post                   | Camera        |
| Deletes their post(s)            | Post          |
| Updates their post(s)            | Comments      |
| Views posts                      | Server        |
| Comments on posts                |               |
| View other players               |               |




# Post

| Responsibilities                        | Collaborators |
| --------------------------------------- | ------------- |
| Has editable unique human readable name | QRCode        |
| Has an optional Photo                   | Photo         |
| Has comments                            | Comment       |
| generates visual image for QRCode       |               |




# Comment

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Made by Player   | Player        |
| Made on post     | Post          |




# Server

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store players    | Players       |
| Manages security | Post          |
| Stores Posts     | Comment       |
| Stores Comments  | Photo         |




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