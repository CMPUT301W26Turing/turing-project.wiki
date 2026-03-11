- UI/Unit tests need to be done in the meantime - mainly model, controller, and primary app functionality e.g. taskbar. 
- Don't actually try to test the creating event (pushing to firebase - could cause an error)
- Aim for 10-15 tests, some of them could pretty short
- Every class needs some kind of comments, only Model and ViewModel needs javadocs
- Every file has an introduction comments
- Most people lose marks on lack of comments rather than lack of details
- Introduction comment to view is all that's needed

- Everybody should have the same screen, should be able to quickly switch roles
- Could have a separate tab for the Entrant stuff and a separate tab for the Organizer's stuff
- Not efficient to have to go back and switch roles
- Admin could be done by putting a shield icon somewhere in the UI that is conditionally rendered if the user is an admin

### potential idea
<img width="540" height="1200" alt="image" src="https://github.com/user-attachments/assets/a41a6121-9f68-4911-b218-9750845a36b8" />

- Change Browse Events to Events
- Change My Notifications to Notifications
- Inside of these screens, we have a tabbed view for managing notifications and for managing events

### alternative
- Add a navbar that allows switching between the organizer view and the entrant view

- Need to change the browse event page for users flagged as admins to not be able to so easily delete an event; conditionally enable if a button is pressed