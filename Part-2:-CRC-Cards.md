# ScannableCode  

| responsibility         | collaborator     | 
|--------------|-----------|
|be hashed  by HashSystem in order to gain the score|Player|
 |be scanned by Camera so there is a way to convey information about the code|Scoring System|
|be analyzed by RankingList |Camera|
|be scored by ScoringSystem |HashSystem|

# ScoringSystem

| responsibility         | collaborator     | 
|--------------|-----------|
|transfer the hashed value into scores |HashSystem|
|match the score with the player account| PlayerAccount|

# Player
| responsibility         | collaborator|
|--------------|-----------|
|scan ScannableCode by using Camera, in order to add new ScannableCode to PlayerAccount|PlayerAccount
|check scanned codes in the PlayerAccount|ScannableCode
|remove scanned codes from the PlayerAccount|PlayerProfile
|check the score in total or separately|Camera
|check other players' PlayerProfile|
|comment on Scannablecode of other players|

# Map
| responsibility         | collaborator|
|--------------|-----------|
|maintain GeoLocation of difference locations  |GeoLocation


# Camera
| responsibility         | collaborator|
|--------------|-----------|
|take the Photo| Photo|
||Player|







