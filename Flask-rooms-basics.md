This application can be run using flask. Set the FLASK_APP to main.py and the start the server with flask run. 

The application will present a list of rooms as well as a wait list that can have patient information added to it. When a patient is added to a room they can then be moved to another room, moved from the wait list to a room or removed entirely. The rooms can also be closed so that a patient cannot be added. Comments can be added to each room/patient and will appear in a modal after clicking on its icon.

This is all saved/updated to the wait list and rooms json files.