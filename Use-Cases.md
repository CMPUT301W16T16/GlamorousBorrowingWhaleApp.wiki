**Things**  
*US 01.01.01 - As an owner, I want to add a thing in my things, each denoted with a clear, suitable description.*  
Use Case Name: AddEquipment  
Participating Actors: Owner  
Goal: Owner adds equipment to the list of their equipment, accompanied with a clear and suitable description  
Trigger: Owner chooses the Add button  
Precondition: Owner knows the information about the equipment they’re going to add  
Postcondition: On success, a new piece of equipment is added to Owner's inventory  
Basic Flow: 1. System prompts Owner to fill in information about the equipment they’re adding (sport, item, status, and the item description)  
	2. Owner fills in information  
	3. Owner presses “Save” button  
	4. System returns Owner to their ViewOwnedEquipment page with the new piece of equipment added to the list of Owner's equipment  

*US 01.02.01 - As an owner, I want to view a list of all my things, and their descriptions and statuses.*  
Use Case Name: ViewOwnedEquipment  
Participating Actors: Owner  
Goal: Owner sees the list of all their equipment along with descriptions and statuses  
Trigger: Owner chooses the View Account option  
Precondition:  
Postcondition: On success, Owner’s equipment information is displayed  
Basic Flow: 1. System displays Owner’s equipment information, each with the status of either available, bidded or borrowed, and their description  

*US 01.03.01 - As an owner, I want to view one of my things, its description and status.*  
Use Case Name: ViewItemDescription  
Participating Actors: Owner  
Goal: Owner sees one individual item, along with its description and status  
Trigger: Owner chooses an item from the ViewOwnedEquipment page  
Precondition:  
Postcondition: On success, the items information is displayed  
Basic Flow: 1. System displays Owner’s item information, with the status of either available, bidded or borrowed and its description  

*US 01.04.01 - As an owner, I want to edit a thing in my things.*  
Use Case Name: EditItem  
Participating Actors: Owner   
Goal: Owner changes the information or status of a piece of their equipment  
Trigger: Owner chooses the “Edit” option on the ViewOneItem page  
Precondition: Owner knows what they’re going to change about their piece of equipment  
Postcondition: On success, the items information has been changed  
Basic Flow: 1. System prompts Owner to edit the information about the equipment they’re adding (sport, item and the item description)  
	2. Owner changes some information  
	3. Owner presses the "Save" button  
	4. System returns Owner to the items ViewOneItem page with the edits visible  

*US 01.05.01 - As an owner, I want to delete a thing from my things.*  
Use Case Name: DeleteEquipment  
Participating Actors: Owner  
Goal: Owner deletes the piece of equipment from the saved file  
Trigger: Owner chooses the trash can option on the ViewOneItem page  
Precondition:  
Postcondition: On success, the items information has been deleted from the saved file  
Basic Flow: 1. System removes the equipment entry from the saved file  
	2. System returns Owner to the ViewOwnedEquipment page  

**Status**  
*US 02.01.01 - As an owner or borrower, I want a thing to have a status of one of: available, bidded or borrowed.*  
Use Case Name: ItemStatus  
Participating Actors: Owner and User  
Goal: Give any item the status available, bidded or borrowed  
Trigger: Any change in status on the ViewOneItem page or adding an item (set status to available) or marking an item as returned/borrowed  
Precondition: Owner knows what status they’re giving an item  
Postcondition: And item is saved with a corresponding status which will determine if it’s shown on the search page or not  
Basic Flow: 1. When the save button is pressed, take the status of an item and save it in a file  
	2. Update some boolean value (isAvailable) which will determine if it’s shown in the search page or not  

**User profile**  
*US 03.01.01 - As a user, I want a profile with a unique username and my contact information.*  
Use Case Name: UserContactInfo  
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
        7. System sends user to the Home page  

*US 03.02.01 - As a user, I want to edit the contact information in my profile.*  
Use Case Name: EditUserContactInfo  
Participating Actors: User  
Goal: User edits the contact information their profile  
Trigger: User chooses ”Edit” button in the persistent menu  
Precondition: User knows what they’re going to edit their contact information to  
Postcondition: User’s contact information is changed to their new information  
Basic Flow: 1. System prompts user to input new contact information (email address, phone etc)  
	2. User enters new contact information  
	3. User presses “Save” button  
	4. System returns user to their profile page  

*US 03.03.01 - As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.*  
Use Case Name: ShowContactInfo  
Participating Actors: User  
Goal: Access another users contact information by clicking their username  
Trigger: Click a username that is being presented as owner/bidder/borrower of some equipment  
Precondition:  
Postcondition:  
Basic Flow: 1. System displays a user profile complete with username and contact information (email address, phone etc) in a popup (user exits this page by pressing anywhere outside the popup)  

**Searching**  
*US 04.01.01 - As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all the keywords.*  
Use Case Name: SearchEquipmentKeywords  
Participating Actors: Borrower   
Goal: Borrower searches for equipment with a set of keywords from all equipment not currently being borrowed  
Trigger: Borrower chooses the “Search” option in the main page  
Precondition: Borrower knows what keywords they will use in the search  
Postcondition: An ListView of equipment is displayed to the borrower  
Basic Flow: 1. System prompts Borrower to enter keywords  
	2. Borrower enters any number of comma-separated keywords  
	3. System selects any equipment with any of the search terms from the saved file and displays them in SearchUnborrowedEquipment  

*US 04.02.01 - As a borrower, I want search results to show each thing not currently borrowed with its description, owner username and status.*  
Use Case Name: SearchUnborrowedEquipment  
Participating Actors: Borrower  
Goal: View search results of all equipment not currently being borrowed based on the search completed in SearchEquipmentKeywords  
Trigger: Borrow chooses enter key on the keyboard after inputting keywords  
Precondition: Borrower has entered keywords  
Postcondition: All relevant equipment is displayed  
Basic Flow: 1. System displays any equipment with any of the search terms from the saved file  

**Bidding**  
*US 05.01.01 - As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).*  
Use Case Name: Bid  
Participating Actors: Borrower  
Goal: Bid for a piece of equipment with a monetary value (in dollars/hr) and number of hours  
Trigger: Borrower chooses an item from the list in SearchUnborrowedEquipment  
Precondition:  
Postcondition: A bid is placed on the equipment  
Basic Flow: 1. System prompts Borrower to enter an amount of money and time for a bid  
	2. Borrower enters a bid amount and presses "Bid"  
	3. System saves bid in file and adds the item to the list of things being bid on by the Borrower  

*US 05.02.01 - As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.*  
Use Case Name: ViewMyBids  
Participating Actors: Borrower  
Goal: Borrower can view the list of things they have bid on  
Trigger: Borrower chooses the “My Bids” button on their Home page  
Precondition:  
Postcondition: All the Borrowers current bids are displayed  
Basic Flow: 1. System displays a list of all items (with descriptions, owner usernames and bid prices) the Borrower has a bid on  

*US 05.03.01 - As an owner, I want to be notified of a bid.*  
Use Case Name: NidNotification  
Participating Actors: Owner  
Goal: Notify the owner of some equipment when one of their items is bid on  
Trigger: Owner’s item is bid on  
Precondition: One of the Owner's pieces of equipment is bid on  
Postcondition: Owner has a notification telling them of the bid  
Basic Flow: 1. System changes colour of "My Stuff" button on homepage and
            2. Owner chooses "My Stuff"
            3. System takes Owner to "Incoming Bids" page where the new bid has been highlighted
            4. Once the user has clicked on the new bid and gone to its page, all buttons are unhighlighted ("My Stuff" and the bid on the Incoming Bids page) 

*US 05.04.01 - As an owner, I want to view a list of my things with bids.*  
Use Case Name: ViewBidsOnMyEquipmentList  
Participating Actors: Owner  
Goal: Any owner can view a list of pieces of equipment that have been bid on  
Trigger: Owner chooses “My Stuff” on their profile page and swipes right to the "Incoming Bids" page  
Precondition:  
Postcondition: Owner knows which of their items have been bid on  
Basic Flow: 1. System displays Owner’s items that have been bid on in a ListView (based on some boolean value hasBid)

*US 05.05.01 - As an owner, I want to view the bids on one of my things.*  
Use Case Name: ViewBidsOnMyEquipment  
Participating Actors: Owner  
Goal: View the bid on a specific item (bidders username, price, time etc)  
Trigger: Owner chooses some items bid from the ViewBidsOnMyEquipmentList page  
Precondition:  
Postcondition: Owner knows the information of a particular bid  
Basic Flow: 1. System displays the bid selected with the item, price and bidders username along with an green check mark button to accept and red x button to decline  

*US 05.06.01 - As an owner I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined).*  
Use Case Name: AcceptBid  
Participating Actors: Owner  
Goal: Accept a user’s bid on a piece of equipment  
Trigger: Owner chooses the accept symbol on the ViewBidsOnMyEquipment page  
Precondition:  
Postcondition: Bid is accepted and item is set to borrowed, bidder is notified of the change(?)  
Basic Flow: 1. System sets the item to borrowed  
	2. System notifies bidder that the bid has been accepted  
	3. System returns Owner to their ViewBidsOnMyEquipmentList page  

*US 05.07.01 - As an owner, I want to decline a bid on one of my things.*  
Use Case Name: DeclineBid  
Participating Actors: Owner  
Goal: Decline a user's bid on a piece of equipment  
Trigger: Owner chooses “Decline” on the ViewBidsOnMyEquipment page  
Precondition:  
Postcondition: Bid is declined and item is set to available, bidder is notified of the change(?)  
Basic Flow: 1. System sets the item to available  
	2. System notifies bidder that the bid has been declined  
	3. System returns Owner to their ViewBidsOnMyEquipmentList page  

**Borrowing**  
*US 06.01.01 - As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.*  
Use Case Name: ViewBorrowingIn  
Participating Actors: Borrower  
Goal: View a list of things that the borrower is borrowing, each with a description and owners username  
Trigger: Borrower chooses “My Bids” on their profile page  
Precondition:  
Postcondition: Borrower knows what things they’re borrowing  
Basic Flow: 1. System displays a list of things listed as borrowing with the Borrowers username listed as the borrower  

*US 06.02.01 - As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.*  
Use Case Name: ViewBorrowingOut  
Participating Actors: Owner  
Goal: View a list of owners equipment that is being borrowed, each with a description and borrowers username  
Trigger: Owner chooses “My Stuff” on their profile page  
Precondition:  
Postcondition: Owner knows what of their equipment is being borrowed  
Basic Flow: 1. Owner swipes left from the "My Items" page to a "My Borrowed Items" page  
            2. System displays a list of all items currently being borrowed from the Owner  

**Returning**  
*US 07.01.01 - As an owner, I want to set a borrowed thing to be available when it is returned.*  
Use Case Name: SetAvailable  
Participating Actors: Owner  
Goal: Set a borrowed piece of equipment to available when it is returned  
Trigger: Owner chooses “Returned” on the ViewBorrowingOut page 
Precondition: Owner knows what item to set to available  
Postcondition: Borrowed item is set to available and will show up in the bid page  
Basic Flow: 1. Owner selects some equipment on the ViewBorrowingOut page  
	2. System prompts Owner to set the equipment as available in a popup ("Set as returned? Y/N")  
	3. Owner selects "Yes"  
	4. System sets boolean value isAvailable to True 
	5. System returns Owner to ViewOwnersBorrows page  

**Offline Behaviour**  
*US 08.01.01 - As an owner, I want to define new things while offline, and push the additions once I get connectivity.*  
Use Case Name: DefineEquipmentOffline  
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