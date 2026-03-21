Attendees: all but matthew

For demo:
- No going overtime
- No staring at the screen
- Two emulators open
- Everybody says something - can't just have one or a couple of people speaking the whole time - everybody should say one or two sentences, have an order assigned, a few points for each person
- Know how the thing you're talking about is implemented (important!!)

Other:
- Add date validation for registration start, registration end, event date

- Change the open tag on events in the event browsing screen (update when enrolled)
- On history page, have currently enrolled and previous events

- Cascading deletion - user should not still be enrolled in any events if deleted, organizer's events should all disappear, information stored related to entrants needs to be deleted (event photos, profile pictures), also comments when added. Don't remove the associated notifications though.

- Add an associatedEvents list to the user class to make deleting users and finding associated events easier
- Potentially separate out waiting list entry types e.g. separate invited list, waiting list, etc.

EventDetailsView:
- Grey out the join waitlist button for organizer
- Separate out the administrators event viewing from an organizer. If we're browsing events from the admin page, we shouldn't be able to join the waitlist.
- Copy the event details view and name it admin event details view and delete the join waitlist button
- Organizers CANNOT join their own event

Image uploading:
- For image uploading, make the process generalized e.g. some class ImageUpload
- Can enforce dimensions for rendering by showing the circle cropping thing
- Remember to give the app permissions in manifest file
- Android makes the file explorer activity for us
- Add cropping to image selection

What will you work on:
- Zhaoyang - work on removing images in admin page (rest of the admin functionality). For week 3: worked on deleting profile, deleting events (most of the admin functionality)
- Miro - work on image uploading for the organizer. For week 3: id most of organizer functionality, updated the UI, some work on the notifications, and the navbar
- Yuze - work on cascade delete. For week 3: created the notifications, made unit tests for basic classes.
- Sam - Will assist whoever needs assistance. For week 3: pdated the notifications, joining event not only from notification but also from the event view screen, did admin UI tests
- Hanzel - Will update our UML. For week 3: made the UML. 

