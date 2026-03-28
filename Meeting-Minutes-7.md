Attendees: All

## Notes
- Add a UI test for accepting an invitation (just open the screen and test if we can click the button)
- Biggest thing is probably the UI    
  
- Look at lab 5 to see how to get live updates (snapshot listener)
- Browse events screen, view event/manage event screen, should all update live, we can show this off in the demo by having an entrant on the browse events screen and someone create an event, with it updating live when the event is created
- everyone says one or two sentences, look at the audience (demo)
  
## Comments
- Be able to sort, like, dislike
- Have a comment collection, add parentId to the comment
- Show like count, maybe dislike count
- Render profile picture besides it maybe
  
## Maps/geolocation
- Should be a map icon in event details that shows a marker where everyone joined the waiting list from
- Add next to the toggle (when on) a radius to permit users joining from
- When a user is on the join event screen, check their location and determine if they're within the radius set by the event (if geolocation requirement)
- Use the places API for the location of the event
- Android provides a location thing (getCurrentLocation ?) - can use the location in the event to get the location
- Only need to check location when joining the waitlist
- Make sure Users are removed from the map if they are deleted

## Presentation
- don't leave early
 
## Sprint planning  
Zhaoyang: Admin related image removal  
Yuze: Map thing (hard!!)  
Miro: Wow factor comments  
Sam: Map thing with Yuze and some other issues  
Yuhan: Updated UML  
Zikai: Export user list  
Matthew: Refactoring View and ViewModel classes, finish entrant related user stories  



