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

### UserList
| Responsibilities | Collaborators |
|------|------|
| Retains a list of users with user information | User |
| | UserDB |

### UserDB
| Responsibilities | Collaborators |
|------|------|
| Add user information | UserList |
| Edit existing user information | User |
| Remove a user from the database | |
 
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
| Stores an event and its details | EventController |

## Admin

### AdminDashboardViewActivity
| Responsibilities | Collaborators |
|------|------|
| Display total number of events | EventDB |
| Display number of pending events | Admin |
| Receive input to browse events | AdminBrowseEventsActivity |
| Receive input to manage users | AdminBrowseImagesActivity |
| Receive input to browse images | AdminManageUsersActivity |
| Receive input to browse system logs | AdminSysLogsActivity |

### AdminBrowseEventsActivity
| Responsibilities | Collaborators |
|------|------|
| Display list of organizer-created events | EventDB |
| | AdminBrowseEventsEvent |

### AdminBrowseEventsEvent
| Responsibilities | Collaborators |
|------|------|
| Display name, organizer, and date of event | Event |
| Receive user input to remove event | |

### AdminManageUsersActivity
| Responsibilities | Collaborators |
|------|------|
| Display a list of Entrants or Organizers | ManageUsersUserButton |
| Receive input to view Entrants or Organizers | |
| Receive input to search users by name or email | |

### ManageUsersUserButton
| Responsibilities | Collaborators |
|------|------|
| Display name of user, contact email | Organizer |
| Receive input to delete organizer or entrant | Entrant |
| | UserList |
| | UserDB |

### AdminBrowseImagesActivity
| Responsibilities | Collaborators |
|------|------|
| Display a list of images uploaded to events | EventList |
| Receive input to remove uploaded images | AdminBrowseImagesImage |
| | EventDB |

### AdminBrowseImagesImage
| Responsibilities | Collaborators |
|------|------|
| Display the image associated with event, event name, and image ID | Event |
| Receive user input to remove image | EventList |
| | AdminBrowseImagesActivity |
| | Admin |

### AdminSysLogsActivity
| Responsibilities | Collaborators |
|------|------|
| Display a list of system logs with associated dates | SysLogList |
| Receive user input to search system logs | |

## System Logs
### SysLogList
| Responsibilities | Collaborators |
|------|------|
| Retain a list of system logs | SysLog |
| Append to system logs | SysLogDB |

### SysLog
| Responsibilities | Collaborators |
|------|------|
| Display log name, log details, organizer or entrant information, and time of log | AdminSysLogsActivity |

### SysLogDB
| Responsibilities | Collaborators |
|------|------|
| Create a new system log with a description, name, and timestamp | SysLog |
| Get system log information from the Firebase Firestore database | SysLogList |

## System
### WaitingList
| Responsibilities | Collaborators |
|------|------|
| Track entrants who have joined waitlist | Entrant |
| Add entrants to waitlist | Event |
| Remove entrants from waitlist | Lottery |
| Provide data for lottery | Invitation |
| Update waitlist if accepted/decline/withdrew | SysLog |
| Enforce maximum number of waitlist slots if limit set | |
| Persist the waitlist data for history | |

### Lottery
| Responsibilities | Collaborators |
|------|------|
| Select entrants from WaitingList | Event |
| Randomly Choose winners | WaitingList |
| Handle replacement draws if applicable | Invitation |
| Record lottery results | EventHistory |
| Trigger notifications to winners/losses | Notification |
| | Organizer |

### Invitation
| Responsibilities | Collaborators |
|------|------|
| Store Invitation ID | Event |
| Link invitation to specific event | Entrant |
| Link invitation to selected entrant | Organizer |
| Track invitation status | Notification | WaitingList |
| Send invitation notification to entrant | EventHistory |
| Update entrant's registration response | SysLog |
| Log invitation response for history | |

### Notification
| Responsibilities | Collaborators |
|------|------|
| Store Notification ID | Event |
| Store message content | Organizer |
| Store notification type (LotteryWin/Loss/etc.) | Admin |
| Store timestamp | Invitation | SysLog |
| Track accept/decline actions | |
| Deliver notification to entrant | |
| Place notification in history for entrant | |

### QRCode
| Responsibilities | Collaborators |
|------|------|
| Generate unique QR Code for event | EventController |
| Link QR Code to specific event | Event |
| Store QR Code data for retrieval | Organizer |
| Allow QR Code to be viewed and downloaded | |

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
| Retrieve location for analytics/reporting | Admin |

## Entrant
### EntrantBrowseEventsActivity
| Responsibilities | Collaborators |
|------|------|
| Display a list of available events | EventList |
| Receive user input to filter by interests and availability | Entrant |

### EntrantDashboardActivity
| Responsibilities | Collaborators |
|------|------|
| Display number of joined events | Entrant |
| Receive input to join by QR code | QRCode |
| Receive input to view notifications | Notification |
| Receive input to view history | UserEventHistory |
| Receive input to view profile | |

### EntrantNotificationsActivity
| Responsibilities | Collaborators |
|------|------|
| Display a list of active notifications | EntrantDashboardActivity |
| Receive input to accept an event invitation | Entrant |

## Organizer
### OrganizerDashboardActivity
| Responsibilities | Collaborators |
|------|------|
| Display number of active events | Organizer |
| Receive input to view active events | OrganizerViewEventsActivity |
| Receive input to create an event | OrganizerCreateEventActivity |
| Receive input to send notification | OrganizerNotificationActivity |

### OrganizerDashboardActivity
| Responsibilities | Collaborators |
|------|------|
| Display number of active events | Organizer |
| Receive input to view active events | OrganizerViewEventsActivity |
| Receive input to create an event | OrganizerCreateEventActivity |
| Receive input to send notification | OrganizerNotificationActivity |

### OrganizerCreateEventActivity
| Responsibilities | Collaborators |
|------|------|
| Receive input to upload an image | PosterImage |
| Receive input for event name and description | Event |
| Receive input to set event date | EventList |
| Receive input to publish event | |

### OrganizerViewEventsActivity
| Responsibilities | Collaborators |
|------|------|
| Display a list of an organizer's active events | Organizer |
| Allow navigation to an Event's dashboard page | EventList |
| | OrganizerEventDashboardActivity |

### OrganizerEventDashboardActivity
| Responsibilities | Collaborators |
|------|------|
| Allow input to enable/disable geolocation requirement | Event |
| Display the waiting list of users | WaitingList |
| Allow input to set number of entrants | QRCode |
| Receive input to navigate to QR code screen | Lottery |
| Receive input to run lottery | |
| Receive input to export final enrolled list | |

