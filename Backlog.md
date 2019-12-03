| ID  | Name | Points \(Hours\) | Acceptance Criteria        
|:---:|:---:|:---:|:---|
| X | Setup project on git | 1 | (X) Project has been uploaded to git  <br> (X) Project is run-able after pulling <br> (X) Gitignore has been updated to only contain compiler-able files |
| X | Setup Firestore | 3 | (X) Collection for defined moods <br> (X) Collection for users <br> (X) Collection for MoodEvents <br> (X) Collection for Permissions <br> (X) Collection for Subscriptions |
| X | Create mood object | 1 | (X) Has field for name <br> (X) Has field for colour <br> (X) Has getter functions |
| X | Create MoodEvent objects (Stub) | 3 | (X) Getter functions <br> (X) Setter functions <br> (X) Has description field <br> (X) Has photo attachment <br> (X) Has timestamp <br> (X) Has mood object <br> (X) Has geosat cords <br> (X) Has social situation (Enum) |
| X | Create permission object | 1 | (X) Has field for User A <br> (X) Has field for User B <br> (X) Has status for relationship (Enum) |
| X | Create follower object | 1 | (X) Has field for User A <br> (X) Has field for User B |
| X | Create user object | 1 | (X) Has field for username <br> (X) Has field for password <br> (X) Has field to confirm password <br> (X) Has error handling for invalid usernames <br> (X) Has error handling for invalid password <br> (X) Has error handling for password not matching password confirm |
| X | Mood + MoodEvent Testing | 2 | (X) Unit tests have been added for methods. <br> (X) Document methods |
| X | Permission + User + Follower Testing | 2 | (\_) Unit tests have been added for methods. <br> (\_) Document methods |
| X | Create FireStoreHandler Object (Stub) | 4 | (\_) Determine which methods are needed <br> (\_) Stub fetch functions for each collection <br> (\_) Stub parse function for filter on user <br> (\_) Stub parse function for filter on mood <br> (\_) Stub function for updating server for each collection <br> (\_) Create containers for all arraylists | 
| X | FirestoreHandler Testing | 6 | (\_) Unit tests have been added for methods. <br> (\_) Document methods |
| X | Front end mockup | 8 | (X) Create the xml files needed to support the GUI |
| X | Hook up firestore to project | 16 | (X) Is able to populate local app with remote <br> (X) Is able to upload changes to remote <br> (X) Version conflicts are dealt with accordingly |
| X | Front End Navigation | 8 | (X) Able to traverse between all desired menus <br> (X) Input fields are handled properly |
| X | Front End Information Rendering | 2 | (X) Able to pull data from the FirestoreHandler, and populate all tables |
| X | Front End Information Editing| 4 | (X) Editing an item in the front end modifies the item in the back end, and the remote <br> (X) Deleting an item in the front end deletes it on the remote |
| X | Polishing | X | (X) Fix any outstanding issues <br> (\_) Code conforms to desired standard <br> (X) Remove any bloat/unused code |
| X | TBD | X | (\_) TBD1 <br> (\_) TBD2 <br> (\_) TBD3 |