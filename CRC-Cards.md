# CRC Cards

## Listing

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores campsite name, address, description, and maximum occupancy <br>Stores photos (Base64, the first is the cover photo), tags, and geolocation <br>Stores campsite rules and whether entrants must accept them before booking <br>Stores the average rating and number of reviews <br>Stores the owner of the campsite (owner ID and name) | Lottery <br>Profile <br>Reservation|

## Lottery

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores a title, the reservable dates, and the application window (start and end) <br>Stores a list of campsites in the lottery <br>Stores a waiting list of profiles for waiting entrants <br>Stores a selected list of profiles for winning entrants <br>Stores the waitlist capacity and the number of winners to draw <br>Adds an entrant to the waiting list | Listing <br>Profile |

## Profile

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores profile pic, name, email and phone number <br>Stores device id, which is also the document ID <br>Stores whether the user wants notifications | Listing <br>Lottery <br>Chat <br>Reservation|

## Reservation

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores reservation dates, campsite, and reserver | Listing <br>Profile|

## LogEntry

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores the log ID, timestamp, sender (System or Owner Email), recipient (User Email), message content, and log type (Notification/Message) | Profile <br>Chat <br>NotificationManager|

## Chat

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores a list of log entries of type message, oldest to most recent | Profile <br>LogEntry |

## NotificationManager

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Generates LogEntry objects for Joined, Won, Loss, Reservation Confirmed notifications <br>Triggers SMS alerts to all registrants when a lottery is cancelled <br>Displays push notifications (e.g., "You won the Pine Valley Retreat lottery!") | LogEntry <br>DatabaseModel <br>Profile |

## Notifications                                                                                                                                                                           
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Stores the sender ID and a list of recipient IDs <br>Stores the notification type (wonLottery, lostLottery, reserveConfirm, reserveCancel, ownerNotif) <br>Stores the subject and message <br>Stores the related lottery ID and reservation ID <br>Stores the time it was sent| Profile <br>Lottery <br>Reservation |                      
                                                                                                                                                                                             
## Message                                                                                                                                                                                 
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Stores the message text <br>Stores the sender ID and receiver ID <br>Stores the time it was sent | Chat <br>Profile |                                                                    
                                                                                                                                                                                             
## MessageScreenViewModel                                                                                                                                                                  
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Finds the Chat between an owner and an entrant, or creates one if none exists <br>Listens for new messages in the Chat, oldest to most recent <br>Sends a Message and adds it to the Chat <br>Gets the name of a profile in the Chat | DatabaseModel <br>Chat <br>Message <br>Profile |                                        

## DatabaseModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Contains an instance of the Firebase database <br>Stores a local copy of each collection (Listings, Lotteries, Profiles, Reservations, LogEntries, Chats) <br>Listens for changes in these collections and updates the local copy | Listing <br>Lottery <br>Profile <br>Reservation <br>LogEntry <br>Chat |

## ProfileCreatingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Reads the device id <br>Checks whether the device already has a profile <br>Creates a profile and stores it in the Profile collection | DatabaseModel <br>Profile|

## ListingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives screens ability to view Listings <br>Gives screens ability to view details about a certain Listing <br>Shows a Listing's availability by checking the Lotteries collection | DatabaseModel <br>Listing <br>Lottery |

## ReservationViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives screens ability to view all Reservations or just current, past, or cancelled ones for a particular entrant or listing | DatabaseModel <br>Reservation <br>Listing <br>Profile |

## UserListingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Adds ability to search for listings based on filters <br>Adds ability to rate a certain listing | DatabaseModel <br>Listing <br>Lottery |

## UserCampsiteSearchViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Filters all Listings by keyword, location, and selected dates <br>Tracks which dates the entrant is searching against | DatabaseModel <br>Listing <br>Lottery |

## UserProfileViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Loads the user's profile <br>Validates and saves changes to name, email and phone number <br>Changes the profile picture <br>Turns notifications on or off <br>Deletes the profile and removes the user from every lottery waitlist | DatabaseModel <br>Profile <br>Lottery |

## UserSignUpViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ProfileCreatingViewModel <br>Signs in returning devices automatically <br>Holds and validates the sign up form <br>Creates the user's profile from the form | ProfileCreatingViewModel <br>Profile |

## UserLotteryViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives user screens ability to view Lotteries, separating current Lotteries and won Lotteries <br>Gives user screens ability to change application status of current Lotteries | DatabaseModel <br>Listing <br>Lottery <br>Profile |

## UserReservationsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ReservationsViewModel <br>Allows user screens to cancel a reservation | ReservationsViewModel <br>Reservation <br>Listing <br>Profile |

## UserWonBookingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ListingViewModel <br>Based on a won lottery and a campsite in that lottery, provide dates available for reservation <br>Create a reservation based on selected dates <br>Lets an entrant decline a won offer | ListingViewModel <br>Listing <br>Lottery <br>Reservation <br>Profile |

## UserWonSelectionViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Looks up a won lottery's date range and the listings tied to it <br>Formats a lottery's dates for display | DatabaseModel <br>Listing <br>Lottery |

## UserChatViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Based on a reservation, show messages from the owner of the campsite | DatabaseModel <br>Reservation <br>Profile <br>Chat <br>LogEntry |

## UserCampsiteDetailsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ListingViewModel <br>Loads a single Listing's details and its associated lottery cards for a given date range <br>Lets an entrant select and join a lottery | ListingViewModel <br>Listing <br>Lottery |

## UserNotificationsViewModel                                                                                                                                                              
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives user screens ability to view the entrant's notifications<br>Searches notifications by keyword <br>Marks a notification as viewed | DatabaseModel <br>Notifications |

## OwnerCampDetailsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Holds the campsite-registration form state (photos, name, location, occupancy, description, rules, tags, geolocation) <br>Converts the selected photos to Base64 <br>Publishes the form as a new Listing <br>Updates the existing Listing if editing (not yet implemented) | DatabaseModel <br>Listing <br>MapViewModel <br>GeocodingViewModel |

## OwnerLotteryViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives Owner screens ability to view their Lotteries <br>Gives Owner screens ability to create a lottery <br>Gives Owner screens ability to edit a lottery <br>Gives Owner screens ability to view lottery details (list of applicants, deadline, etc.) <br>Gives Owner screens ability to notify lottery winners <br>Handles the "Cancel Lottery Draw" action: updates the Lottery status and calls NotificationManager to trigger SMS alerts to all registrants | DatabaseModel <br>Lottery <br>Listing <br>Profile <br>NotificationManager |

## OwnerReservationViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives Owner screens ability to view their reservations <br>Gives Owner screens ability to view reservations on a single campsite <br>Gives Owner screens ability to view past, present, and cancelled reservations <br>Allows owner to reject a present reservation | DatabaseModel <br>Reservation <br>Listing <br>Profile |

## OwnerChatViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Based on a reservation, show messages to reserving entrant <br>Gives Owner screens ability to create a LogEntry for the chat | DatabaseModel <br>Reservation <br>Profile <br>Chat <br>LogEntry |

## OwnerSendNotificationViewModel

| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Owner ability to send a notification to all lottery entrants in the waitlist | DatabaseModel <br>Lottery <br>Notifications |              
                                                                                                                                                                                             
## OwnerNotifLogViewModel                                                                                                                                                                  
                                                                                                                                                                                             | Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Owner screens ability to view the notifications the owner has sent <br>Searches the sent notifications by keyword <br>Gets the name of the lottery each notification was sent for | DatabaseModel <br>Notifications <br>Lottery | 

## AdminProfileViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view and manage Users and Owners <br>Handles Profile deletion requests (triggers confirmation dialogs) | DatabaseModel <br>Profile |

## AdminListingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Adds ability to search for listings based on filters <br>Adds ability to delete Listings <br>Adds ability to view and delete Listing Images | DatabaseModel <br>Listing |

## AdminLogsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view Notification Logs and Message Logs <br>Adds ability to filter logs (e.g., "Last 30 days") | DatabaseModel <br>Profile <br>Lottery <br>LogEntry |

## AdminAccessViewModel                                                                                                                                                                    
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Checks whether this device belongs to an Admin <br>Lets the app show Admin screens only to Admins | DatabaseModel <br>Profile |         
                                                                                                                                                                                             
## AdminBrowseCampsiteViewModel                                                                                                                                                            
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to search for campsites <br>Deletes a campsite <br>Removes the deleted campsite from every lottery <br>Cancels future reservations at the campsite and notifies those entrants | DatabaseModel <br>UserCampsiteSearchViewModel <br>Listing <br>Lottery <br>Reservation <br>Notifications| 

## AdminNotificationLogsViewModel                                                                                                                                                          
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view every notification sent <br>Searches notifications by keyword <br>Gets the sender's name for each notification <br>Deletes a notification | DatabaseModel <br>Notifications <br>Profile |                                                                                                    
                                                                                                                                                                                             
## AdminMessageLogViewModel                                                                                                                                                                
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view every message between owners and entrants, newest first <br>Gets the sender's and receiver's names | DatabaseModel <br>Message <br>Profile |  

## AdminBrowseProfileViewModel                                                                                                                                                             
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to search for profiles <br>Deletes a profile <br>Removes the deleted profile from every lottery waitlist <br>Cancels the deleted profile's unfinished reservations <br>Can Delete a profile picture | DatabaseModel <br>Profile <br>Lottery <br>Reservation |

## RoleSwitchViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Gives Admin ability to be a campsite Owner and/or Entrant with their own Admin profile <br>Lets the Admin switch between the Admin, Owner, and Entrant views <br>Allows the Admin to exit back to the Admin view | DatabaseModel <br>Profile |

## MapViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Holds MapCompose (open-source map) map state and a dropped-pin location <br>Lets the owner drop a pin and move the map to given coordinates ||

## GeocodingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Suggests addresses (from Nominatim) as the owner types <br>Converts a chosen address into coordinates ||

## NavigationModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Controls navigation between screens | DatabaseModel <br>ListingViewModel <br>ReservationViewModel |
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                ## CampsiteImagesViewModel                                                                                                                                                                 
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view a campsite's images <br>Deletes a campsite image | DatabaseModel <br>Listing |                              
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
## Draw                                                                                                                                                                                    
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Runs on a schedule as a GitHub Action <br>Finds lotteries whose registration has closed and that haven't been drawn <br>Picks random winners from the waitlist <br>Moves the winners to the selected list and marks the lottery as drawn <br>Creates "won" and "lost" notifications for the entrants | Lottery <br>Notifications |       



