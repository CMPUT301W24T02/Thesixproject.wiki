## Organizer

### OrganizerClass
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keeps a generated QR code attached to the organizer  | QRCode  |
| Keeps an organizer-specific dashboard | QrcodeDB  |
| Keeps track of a device id specific to Organizer |  |

### OrganizerEditActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Edits details related to event| EventDB |

### OrganizerActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Updates Dashboard with guest attendance | AttendeeDB|
|Creates Toast notifications to send to Attendee List |NotificationActivity |
|Creates Events with required details | EventClass |
|Creates Events with required details | EventDB |

### QR
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keeps track of the address the QR code will take user to | |
| Keeps track of the type of encoding | |

### QrcodeDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|  Contains all newly created and reused QR codes | QR |
|  Retrieving DocumentReference from firebase | |
| Retrieving oldQRef from firebase |  |
| Saving the Invite QR code to database |  |

### Qrcodeconnector
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|  Connects to QRCode DB | QRCode |

### NotificationActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Sends desired Toast to Attendee List | OrganizerActivity |

### NotificationActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Sends desired Toast to Attendee List | OrganizerActivity |

### AnnouncementDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Contains all the notifications sent out by the organizer | Notification Activity |

### AnnouncementDBConnector
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to AnnouncementDB | |

### AnnouncementListAdapter
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Makes a view for each Notification object in the List | AttendeeListDB |

### OrganizerAnnouncementActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Views announcements made by organizers| Announcements DB |
| | AnnouncementListAdapter |

### OrganizerdevicesDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keeps organizers devices ID for authentication |  |

### EventDetails
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Contains details about the event |  |
| Contains the event poster | |

### CreateEventActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Creates a new event | EventClass |
| Generates QR code | EventDB |
|  |  QrcodeDB |

### ViewEventActivity(Organizer)
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Views Event Details made by organizer| EventDB |

### EventDetailsDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Create a new event| Event Class |
| Update/Delete events | EventDetails Connector|
| Read descriptions about Events | CreateEventActivity |

### EventDetailsConnector
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to EventDetailsDB | Event Class |

### EventDetailsAdapter
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Populate the listview with Event objects for admin to see| EventDetailsDB |
| | EventDetailsConnector|

## Attendee

### Attendee
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keeps attendee information |  |
| Keeps profile picture Data(if uploaded) |  |
| Generates user profile picture |  |

### AttendeeListDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Create a new Attendee List for each specific event | Attendee  |
| Updates/edit Attendee List |  |
| Status update for each Attendee | AttendeeListConnector |

### AttendeeListConnector
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to Attendee List Database | AttendeeListDB  |

### AttendeeListAdapter
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Makes a view for each Attendee Object in the List | AttendeeListDB  |

### AttendeeAnnouncementActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Views announcements recently made by organizers | AnnouncementsDB |
|  | AnnouncementListAdapter |

### Attendee State
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keeps the state of the attendees device once they exit the app |  |

### ProfileEditScreenActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Upload Profile Picture | Attendee  |
| Update Attendee information|  | Geolocation Class  |
| Provides notification option | EditImageActivity |
| Disable Geolocation tracking | |
| Brings to EditImageActivity | |

### ProfileDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keep all uploaded Profile pictures concerning device id | EditProfileActivity  |

### EditImageActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Edit the Image that is connected to the profile | ProfileEditScreenActivity |
| Delete images  | |

### ImageDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Upload images into a Database | ProfileEditScreenActivity |
| Delete images in a Database(Only done by admin)|  EditImageActivity |

### ImageConnector
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to ImageDB | ImageDB |

### ImageAdapter
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Makes a view for each Image in the List | ImageDB |

### DisplayImagesActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Display images that are in the Database | ImageDB |
| | ImageAdapter |

### GeolocationActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Tracks Geolocation of user |  |
| Verify Location |  |

### ShareQRcodeActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Shares QR code through other social media platforms | QrcodeDB |
|  | QR |

### DisplayQRActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Displays QRCode to be scanned by users | QrcodeDB |
| Checks the users into the conference | QR |

## Administrator

### Administrator
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keeps a device ID attached to each administrator |  |

### AdmindevicesDB
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Keeps Admin devices ID for authentication |  |

### DisplayEventsActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Display Events that are in the Database | EventDetailsDB |
| Remove Events in the DB| EventDetailsAdapter |

### DisplayImagesAdminActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Display images that are in the Database | ImageDB |
| Remove images in the DB| ImageAdapter |

### ProfileConnector
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Connects to ProfileDB | ProfileDB |

### ProfileImageAdapter
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Makes a view for each Profile Image in the List | ProfileDB |

### DisplayProfileAdminActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Display Profile images that are in the Database | ProfileDB |
| Remove profile images in the DB| ProfileImageAdapter |















