Attendance: All, minus Yuhan

Updates needed to storyboard:
- Large entrant image should be broken into pieces
- Each part of the new broken up storyboard should have it's own title/description
- Same for other storyboards

Updates needed to user stories:
- Need to tag them with what needs to be done by checkpoint 3, and then with what needs to be done by checkpoint 4

Part 3:
- Part 3 should be getting everything working, don't worry as far as implementation details go.
- Should be able to open app and it doesn't crash
- Make something that just works
- Part 4 will be focused on organizing everything and smaller details

MVVM pattern:
- DB could be in ViewModel or separate DB class, shouldn't be in the Model class
- [link](https://chat.google.com/room/AAQAF1pCSqc/j1uBv17GTM0/j1uBv17GTM0?cls=10)
- No connection between View and Model, everything works through the ViewModel
- Database operations are in the ViewModel (seems to be the consensus?)
- Entrant Model class wouldn't necessarily have EntrantDB

User class:
- not a requirement that we require email, profile picture, other user information

Class structure:
- Instead of storing info about what roles they have, it could just be better to use device ID
- Storing role, we would need to update it;
- Could get device ID and determine if that is 
- User abstract class should only store stuff that all other classes should have. Since admin and organizer don't require the same profile information that Entrants need, we shouldn't have this info in the User abstract class. User abstract class should only have an isAdmin flag and isBanned flag.
- When a user opens app, add them to the user collection, if they then try to join an event (with profile information etc.), add them to the Entrant collection. If they try to organize an event, add them to the organizer collection.

Don't forget Javadocs, UML - javadocs needed for Model and Controller (ViewModel?) classes, and the classes that are used the most

Zhaoyang - Admin user stories

Miro - Organizer user stories

Matthew/Yuze - Entrant user stories


Good thing about Collections:
- Let each Entrant own their own Notification Collection, don't have a massive Notification Collection

When someone joins an event, check if they are an entrant, if they aren't already, call the database function and the uI for creating a new entrant comes up. Database class is the stitching class.

WaitingList:
- Could make it more general, part of EventList, make it do more than just be a waiting list, or just put it as a list in Event