## User
### User (abstract)
| Responsibilities | Collaborators |
|------|------|
| Store user ID | Notification |
| Store contact info | Profile |
| Update profile info | Event |
| Update notification preferences | |

### Entrant (extends User)
| Responsibilities | Collaborators |
|------|------|
| Join/leave waiting list | WaitingList |
| Accept/decline invitation | Invitation |
| View event history | LotterySystem |
| View number of entrants | |
| Delete own profile | |

### Organizer (extends User)
| Responsibilities | Collaborators |
|------|------|
| Create/Manage events | Event |
| Set Registration Periods | Entrant |
| Upload/Edit Event Poster | QR Code |
| Generate QR Code | Notification |
| View list of waitlist/invited/status | GeolocationRecord |
| Optionally limit number of entrants |  |
| View entrants join location on map | |

### Admin (extends User)
| Responsibilities | Collaborators |
|------|------|
| Manage Users and Organizers | Entrant |
| Remove Organizers | Organizer |
| Moderate Content | Event |
| Browse Uploaded Posters | PosterImage |
| Remove Posters | Notification |
| Browse Events | |
| Review Logs and Notifications | |
 
## Event
### EventActivity
| Responsibilities | Collaborators |
|------|------|
| Displays information related to an Event | EventController |
| Receives user input to join an Event's WaitingList | WaitingList |
| Receives user input to withdraw from an Event's WaitingList | Entrant |

### EventListBrowseActivity
| Responsibilities | Collaborators |
|------|------|
| Displays a list of active Events | EventList |
| Receive user input to view an Event | EventController |
| | Entrant |

### EventListHistoryActivity
| Responsibilities | Collaborators |
|------|------|
| Displays a list of Events an Entrant has visited | EventController |
| Displays the status of a user's acceptance status | Entrant |
| | EventList |

### EventEditActivity
| Responsibilities | Collaborators |
|------|------|
| Displays information related to an Event | EventController |
| Receives user input to limit the number of entrants | Organizer |
| Receives user input to navigate to Manage Assets page | ManageAssetsActivity |

### EventController
| Responsibilities | Collaborators |
|------|------|
| Create new Events | Event |
| Update Event Details | Organizer |
| Delete or Archive Events | 

### EventDB
| Responsibilities | Collaborators |
|------|------|
| Adds an Event to the Firebase Firestore database | EventController |
| Edit/delete an event in the Firebase Firestore database | EventDBController |
| Get Event data from the Firebase Firestore database | Event |
| Get an EventList from the Firebase Firestore database | EventList |

### EventDBConnector
| Responsibilities | Collaborators |
|------|------|
| Connects to the Firebase Firestore database. | EventDB |

### EventList
| Responsibilities | Collaborators |
|------|------|
| Stores a list of Events | 
### Event
| Responsibilities | Collaborators |
|------|------|
| Stores an event and it's details | EventController |

### WaitingList
| Responsibilities | Collaborators |
|------|------|
|  |  |

### Lottery
| Responsibilities | Collaborators |
|------|------|
|  |  |

### Invitation
| Responsibilities | Collaborators |
|------|------|
|  |  |

### Notification
| Responsibilities | Collaborators |
|------|------|
|  |  |

### QRCode
| Responsibilities | Collaborators |
|------|------|
|  |  |

### PosterImage
| Responsibilities | Collaborators |
|------|------|
| Store image file for event | Event |
| Store metadata about image | Organizer |
| Display image for event | EventActivity |
| Replace previous image with updated image | EventController |
| Ensure image is stored in supported format | Admin |
| Delete image if inappropriate/event removed | |

### GeolocationRecord
| Responsibilities | Collaborators |
|------|------|
| Store entrant join location | Entrant |
| Record timestamp | WaitingList |
| Associate location with specific event | Event |
| Provide location data for event maps | EventController |
| Retrieve location for analytics/reporting | Admin

