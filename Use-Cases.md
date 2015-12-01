1) Add Item   
Participating Actors: Owner, System   
Goal: To successfully add an Item.   
Trigger: The Owner selects an option that creates an Item.   
Precondition:  
Postcondition: On success, the Item with user-specified properties is added to the Owner's Inventory.  
Basic Flow:  
 1. The System prompts the Owner for the Item's properties.   
2. The Owner specifies the Item's mandatory properties, which are:  
	*Name;  
	*Quantity;  
	*Quality (one of “excellent,” “good,” or “poor”);  
	*Category (one of 10 predefined categories);  
	*Privacy setting (one of “private” or “public”);  
	*Geolocation (latitude/longitude pair); and  
	*Comments (provided by the Owner).  
Optionally, the Owner may also upload Photos of the Item.  
3. Upon selecting Add, the System adds the Item, together with its properties, to the Owner's Inventory and uploads the Item to the server, if the Item is not private.   
4. The System returns the Owner to his/her Inventory.  
Exceptions: 2.0 If no geolocation is specified for the Item, then a default value will be assigned. 
2.1 Owner tries confirming details without filling in all the required information. 2.1.1 The System indicates that the Owner did not provide all the required information; the supplied information persists and the Owner may add more information and try adding the Item again. 2.1.2 The Owner may choose to enter correct information or cancel the entry. 2.2 The Photo size is too large (exceeds 65 536 bytes).  
2.2.1 The System indicates that the Owner selected a Photo that exceeds the maximum permissible Photo size   2.2.2 The Owner may delete any of the Item's Photos. 3.1 The Owner is not connected to the network. 3.1.1 The System informs the Owner that the Item will be uploaded to the server when the Owner next connects to the network; in the meantime, the Item is stored locally.  

Qualities: If the Owner is not connected to the network, the System will store the Item locally and push the Item to the network when the Owner next connects to it.  
Constraints: -Photos must be less than 65536 bytes.  
-All entries require a name, category, quantity, quality, privacy setting, geolocation, and Item comments.   
Includes:   
Extends: ViewInventory, EditItemPhoto Related Artifacts: US01.01.01, US01.03.01, US01.06.01, US01.07.01, US06.01.01, US06.03.01, US06.04.01, US09.01.01, US11.01.01, US11.03.01  

2) Edit Item  
 Participating Actors: Owner, System    
Goal: To successfully edit or delete an Item.     
Trigger: The Owner selects the option to edit an Item.  
 Precondition:    
Postcondition: On success, the Item's properties are updated or the Item is removed.  
Basic Flow:   
1. The System displays editable Item information to the Owner.  
2. The Owner may edit the Item's properties, delete the Item, or cancel the editing of the Item.  
3.1 On delete choice, the System prompts the Owner to confirm his/her choice.  
3.2 The System updates the Item. 4.1 The Owner confirms his/her choice to delete the Item. 5. The System returns the Owner to his/her Inventory.  
Exceptions:   
2.1 The Owner clears a required Item property without re-specifying it. 2.1.1 The System indicates that the Owner must specify all the required properties.  
2.1.2 The Owner may choose to provide the required information or cancel the edit. On cancelling, the Item retains its original properties. 2.2 The New Photo size is too large.  
2.2.1 The System indicates that the Owner has exceeded the maximum permissible photo size.  
2.2.2 The Owner may select the option to add or edit any of the Item's Photos. 3.1 The Owner is not connected to the network. 3.1.1 The System indicates that the Owner is not connected to the network and that his/her changes will be uploaded to the server when he/she next connects to the network; in the meantime, the changes are stored locally.  
Qualities: If the Owner is not connected to the network, the System will store the changes locally and push them to the network when he/she next connects to it.  
Constraints: -Photos must be less than 65536 bytes -All entries require a name, category, quantity, quality, privacy setting, geolocation, and Item comments.   
Includes:  
 Extends: ViewInventory   
Related Artifacts: US01.01.01, US01.03.01, US01.04.01, US01.05.01, US01.06.01, US01.07.01, US06.03.01, US06.04.01, US09.01.01, US11.04.01  

3) Edit Item Photo   
Participating Actors: Owner, System  
 Goal: To successfully remove an Item Photo receipt and replace it by a new one. Trigger: The Owner long clicks an Item Photo.  
Precondition:   
Postcondition: On success, the Owner either replaces the Item Photo receipt by a new Photo receipt or removes a Photo without replacing it.  
Basic Flow:  
 1. The System prompts the Owner to confirm his/her decision to remove the Photo.  
 2. The Owner confirms his/her decision to remove the Photo.  
 3. The System displays a list of Photos from the Owner’s device.  
 4. The Owner selects a Photo. 5. The System replaces the current Item Photo receipt by the Owner’s selected Photo.  
Exceptions:  
 3. The Owner’s phone does not have any available photos.   
3.1 The System displays a message indicating that the Owner does not have any pictures available and must have pictures in order to replace the current one.  
3.2 The System returns the Owner to the last activity.  
4. The Photo size is too large.  
4.1 The System indicates that the Owner has exceeded the maximum permissible photo size.  
4.2 The Owner may choose a different photo.  
4.3 The Owner does not choose a replacement Photo.  
Qualities:  
 Constraints: -Each Photo must be less than 65536 bytes.   
Includes:  
 Extends: Edit Item   
Related Artifacts: US06.01.01, US06.03.01, US06.04.01  

4) View Own Inventory  
 Participating Actors: Owner, System   
Goal: To successfully view the Owner's own Inventory.   
Trigger: The Owner navigates to his/her Inventory.   
Precondition:  
Postcondition: On success, the Owner navigates to his/her Inventory.  
Basic Flow:   
1. The System displays the Owner's Inventory.   
2. Within the Owner's Inventory, the Owner can browse his/her Items, add an Item, or edit an existing Item.  
Exceptions:   
1. In Step 1, if the Owner is not connected to the network, then the System displays a cached version of his/her Inventory, if one exists. If a cached version of the Owner's Inventory does not exist, then the System indicates that the Owner's Inventory cannot be displayed.
Qualities:  
 Constraints:   
Includes:  
Extends:  Add Item, Edit Item  
Related Artifacts: US01.02.01, US01.03.01, US09.03.01  

5) Add Account  
 Participating Actors: User, System   
Goal: To successfully create a User account.   
Trigger: The User enters a username in the login screen.  
Precondition:  
Postcondition: The System stores the User’s account information, Profile, and settings.  
Basic Flow:   
1. The System prompts the User to enter information to create his/her Profile; the only required information is the username and the User's e-mail address.  
 2. The User selects the option to create the Profile.  
 3. The System stores the User's account information, Profile, and settings, and directs him/her to the Home Screen.  
Exceptions:  
 1. In Step 1 and Step 2, if an account with the User's specified username already exists, the System logs the User in to the account specified by the username so that no new account will be created.   
2. In Step 1 and Step 2, if the User selects the option to proceed after entering a username that does not contain at least one letter, the System indicates that the User must enter a username that contains at least one letter.   
3. In Step 1 and Step 2, if the User is not connected to the network when selecting an option that furthers the creation of his/her account, the System informs the User that he/she needs to connect to the network before either logging in or creating an account.   
Qualities:  The User’s account is unique. The User will be able to edit non-unique account information whether or not the User is connected to the network.   
Constraints:  
-The User must be connected to the network for the account creation to ensure a unique username.   
 -The Profile photo must be less than 65536 bytes.   
-The User account must include username and e-mail address.  
 Includes:  
Extends:  Edit Profile  
Related Artifacts: US02.04.01   

6) Edit Friend List  
 Participating Actors: Owner, System   
Goal: To successfully add or remove a Friend.   
Trigger: The Owner selects the option to edit Friends.  
 Precondition: The Owner wants to add or remove a friend from their friends list. and Owner’s in “Friends” activity.   Postcondition: On success, owner will have added or removed a friend from their friends list.  
Basic Flow:  
 1. System displays friends list.   
2.1 Owner selects add friend   
2.2 Owner selects friend and then remove. 3.1 System prompts Owner for a username. 4.1 User enters a username. 5.1 On success, Owner and friend are no longer on each other's friends lists. 5.2 System adds Owner and friend to each other’s friends lists.  
Exceptions:   
5.1 Owner enters username that does not exist.   
5.1.1 System informs Owner that user does not exists.   
5.1.2 System prompts Owner for another username.
Qualities:   
Constraints:  
 Includes:   
Extends:  
 Related Artifacts: US02.01.02, US02.02.01, US02.03.01  

7 ) BrowseFriendsInventory Participating Actors: Borrower, System, Friends Goal: Browse or search the inventory of friends Trigger: Borrower is on a friend's inventory page. Precondition: Borrower wants to browse or search the inventory of friends. Only Items that are public will be viewable. Postcondition: On success, Borrower views their friends inventory.
Basic Flow: 1. System prompts Borrower for text query or to browse by category. 2.1 Borrower enters text query 2.2 Borrower selects category 3.1 System displays items from friends inventory that match text query. 3.2 Systems displays items from friends inventory that match category.
Exceptions: 3.1 Item cannot be found. 3.1.1 System tells user no matches are found. 3.2 Network is not available when searching for item 3.2.1 System displays items from a cached inventory of items from friends.
Qualities: Constraints: Includes: Extends: Related Artifacts: US03.01.01, US03.01.02, US03.01.03, US03.02.01, US09.03.01
8) ViewInventoryItem Participating Actors: Borrower, System, Friends Goal: To successfully view an Inventory Item Trigger: The Owner or Borrower selects an Inventory Item Precondition: The Owner or Borrower is viewing an Inventory List and wishes to view a particular Item Postcondition: The Owner or Borrower is taken to the Item’s informational screen
Basic Flow: 1. Owner or Borrower selects Item 2. The System displays the informational screen of the Item
Exceptions: 2.1 The Item has been deleted by the Owner 2.1.1 The System displays a message stating that the Item does not exist 2.2 The Item is private 2.2.1 The System displays a message stating that the Item is private
Qualities: Constraints: For successful viewing of the Item, the Item must exist and be public at the time the Owner or Borrower selects the item. Includes: Extends: Related Artifacts: US01.03.01
9) ViewInventoryItemPicture Participating Actors: Borrower, System, Friends Goal: View pictures of the Inventory Item Trigger: Owner or Borrower clicks to view pictures of the Item Precondition: Owner or Borrower is in the ViewInventoryItem screen Postcondition: The system displays a screen with the pictures of the Item is displayed
Basic Flow: 1. Owner or Borrower clicks to view pictures of the Item
Exceptions: 1. Picture has been deleted 1. The system displays a message stating that the picture has been deleted Qualities: Constraints: Includes: Extends: ViewInventoryItem Related Artifacts: US06.02.01
10) Login Participating Actors: User, System Goal: User successfully logs in to his/her account Trigger: Starting the app or logging out of an existing session Precondition: No User is signed in on local session Postcondition: The User is signed in, where all account preferences are applied
Basic Flow: 1. The User starts a new session in the app either by starting the app or logging out and then wishing to log in 2. The User enters his/her username and password 3. The User clicks Log In 4. System loads the User’s home screen of the app
Exceptions: 3. The User enters incorrect username and password combination 3. The System displays a message stating that the login information is incorrect
Qualities: Constraints: Includes: Extends: Related Artifacts:
11) ViewProfile Participating Actors: User, System Goal: Be able to see personal and other’s profile Trigger: User clicks photo of a person entry Precondition: User wants to view their profile. Postcondition: On success, a profile page will pop up to show to the user.
Basic Flow: 1. User clicks a user’s photo 2. System prompts a profile page for the user. 3. User can see the city, cell, age, email, photo, etc. in the profile page.
Exceptions: 1.1.1 User tries to clicks photo of a non friend entry while offline. 1.1.2 System prompts Owner, reminding of disabled network connection 1.1.3 User may try to get a network connection.
Qualities: Network is required only when tries to see non friend user’s profile. Constraints: Includes: View Friends Extends: Related Artifacts: US02.05.01
12) EditOwner’sProfile Participating Actors: Owner, System Goal: Be able to edit personal profile Trigger: Owner clicks his or her own photo Precondition: Owner has opened the main menu. Postcondition: On success, Owner’s profile will be updated
Basic Flow: 1. Owner clicks Owner’s photo 2. System prompts owner’s profile page for the Owner. 3. System close the profile page and return owner to the home screen.
Exceptions: 3. Owner makes changes in fields of interest and click update.(city, cell, age, comments, etc.) 3.1.1 Owner changes his/her profile photo with an oversized photo. 3.1.2 System warns the owner to discard the photo 3.1.3 Owner chooses another photo within size limit and update Or Owner chooses to not update profile photo. 3.1.4 System stops complain.
Qualities: Constraints: -Photo size limit 65536 bytes Includes Extends: Owner view his/her own profile Related Artifacts: US10.02.01
********** Distinguish between viewing a list of Trades and viewing a particular Trade **********
13) ViewOwner’sTrade Participating Actors: Owner, System Goal: Be able to view current and history trades Trigger: Owner clicks Trades button in the main menu Precondition: Owner wants to view their trades. Postcondition: On success, Owner will be able to view his/her trades(current/past)
Basic Flow: 1. Owner clicks Trades 2. System prompts owner’s a trades page showing all the trades owner has. 3. Owner browse trades by category(choose past or current) 4. Owner selects a specific trade that he/she wants to see detail 5. System prompts a trade detail popup window to the owner 6. Owner can view the trade in detail
Exceptions: Qualities: Constraints: Includes: Extends: Related Artifacts: US04.08.01 US04.09.01, US04.12.01
14) Edit/Delete owner’s pending trade Participating Actors: Owner, borrower, System Goal: Be able to edit/delete pending trades Trigger: Owner clicks Pendings in the main menu. Precondition: Owner has opened the main menu. Postcondition: On success, Owner will be able to edit or delete his/her pending trades
Basic Flow: 1. Owner clicks Pendings 2. System prompts owner’s a Pendings page showing all the pending trades owner has. 3. Owner browse pending trades and decide which one he/she wants to edit or delete 4. System prompts a popup window for details of the pending trade to the owner 5. Owner can edit the pending trade or choose to delete the trade 6. System records the updated trade information or remove the trade from the pending entries if the user clicks delete. System sends information to borrower. 7. Borrower gets pending info that the trade has been updated or canceled by the owner.
Exceptions: 6.1.1 System fails to update or delete the trade information on the server due to network issue. So borrower does not receive updates immediately. 6.1.2 Owner eventually gets a network connection. 6.1.3 System sends the updates or deletes data immediately afterwards.
Qualities: Constraints: Need network connection. Includes: Extends: View owner’s trades Related Artifacts: US04.05.01 US04.06.01
15) ViewFriends Participating Actors: Owner, System Goal: Be able to view owner’s friend list Trigger: Owner clicks Friends in the main menu. Precondition: Owner has opened the main menu. Postcondition: On success, Owner will be able to view all friends of his/her.
Basic Flow: 1. Owner clicks Friends 2. System prompts owner’s a Friends page showing all the friends of owner 3. Owner browse the friends list shown in the view.
Exceptions: 3.1.1 Owner has no friend in the list to browse
Qualities: Constraints: None Includes: Extends: Related Artifacts:
16) BorrowerProposesTradewithOwner Participating Actors: Owner, Borrower, System Goal: Borrower being able to open and complete a trade with Owner Trigger: Borrower clicks trade in the item view Precondition: Borrower under item view and wants to open a trade with the owner for that item. Postcondition: On success, a trade between borrower and owner can be completed
Basic Flow: 1. Borrower clicks trade in the item view 2. System prompts Borrower’s a trade detail popup window with information needed to be edited by the borrower. 3. Borrower enters information (what to trade for the item, quantity, comments etc )and confirm. 4. System saves the record and upload to the server and send pending trade info to the owner 5. Owner gets online and receives the pending trade.Decide accept or reject 5.1 Owner accept the trade request 5.2 Owner reject the trade request 5.3 Owner starts a counter trade request with additional information(select item from borrower he/she wants for trade; comments) entered and sends to borrower. 6. System saves the record and upload to the server and send pending info to the borrower 6.1 Trade succeed. System automatically send emails about all the information of the trade to borrower and owner 6.2 Trade failed. System send pending info to borrower, noticing borrower trade is not succeed 6.3 Counter trade starts. System send pending info to borrower. 7.1 Borrower and Owner both receive email that confirming trade succeed and information regarding the trade detail 7.2 Borrower receives pending info that trade failed 7.3 Borrower receives pending info about counter trades requested by the owner. 7.3.1 Borrower accepts the counter trades request 7.3.2 Borrower rejects the counter trades request 8.3.1 Counter trades succeed. System automatically send emails about all the information of the trade to borrower and owner 8.3.2 Counter trades failed. System send pending info to the owner that the counter trade is failed 9.3.2 Owner get pending info telling him/her the counter trades failed.
Exceptions: 4.1.1 System can’t send pending info to owner because borrower didn’t get an internet connection 4.1.2 Borrower will eventually get online 4.1.3 System will send the info to owner as long as borrower gets online otherwise never 5. The Owner accepts a Trade for the Item with a different Borrower, thereby deleting all other pending Trades for that Item (from both the Owner's and Borrowers' records). 5.1.1.1 Owner fails to accept the request because borrower changed his mind that he canceled the trade before owner clicks accept 5.1.1.2 System warns the owner and automatically close the trade 5.3.1.1 Owner enters a good he wants for counter trades but borrower does not have that good 5.3.1.2 System warns the owner 5.3.1.3 Owner choose a item that borrower has or give up the counter trades
Qualities: Constraints: Intermediate Both owner and borrower must have a good internet connection Includes: Extends: View Inventory Items Related Artifacts: US04.01.01 US04.02.01 US04.03.01 US04.04.01 US04.07.01 US06.04.01 US09.02.01
17) Owner Configures Image Preferences Participating Actors: Owner, System Goal: Be able to enable/disable image downloading Trigger: Owner clicks the setting icon in the main menu Precondition: Owner has opened the main menu. Postcondition: On success, Owner will be able to enable or disable image downloading option
Basic Flow: 1. Owner clicks setting icon 2. System prompts owner’s a configuration page including image downloading option 4. System saves owner’s updated setting and enable or disable image downloading of the system
Exceptions: 3. Owner choose enable or disable for the option and choose(click) update.
Qualities: Constraints: Includes: Extends: Related Artifacts: US06.05.01 US10.01.01
18) OwnerSearchesForBorrower Participating Actors: Owner, Borrower, System Goal: Owner successfully finds link to Borrower’s profile Trigger: Owner clicks Find a Person either on his/her own profile or in the home screen of the app Precondition: Postcondition:
Basic Flow: 1. The Owner clicks Find a Person either on his/her own profile or in the home screen of the app 2. A successful search returns all Users who match the name or username criteria specified by the Owner
Exceptions: 1. If the search is unsuccessful--that is, no Users are returned from the search--then the System displays a message stating that no results were found 2. The System displays a search bar that prompts the Owner to enter the name or username of the person for whom he/she is searching (the Owner specifies whether the search is being done by name or by username)
Qualities: Constraints: Includes: Extends: Related Artifacts: US02.01.01
19) OwnerSelectsBorrowerFromSearch Participating Actors: Owner, Borrower, System Goal: Owner selects Borrower from list of Users returned from Find a Person search, and the system navigates to this User’s profile Trigger: Owner clicks on User’s profile Precondition: Successful OwnerSearchesForBorrower, which displays a link to at least one User Postcondition: Owner views the User’s profile
Basic Flow: 1. Owner selects displayed profile of User 2. The System navigates to this User’s profile
Includes: Exceptions: Qualities: Constraints: Extends: OwnerSearchesForBorrower Related Artifacts: US02.01.01
20) OwnerSearchesUniversalInventory Participating Actors: Owner, System Goal: Owner performs a search in the universal inventory for a particular Item Trigger: On the home screen of the app, the Owner selects the option to perform a universal inventory search Precondition: Postcondition:
Basic Flow: 1. On the home screen of the app, the Owner selects the option to perform a universal inventory search 2. The System displays a search screen with optional categories to help narrow the search 3. A successful search returns all relevant Items
Exceptions: 3. If the search is unsuccessful--that is, no Items are returned--then the system displays a message stating that no results were found
Qualities: Constraints: Includes: Extends: Related Artifacts: US11.02.01, US 11.03.01 Notes: To view an Item, see ViewInventoryItem
21) OwnerSearchesPersonalInventory Participating Actors: Owner, System Goal: Owner performs a search in his/her personal inventory for a particular Item Trigger: Owner clicks to view his/her own inventory Items in his/her profile Precondition: Postcondition:
Basic Flow: 1. Owner clicks to view his/her own inventory Items in his/her profile 2. The System displays a list of all inventory Items for the Owner
Exceptions: 2. If the Owner has no inventory Items, the System will display a message stating that there are no Items
Qualities: Constraints: Includes: Extends: Related Artifacts: Notes: To view an Item, see ViewInventoryItem
************************* NEW PROJECT PART 5 REQUIREMENTS **************************
Notes for Use Case 22: We should define and include Trade Status (with statuses of, for example, "in-progress" or "complete") as an attribute of a Trade for a particular Item, which should also be viewable by selecting an Item (i.e., outside the Trade screen, which would impact Use Case #8, ViewInventoryItem). We should also decide on what type of Trade data should be displayed to the Owner in the dialogue box referenced below (which may not end up being a dialogue box in the final release). Finally, we should consider integrating this use case with that of UC2, EditInventoryItem.
22) CompletedTrade Participating Actors: Owner, Borrower, System Goal: The Owner updates his/her Item's Trade Status to "complete" upon the Borrower's returning of the Owner's Item. Trigger: The Owner long-clicks one of his/her Items from his/her Trades, which displays a dialogue box of the selected Item's Trade data. Precondition: The Owner long-clicks one of his/her Items from his/her Trades, which displays a dialogue box of the selected Item's Trade data. Postcondition: The selected Item's Trade Status is modified or unchanged.
Basic Flow: The Owner may begin to modify data using Option A or Option B:
OPTION A
A1. The Owner selects the Trade screen from any read-only screen in the app, such as the Home Screen. A2. The Owner long-clicks an Item in the Trade screen. Then, proceed to step 3 below.
OPTION B
B1. The Owner selects the Inventory screen from any read-only screen in the app, such as the Home Screen. B2. The Owner long-clicks an Item in the Inventory screen. Then, proceed to step 3 below.
1. A dialogue box of the selected Item's Trade data is displayed to the Owner. 4.0 The Owner may modify the Trade data of the Item. 4.1 If the Owner modifies the Trade Status of the Item, then a group of two radio buttons appears which requires the Owner to specify the privacy of the Item.
2. The Owner may click Save or Cancel to, respectively, commit the changes that he/she made or to abort the committing of those modifications.
3. The Owner is returned to the last screen.
Exceptions: 2.1 If the Trade list is empty, then the Owner cannot modify any of his/her Trade data. 2.2 If the Owner is offline, he/she will be supplied with a cached list of his/her Trades. 3. If the Owner is offline, he/she will be supplied with cached Trade data pertaining to the selected Item. 5. If the Owner is offline and clicks Save, his/her modifications will be stored in the server when the Owner next connects to the network.
Qualities: Constraints: Includes: UC2, EditInventoryItem; UC8, ViewInventoryItem; UC13, ViewOwner’sTrade Extends: Related Artifacts: US04.10.01
Notes for Use Case 23*: Add Acceptor and Proposer to the glossary. Combine with UC16.
23*) TradesInProgress Participating Actors: Owner, Borrower, System Goal: For each accepted Trade, the System updates the Trade Status to "in-progress" for both the Owner and Borrower of the Traded Item. Trigger: A Trade for an Item is accepted by the Owner or the Borrower of the Item. Precondition: A Trade for an Item is accepted by the Owner or the Borrower of the Item; the Trade Status is neither "complete" nor "in-progress." Postcondition: The Trade Status for the Traded Item is set to "in-progress."
Basic Flow: 1. Upon the accepting of a Trade by either the Owner or Borrower, the System updates the Trade Status of the Traded Item to "in-progress."
Exceptions: 1.1 If the User who accepts the Trade (the "Acceptor") is online and the User who proposed the Trade (the "Proposer") is offline, then the server is updated with the new Trade Status and the Proposer's Trade Status will be updated when he/she next connects to the network. 1.1.1 [What about when the Proposer, who sees the Trade as pending, wishes to edit the newly-accepted Trade?] 1.2 If the Acceptor of the Trade is offline and the Proposer of the Trade is online, then the server will be updated with the new Trade Status when the Acceptor next connects to the network and the Acceptor's offline session will enforce the new Trade Status. 1.2.1 [What about when some User, who sees that the Traded Item is still available, proposes a Trade for this Item (consider the quantity of the Item)? What about when the Proposer, who sees the Trade as pending, wishes to edit the newly-accepted Trade?]
Qualities: Constraints: Includes: Extends: UC16, BorrowerProposesTradewithOwner Related Artifacts: US04.11.01, US09.02.01
******* Combine with UC13??? View list of Trades?? ********** US04.12.01 [must] As an owner or borrower, I should be able to browse in-progress trades, and complete trades. 23**) Participating Actors: Goal: Trigger: Precondition: Postcondition:
Basic Flow: 1.
Exceptions:
Qualities: Constraints: Includes: Extends: Related Artifacts:
23) Obtain User's Geolocation with GPS Participating Actors: User, System Goal: To obtain and set the User's geolocation. Trigger: In a screen with geolocational criteria, the User selects an option for the application to retrieve his/her geolocation. Precondition: Postcondition:
Basic Flow: 1. The application obtains the User's geolocation and stores it internally. 2. The System displays the latitude-longitude pair of the retrieved geolocation.
Exceptions: 1.2.1 In Step 1, if the application does not have permission to retrieve the User's geolocation, then the retrieval of the User's geolocation is aborted and the System displays an error message to the User stating that his/her geolocation could not be obtained. This use case ends. 1.2.2 In Step 1, if the retrieval of the User's geolocation times out (be it resulting from network issues or otherwise), then the System displays an error message to the User stating that his/her geolocation could not be obtained. This use case ends.
Qualities: Constraints: The retrieval of the User's geolocation times out after 10 seconds. Includes: Extends: Related Artifacts: US11.03.01
24) View Top Traders
Participating Actors: User, System
Goal:  To view the Top Traders in Smart Trader.
Trigger: The User selects the option to view the Top Traders (e.g., from the Main Menu).
Precondition:  
Postcondition: The System displays a list of the Top Traders.
Basic Flow:
1. The System displays a list of the Top Traders in Smart Trader.
Exceptions:
1. In Step 1, if the User is not connected to the network, then the System indicates that the Top Traders could not be loaded.
2. In Step 1, if there does not exist a Top Trader in Smart Trader, then the System indicates that no Users are Top Traders.
Qualities: 
Constraints:  -The User must be connected to the network to execute the Main Flow.
Includes: 
Extends: 
Related Artifacts: US12.01.01

25) Clone Item
Participating Actors: User, Owner, System
Goal:  To clone an Item.
Trigger: The User chooses the option to clone an Owner's Item when viewing an Item.
Precondition:  The Item to clone either belongs to the User (the User is the Owner) or the Item belongs to an Owner, who isn't the User, and the Item is not private.
Postcondition: A Clone of the Item that the User chose to clone is added to his/her Inventory.
Basic Flow:
1. The System prompts the User to add the Item, with the default properties' being those of the Item to clone, as per the use case Add Item.
2. Upon success of the Add Item use case, the System adds the Clone to the User's Inventory.
Exceptions:
1. If the Item is no longer in the Owner's possession when the User adds the Clone, then the Photos, if any, will not be cloned with the Item.

Qualities: 
Constraints:  The Constraints are the same as those of the use case Add Item.
Includes: 
Extends:  Add Item, View Item
Related Artifacts: US13.01.01