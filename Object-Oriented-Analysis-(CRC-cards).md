# Part 2 - Object-Oriented Analysis(CRC cards)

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
| Limited image size | firestore |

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
| Delete QR code | player |
| Delete players| playerProfile |