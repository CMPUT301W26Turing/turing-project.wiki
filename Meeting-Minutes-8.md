Attendees: all

## General fixes
- Get rid of initial screen in the storyboard
- Update UML for part 4
- Make sure part 4 storyboard includes the new user stories
- Separate sections for each part of the storyboard
- Add a few more tests
- Fix the one UI test that was failing
- Too many dependency arrows in the diagram, incorrect relationships
- Don't group together model, view controller, makes the diagram more messy

## Presentation
- Question coming from TA or prof
- If you didn't implement the feature, don't answer the question
- Try to sell the app, talk about convenience features, etc.
- Set a timer and don't go over time - introduce ourselves
- Have a predefined order of who's going to do and say what
- Use verbal cues
- Everybody should say something
- Could even just be quick, short sentences (e.g. "and here's the admin button that takes you to the admin dashboard")
- One person can operate the emulators while another person talks about the features (this person should still talk at some point)
- Use the microphone, don't mumble, look at the audience, TIMER
- Set up beforehand, have the emulator/AS open, don't let one person talk all the time
- Just talk about the biggest features, maybe try to show some cool stuff like the comments, profile photo, show off map
- One nice 5-line change we can make to make presentation more smooth - if you implement a snapshot listener on the homepage, when the organizer creates the event, the entrant will get the real-time update
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/1eddc14d-d43f-4779-8b01-ccee16505a9a" />

## Other
- Have everything done by Sunday, make sure everything's good
- Practice the presentation online(?)
- For comments, make sure there's filtering/sorting by highest likes and most recent
- Make sure all files have comments and everything is tested
- For admin deleting organizers, could have two flags to indicate if they've been banned as an organizer or banned as an entrant (banned from creating events or banned from joining events) - these might need to be separate but this needs confirming
- Check database persistence (realtime updates?)
- For accept invite, just test the UI for it
- Can use Mockito for a couple tests but doesn't need to be for everything, just a little

## Admin / Notifications
- Since notifications persist in the database, if their profile is deleted, their notifications will still exist in the system logs. Ideally, we want to track if a user has been removed. Keep a list of banned device IDs?
- Note - notifications shouldn't be deleted, we want to keep them even if the user has been deleted - keep keep keep
- Keep a list in the database of banned device IDs, when a user goes to sign up, check if their device ID doesn't exist in the banned device IDs list
- Person shouldn't be able to come back and create a new account

## Sprint planning
Miro: Add likes and dislikes to comments  
Matthew: Finish opt out of all notifications, finish my history page, writing tests, refactoring MVVM stuff  
Yuze: Finish some of the user stories  
Sam: Update the story board  
Zhaoyang: finish the admin stories
rest fixing UML