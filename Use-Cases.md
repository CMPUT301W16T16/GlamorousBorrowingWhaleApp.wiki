#User Stories:

##Pieces of Equipment
###**US 01.01.01 **
As an owner of equipment, I want to add a piece of equipment into my list of owned equipment, each denoted with a clear, suitable description.

###**US 01.02.01 ** 
As an owner of equipment, I want to view a list of all my pieces of equipment, and their descriptions and statuses.

###**US 01.03.01 ** 
As an owner of equipment, I want to view one of my pieces of equipment, its description and status.

###**US 01.04.01 ** 
As an owner of equipment, I want to edit a piece of equipment in my list of owned equipment

###**US 01.05.01 ** 
As an owner of equipment, I want to delete a piece of equipment from my list of owned equipment

##Status 
###**US 02.01.01 **
As an owner or borrower of equipment, I want a piece of equipment to have a status of one of: available, bidded, or borrowed.

##User profile 
###**US 03.01.01 ** 
As a user, I want a profile with a unique username and my contact information.

###**US 03.02.01 ** 
As a user, I want to edit the contact information in my profile.

###**US 03.03.01 ** 
As a user, I want to, when a username is presented for a piece of equipment, retrieve and show its contact information.

##Searching 
###**US 04.01.01 ** 
As a borrower of equipment, I want to specify a set of keywords, and search for all pieces of equipment not currently borrowed whose description contains all the keywords.

###**US 04.02.01 ** 
As a borrower of equipment, I want search results to show each piece of equipment not currently borrowed with its description, owner username, and status.

##Bidding 
###**US 05.01.01 ** 
As a borrower of equipment, I want to bid for an available piece of equipment, with a monetary rate (in dollars per hour).

###**US 05.02.01 ** 
As a borrower of equipment, I want to view a list of pieces of equipment I have bidded on that are pending, each piece with its description, owner username, and my bid.

###**US 05.03.01 ** 
As an owner of equipment, I want to be notified of a bid.

###**US 05.04.01 ** 
As an owner of equipment, I want to view a list of my pieces of equipment with bids.

###**US 05.05.01 ** 
As an owner of equipment, I want to view the bids on one of my pieces of equipment.

###**US 05.06.01** 
As an owner of equipment, I want to accept a bid on one of my pieces of equipment, setting its status to borrowed. (Any other bids are declined.)

###**US 05.07.01 ** 
As an owner, I want to decline a bid on one of my pieces of equipment.

##Borrowing 
###**US 06.01.01 ** 
As a borrower of equipment, I want to view a list of pieces of equipment I am borrowing, each piece with its description and owner username.

###**US 06.02.01 ** 
As an owner of equipment, I want to view a list of my pieces of equipment being borrowed, each piece with its description and borrower username.

##Returning
###**US 07.01.01 ** 
As an owner of equipment, I want to set a borrowed piece of equipment to be available when it is returned.

##Offline behaviour
###**US 08.01.01 ** 
As an owner of equipment, I want to define new pieces of equipment while offline, and push the additions once I get connectivity.

**Things**  
*US 01.01.01 - As an owner, I want to add a thing in my things, each denoted with a clear, suitable description.*  
Use Case Name: AddItem  
Participating Actors: Equipment Manager  
Goal: Equipment Manager adds equipment to the list of their equipment, accompanied with a clear and suitable description  
Trigger: Equipment Manager chooses the Add button  
Precondition: Equipment Manager knows the information about the equipment they’re going to add  
Postcondition: On success, a new piece of equipment is added to Equipment Manager’s inventory  
Basic Flow: 1. System prompts Equipment Manager to fill in information about the equipment they’re adding (sport, item, status, and the item description)
	2. Equipment Manager fills in information
	3. Equipment Manager presses “Save” button
	4. System returns Equipment Manager to their account page with the new piece of equipment added to the list of Equipment Manager’s equipment  
*US 01.02.01 - As an owner, I want to view a list of all my things, and their descriptions and statuses.*  
Use Case Name: ViewList  
Participating Actors: Equipment Manager  
Goal: Equipment Manager sees the list of all their equipment along with descriptions and statuses  
Trigger: Equipment Manager chooses the View Account option  
Precondition:  
Postcondition: On success, Equipment Manager’s equipment information is displayed  
Basic Flow: 1. System displays Equipment Manager’s equipment information, each with the status of either available, bidded or borrowed, and their description  
*US 01.03.01 - As an owner, I want to view one of my things, its description and status.*  
Use Case Name: ViewOneItem  
Participating Actors: Equipment Manager  
Goal: Equipment Manager sees one individual item, along with its description and status  
Trigger: Equipment Manager chooses an item from the ViewList page  
Precondition:  
Postcondition: On success, the items information is displayed  
Basic Flow: 1. System displays Equipment Manager’s item information, with the status of either “Bidding” or “Borrowing” and its description  
*US 01.04.01 - As an owner, I want to edit a thing in my things.*  
Use Case Name: EditItem  
Participating Actors: Equipment Manager  
Goal: Equipment Manager changes the information or status of a piece of their equipment  
Trigger: Equipment Manager chooses the “Edit” option on the ViewOneItem page  
Precondition: Equipment Manager knows what they’re going to change about their piece of equipment  
Postcondition: On success, the items information has been changed  
Basic Flow: 1. System prompts Equipment Manager to edit the information about the equipment they’re adding (sport, item and the item description)  
	2. Equipment Manager changes some information  
	3. Equipment Manager presses “Save” button  
	4. System returns Equipment Manager to the items ViewOneItem page with the edits visible  
*US 01.05.01 - As an owner, I want to delete a thing from my things.*  
Use Case Name: DeleteItem  
Participating Actors: Equipment Manager  
Goal: Equipment Manager deletes the piece of equipment from the saved file  
Trigger: Equipment Manager chooses the “Delete” option on the ViewOneItem page  
Precondition:  
Postcondition: On success, the items information has been deleted from the saved file  
Basic Flow: 1. System removes the equipment entry from the saved file  
	2. System returns Equipment Manager to the ViewList page  

**Status**  
*US 02.01.01 - As an owner or borrower, I want a thing to have a status of one of: available, bidded or borrowed.*  
Use Case Name: SetStatus  
Participating Actors: EquipmentManager and User  
Goal: Give any item the status available, bidded or borrowed  
Trigger: “Save” button clicked in AddItem or EditItem  
Precondition: EquipmentManager knows what status they’re giving an item  
Postcondition: And item is saved with a corresponding status which will determine if it’s shown on the search page or not  
Basic Flow: 1. When the save button is pressed, take the status of an item and save it in a file  
	2. Update some boolean value (isAvailable ?) which will determine if it’s show in the search page or not  

**User profile**  
*US 03.01.01 - As a user, I want a profile with a unique username and my contact information.*  
Use Case Name: SetProfile  
Participating Actors: User  
Goal: Set up a profile with a unique username and a users contact information  
Trigger: User chooses the “Sign up” option on the login page  
Precondition: User knows a username and their contact information  
Postcondition: User now has a profile with a unique username and their contact information  
Basic Flow: 1. System prompts user to input a username and contact information (email address, phone etc)  
	2. User enters username and contact information  
	3. System checks that username is not already registered to another user  
	4. If the username is in use, system prompts user to input a new username  
	5. If the username is not in use, system prompts user to save their information  
	6. User saves their information  
*US 03.02.01 - As a user, I want to edit the contact information in my profile.*  
Use Case Name: EditProfile  
Participating Actors: User  
Goal: User edits the contact information their profile  
Trigger: User chooses ”Edit” button on their profile page  
Precondition: User knows what they’re going to edit their contact information to  
Postcondition: User’s contact information is changed to their new information  
Basic Flow: 1. System prompts user to input new contact information (email address, phone etc)  
	2. User enters new contact information  
	3. User presses “Save” button  
	4. System returns user to their profile page  
*US 03.03.01 - As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.*  
Use Case Name: GetProfile  
Participating Actors: User  
Goal: Access another users contact information by clicking their username  
Trigger: Click a username that is being presented as owner/bidder/borrower of some equipment  
Precondition:  
Postcondition:  
Basic Flow: 1. System displays a user profile complete with username and contact information (email address, phone etc) and a back button to return to the previous page  