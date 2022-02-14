# Part 2 - Object-Oriented Analysis(CRC cards)

------------------Scroll down for final version-----------------

| Class Name | Player |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Add QR codes | GameQRCode |
| Remove QR codes | LoginQRCode |
| Has Player Profile | PlayerProfile |
| See QR codes that added | Owner |
| See other player’s profiles |  |
| Can be deleted by owner |  |

| Class Name | GameStatus|
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Owned by the player | Player |
| Record highest and lowest scoring QR codes | GameQRCode |
| Record the sum of scores of QR codes |  |
| Record total number of QR codes |  |

| Class Name | PlayerProfile |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Has unique username | Player |
| Has contact information | LoginQRCode |
| Generate a QR code for login | GameStatus |
| Generate a QR code for sharing game status |  |

| Class Name | GameQRCode |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Has a score | Player |
| May has a geolocation | Owner |
| May has a photo |  |
| Can be deleted by owner |  |

| Class Name | LoginQRCode |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Be generated for login | Player |

| Class Name | ShareStatusQRCode |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Be generated for sharing game status | Player |

| Class Name | Map |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Show nearby QR codes | GameQRCode |
| Search for nearby QR codes by geolocations | Geolocation |
| Record geolocations of QR codes that players uploaded | Player |

| Class Name | Owner |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Limited image size | GameQRCode |
| Delete bad QR codes | GameQRCode |
| Delete players | Player |

| Class Name | Privacy |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| KillQRInfo | Player |
| BanGeolocation | GameQRCode |

| Class Name | Scoring |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Game Wide High Rank | GameStatus |
| Player Unique QR Score | GameStatus |
| Player Total # QR Scanned Rank | GameStatus |
| Player Total Scores Rank | GameStatus |

--------------------final reversion-------------------------------------------------------

| Class Name | player |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Add new QR codes | gameQRCodes |
| Check added QR codes | playerQRCodes |
| Remove QR code | searching |
| Check highest & lowest score | scoring |
| Check sum of score |
| Check total # of QR scanned |
| See other's profile |

| Class Name | gameQRCodes |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Scan QR codes | privacy |
| Upload photo | playerProfile |
| Upload location | playerQRCodes |
| Add comment | scoring |
| Browse own QR codes | location |
| Browse other's own QR codes | searching |
| Check player's same QR scanned | 

| Class Name | playerQRCodes |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Generate QR code for other player to see self game status | gameQRCodes |
| Generate login QR code for other devices | scoring |

| Class Name | playerProfile |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Username | playerQRCodes |
| Contact info | 
| Automatic login |

| Class Name | searching |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Search other by username | playerProfile |
| Search nearby QR code by geolocation | location |
| | privacy |

| Class Name | location |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Map with geolocation of nearby QR | privacy |

| Class Name | scoring |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Game-wide high score | gameQRCodes |
| Player's highest scoring unique QR ranking | 
| Player's total # of scanned ranking |
| Player's sum of scores ranking |

| Class Name | privacy |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Hide info for QR code | player |
| Decline access to geolocation | gameQRCodes |

| Class Name | owner |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| Limited image size | gameQRCodes |
| Delete QR code | player |
| Delete players| playerProfile |