# Part 2 - Object-Oriented Analysis(CRC cards)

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
| See database | ...... |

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

| Class Name | ... |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
| ... | ... |
| ... | ... |
