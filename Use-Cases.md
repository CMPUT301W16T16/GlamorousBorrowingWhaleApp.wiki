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
Basic Flow: 1. System displays Equipment Manager’s item information, with the status of either available, bidded or borrowed and its description  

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
	2. Update some boolean value (isAvailable ?) which will determine if it’s shown in the search page or not  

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

**Searching**
*US 04.01.01 - As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all the keywords.*
Use Case Name: SearchForItem  
Participating Actors: Borrower   
Goal: Borrower searches for equipment with a set of keywords from all equipment not currently being borrowed  
Trigger: Borrower chooses the “Search” option in the main page  
Precondition: Borrower knows what keywords they will use in the search  
Postcondition: An arrayList of equipment is displayed to the borrower  
Basic Flow: 1. System prompts Borrower to enter keywords  
	2. Borrower enters any number of comma-separated keywords  
	3. System selects any equipment with any of the search terms from the saved file and displays them in ShowResults  

*US 04.02.01 - As a borrower, I want search results to show each thing not currently borrowed with its description, owner username and status.*
Use Case Name: ShowResults  
Participating Actors: Borrower  
Goal: View search results of all equipment not currently being borrowed based on the search completed in SearchForItem  
Trigger: Borrow chooses enter key on the keyboard after inputting keywords  
Precondition: Borrower has entered keywords  
Postcondition: All relevant equipment is displayed  
Basic Flow: 1. System displays any equipment with any of the search terms from the saved file  

**Bidding**
*US 05.01.01 - As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).*
Use Case Name: BidForItem  
Participating Actors: Borrower  
Goal: Bid for a piece of equipment with a monetary value (in dollars/hr)  
Trigger: Borrower chooses an item from the list in ShowResults  
Precondition:  
Postcondition: A bid is placed on the equipment  
Basic Flow: 1. System prompts Borrower to enter an amount for a bid  
	2. Borrower enters a bid amount and presses enter  
	3. System saves bid in file and adds the item to the list of things being bid on by the Borrower  

*US 05.02.01 - As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.*
Use Case Name: ViewBidsMade  
Participating Actors: Borrower  
Goal: Borrower can view the list of things they have bid on  
Trigger: Borrower chooses the “View bids” button on their profile page  
Precondition:  
Postcondition: All the Borrowers current bids are displayed  
Basic Flow: 1. System displays a list of all items (with descriptions, owner usernames and bid prices) the Borrower has a bid on  

*US 05.03.01 - As an owner, I want to be notified of a bid.*
Use Case Name: NotifyBid  
Participating Actors: Owner  
Goal: Notify the owner of some equipment when one of their items is bid on  
Trigger: Owner’s item is bid on  
Precondition: One of the Owner's pieces of equipment is bid on  
Postcondition: Owner has a notification telling them of the bid  
Basic Flow: 1. System notifies Owners account that something of theirs has been bid on  

*US 05.04.01 - As an owner, I want to view a list of my things with bids.*
Use Case Name: ViewBiddedItems  
Participating Actors: Owner  
Goal: Any owner can view a list of pieces of equipment that have been bid on  
Trigger: Owner chooses “View my equipment with bids” on their profile page  
Precondition:  
Postcondition: Owner knows which of their items have been bid on  

*Basic Flow: 1. System displays Owner’s items that have been bid on (based on some boolean value hasBid)
US 05.05.01 - As an owner, I want to view the bids on one of my things.*
Use Case Name: ViewItemsBid  
Participating Actors: Owner  
Goal: View the bid on a specific item (bidders username, price)  
Trigger: Owner chooses some items big from the ViewBiddedItems page  
Precondition:  
Postcondition: Owner knows the information of a particular bid  
Basic Flow: 1. System displays the bid selected with the item, price and bidders username along with an “Accept” and “Decline” button  

*US 05.06.01 - As an owner I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined).*
Use Case Name: AcceptBid  
Participating Actors: Owner  
Goal: Accept a user’s bid on a piece of equipment  
Trigger: Owner chooses “Accept” on the ViewItemsBid page  
Precondition:  
Postcondition: Bid is accepted and item is set to borrowed, bidder is notified of the change  
Basic Flow: 1. System sets the item to borrowed  
	2. System notifies bidder that the item is borrowed  
	3. System returns Owner to their ViewBiddedItems page  

*US 05.07.01 - As an owner, I want to decline a bid on one of my things.*
Use Case Name: DeclineBid  
Participating Actors: Owner  
Goal: Decline a user's bid on a piece of equipment  
Trigger: Owner chooses “Decline” on the ViewItemsBid page  
Precondition:  
Postcondition: Bid is declined and item is set to available, bidder is notified of the change  
Basic Flow: 1. System sets the item to available  
	2. System notifies bidder that the bid has been declined  
	3. System returns Owner to their ViewBiddedItems page  

**Borrowing**
*US 06.01.01 - As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.*
Use Case Name: ViewBorrowersBorrows  
Participating Actors:Borrower  
Goal: View a list of things that the borrower is borrowing, each with a description and owners username  
Trigger: Borrower chooses “View things I’m borrowing” on their profile page  
Precondition:  
Postcondition: Borrower knows what things they’re borrowing  
Basic Flow: 1. System displays a list of things listed as borrowing with the Borrowers username listed as the borrower  

*US 06.02.01 - As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.*
Use Case Name: ViewOwnersBorrows  
Participating Actors:Owner  
Goal: View a list of owners equipment that is being borrowed, each with a description and borrowers username  
Trigger:Owner chooses “View things being borrowed” on their profile page  
Precondition:  
Postcondition: Owner knows what of their equipment is being borrowed  
Basic Flow: 1. System displays a list of things listed as borrowing with the Owner’s username listed as the owner
Returning  

*US 07.01.01 - As an owner, I want to set a borrowed thing to be available when it is returned.*
Use Case Name: SetToAvailable  
Participating Actors: Owner  
Goal: Set a borrowed piece of equipment to available when it is returned  
Trigger: Owner chooses “Set to available” on the ViewOwnersBorrows page 
Precondition: Owner knows what item to set to available  
Postcondition: Borrowed item is set to available and will show up in the bid page  
Basic Flow: 1. Owner selects some equipment on the ViewOwnersBorrows page  
	2. System prompts Owner to set the equipment as available  
	3. Owner sets item to available  
	4. System sets boolean value isAvailable to True 
	5. System returns Owner to ViewOwnersBorrows page  

**Offline behavior**
*US 08.01.01 - As an owner, I want to define new things while offline, and push the additions once I get connectivity.
Use Case Name: OfflineAdditions*
Participating Actors: Owner  
Goal: List a new piece of equipment while offline and choose “Push additions” to add it to the list of equipment when online again  
Trigger: Owner chooses “Push additions” on their main page  
Precondition: Owner knows what equipment they’re going to add  
Postcondition: Owner has new equipment added to their profile, defined while they were offline  
Basic Flow: 1.[Offline] System prompts Owner to add a new item while offline  
	2. [Offline] Owner adds a new item, describing the sport, description and status of the piece of equipment  
	3. [Offline] Owner chooses “Save” button  
	4. [Offline] System saves the item offline  
	5. [Online] System prompts user to push the new addition  
	6. [Online] Owner selects “Push additions"
	7. [Online] System adds the new equipment to the list of the owners items  