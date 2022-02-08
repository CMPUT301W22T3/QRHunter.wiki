# Part 2 - Object-Oriented Analysis(CRC cards)

| Class Name | Player |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
|  Add QR codes | GameQRCode |
|  Remove QR codes | PlayerQRCode |


| Class Name | GameQRCode |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
|  ... | ...... |

| Class Name | PlayerQRCode |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
|  ... | ...... |

| Class Name | PlayerProfile |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
|  ... | ...... |

| Class Name | Map |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
| Show nearby QR codes | GameQRCode |
| Search for nearby QR codes by geolocations | Geolocation |
| Record geolocations of QR codes that players uploaded | Player |


| Class Name | Owner |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ | 
|  Delete bad QR codes | GameQRCode |
|  Delete players | Player |
|  See database | ...... |

| Class Name |  |
| ------- | ----------- |
| __Responsibilities__ | __Collaborators__ |
|  ... | ...... |


