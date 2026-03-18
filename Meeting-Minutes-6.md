Attendees: all but matthew

For demo:
- No going overtime
- No staring at the screen
- Two emulators open
- Everybody says something - can't just have one or a couple of people speaking the whole time - everybody should say one or two sentences, have an order assigned, a few points for each person
- Know how the thing you're talking about is implemented (important!!)

- Add date validation for registration start, registration end, event date

- Change the open tag on events in the event browsing screen (update when enrolled)
- On history page, have currently enrolled and previous events

- Cascading deletion - user should not still be enrolled in any events if deleted, organizer's events should all disappear, information stored related to entrants needs to be deleted (event photos, profile pictures), also comments when added. Don't remove the associated notifications though.

- Add an associatedEvents list to the user class to make deleting users and finding associated events easier
- Potentially separate out waiting list entry types e.g. separate invited list, waiting list, etc.

- Grey out the join waitlist button
- Separate out the administrators event viewing from an organizer. If we're browsing events from the admin page, we shouldn't be able to join the waitlist.
- Copy the event details view and name it admin event details view and delete the join waitlist button
- Organizers CANNOT join their own event

