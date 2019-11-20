Backlog
-------

| Name | Points <br> \(Hours\) | Risk | Acceptance Criteria        
|:---:|:---:|:---:|:---
| Project Setup | 1 | Low | (\X) As a developer, I can pull and push to the git repo <br> (\X) As a developer, I can build the project after a fresh pull |
| Mood Object | 2 | Low | (\X) As a Mood, I have a name <br> (\X) As a Mood, I have a color <br> (\X) As a Mood, I have an image <br> (\X) As a Mood, I can set my variables' values <br> (\X) As a Mood, I can provide my variables' value <br> | 
| MoodEvent Object | 2 | Low | (\X) As a MoodEvent, I have a Mood <br> (\X) As a MoodEvent, I have a timestamp <br> (\X) As a MoodEvent, I have an optional reason <br> (\_) As a MoodEvent, I have an optional associated image <br> (\X) As a MoodEvent, I have an optional social situation <br> (\_) As a MoodEvent, I have an optional geo-coordinate <br> (\_) As a MoodEvent, I have a have an associated owner <br> (\X) As a MoodEvent, I can set my variables' values <br> (\X) As a MoodEvent, I can provide my variables' value <br> | 
| User Object | 2 | Low | (\_) As a User, I have a username<br> (\X) As a User, I can set my variables' values <br> (\X) As a User, I can provide my variables' value <br> | 
| XML Files (Stub) | 16 | Low | (\X) As the app, I have the files needed to render the GUI <br> (\_) As the XML file, all of my variables' names are verbose and unique <br> | 
| Unit Tests - Mood Object | 1 | Low | (\X) As the Product Owner, I have tests verifying the Mood Object's correctness |
| Unit Tests - MoodEvent Object | 2 | Low | (\X) As the Product Owner, I have tests verifying the MoodEvent Object's correctness |
| Unit Tests - User Object | 4 | Low | (\X) As the Product Owner, I have tests verifying the User Object's correctness |
| Firestore Setup | 16 | Medium| (\_) As a developer, I am able to push and pull from the remote from my dev enviroment |
| FirestoreHandler Object | 32 | Medium | (\_) As the FirestoreHandler, I receive real-time updates to changes on the server <br> (\_) As the front end, I am notified upon changes on the server <br> (\_) As the back end, I am notified upon changes on the server <br> (\_) As the server, I am notified of changes from the client <br> (\_) As the server, I can handle multiple clients simultaneously | 
| Unit Tests - FirestoreHandler Object | 4 | Low | (\_) As the Product Owner, I have tests verifying the FirestoreHandler Object's correctness <br> (\_) As the FirestoreHandler, I can send and receive updates to changes in MoodEvents from either side |
| User Account | 4 | Low | (\_) As a user, I can create a new account <br> (\_) As a user, my username is unique|
| Displaying MoodEvents | 4 | Low | (\X) As a user, I can view all MoodEvents that I have permission to see <br> (\X) As a user, I can sort the MoodEvents via timestamp <br> (\X) As a user, I can filter the MoodEvent by Mood <br> (\_) As a user, I can filter the MoodEvents by owner |
| Modifying MoodEvents | 8 | Low | (\_) As a user, I can add a new MoodEvent <br> (\X) As a user, I can edit my MoodEvents <br> (\X) As a user, I can delete my MoodEvents |
| Displaying MoodEvents on a Map | 16 | Medium | (\_) As a user, I can view all MoodEvents that I have permission to see <br> (\_) As a user, I can view the details of a MoodEvent by clicking on it. <br> (\_) As a user, I can filter the MoodEvents shown on the map by Mood <br> (\_) As a user, I can filter the MoodEvents shown on the map by User <br> |
| Following other users | 16 | Medium | (\_) As a user, I can accept requests from other users <br> (\_) As a user, I can decline requests from other users <br> (\_) As a user, I can request to follow another user <br> (\_) As a user, I am notified when an another user responds to my requests <br> (\_) As a user, I can see my pending requests <br> (\_) As a user, I can see requests that are waiting on my response <br> (\_) As a user, I can see the list of people who are following me <br> (\_) As a user, I can see the list of people I am following <br> (\_) As a user I am notified of any new MoodEvent from other users whom I am following |
| Unit Tests - Following System | 8 | Low | (\_) As the Product Owner, I have tests verifying the the following system functions as intended <br> |

Pending Backlog
---------------

| ID  | Name | Points \(Hours\) | Acceptance Criteria        
|:---:|:---:|:---:|:---|
| X | TBD | X | (\_) TBD1 <br> (\_) TBD2 <br> (\_) TBD3 <br> (\_) TBD3 <br> (\_) TBD3 <br> (\_) TBD3 <br> (\_) TBD3 |






Attendance + Notes
----------

| Date | Attendence | Notes
|:---:|:---:|:---:|
| 08-10-19 | Henry, Mustafa, Doanld | N\/A
| 15-10-19 | Everyone | Everyone except Vivek met over the weekend to discuss how to partition part 2 <br> Started draft of backlog and front end mockup. |
| 17-10-19 | Vivek, Donald, Riona | Met to review submission between project 2. Mustafa met with Donald to discuss his work beforehand, as he is unable to attend the meeting on discord.   |
| 22-10-19 | Everyone | Donald - Attended meeting to size backlog, started git setup, and stubbing out classes <br> Riona - Refining GUI mockup. UI investigation <br> Vivek - Working on UML with Andrew + attend meeting to prioritize backlog + refinement <br> Andrew - Working on UML with Vivek+ attend meeting to prioritize backlog + refinement <br> Mustafa - Glossary + UML investigation |
| 29-10-19 | Everyone | Donald - Created the mood history XML as well as some of the functionality (sorting algorithm) <br> Riona - Created XML for login and mainscreen and registration screen, also updated wiki <br> Vivek - Started working on the follower and following (not completed, work in progress) <br> Andrew - Looked over code, made notes of fixes that could be done <br> Mustafa - Did XML files for creating a mood event to a user, as well as some of the functionality for directing to new activities when certain parts of the add mood event are selected |
| 29-11-05 | Everyone except Riona| Donald - Stubbing out Firestore handler - prepopulate adapter to remote with test data. Parsing function for Firebase data, Search and filter for mood types in mood history. Unit test for FSH and other objects. <br> Vivek - Firestore remote initialized, tabbed list. <br> Mustafa - Fully implemented adding mood/date/time part. Toggle button for location on/off. Tests for XML <br> Andrew - Get/Check permission for GPS. Added map. 