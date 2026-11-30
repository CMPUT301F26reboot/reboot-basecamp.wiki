# CRC Cards

## Listing

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores campsite name, address, description, and maximum occupancy <br>Stores photos (Base64, the first is the cover photo), tags, and geolocation <br>Stores campsite rules and whether entrants must accept them before booking <br>Stores the average rating and number of reviews <br>Stores the owner of the campsite (owner ID and name) | Lottery <br>Profile <br>Reservation<br> Review|

## Lottery

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores a title, the reservable dates, and the application window (start and end) <br>Stores a list of campsites in the lottery <br>Stores a waiting list of profiles for waiting entrants <br>Stores a selected list of profiles for winning entrants <br>Stores the waitlist capacity and the number of winners to draw <br>Adds an entrant to the waiting list<br> <br>Stores a list of campsites from other owners that were invited but haven't accepted yet <br>Stores whether the lottery has been cancelled | Listing <br>Profile <br> Draw |

## Profile

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores profile pic, name, email and phone number <br>Stores device id, which is also the document ID <br>Stores whether the user wants notifications<br>Stores the user's role, which decides which home screen the app opens on  | Listing <br>Lottery <br>Chat <br>Message <br>Reservation <br>Notifications |

## Reservation

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores reservation dates, campsite, and reserver <br> Stores the reservation status(reserved or cancelled)<br>Stores whether the entrant has rated the stay| Listing <br>Profile|

## Chat

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Stores a list of messages of type message, oldest to most recent <br>Stores a list of message IDs | Profile <br> Message |

## Notifications                                                                                                                                                                           
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Stores the sender ID and a list of recipient IDs <br>Stores the notification type (wonLottery, lostLottery, reserveConfirm, reserveCancel, ownerNotif) <br>Stores the subject and message <br>Stores the related lottery ID and reservation ID <br>Stores the time it was sent| Profile <br>Lottery <br>Reservation |                      
                                                                                                                                                                                             
## Message                                                                                                                                                                                 
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Stores the message text <br>Stores the sender ID and receiver ID <br>Stores the time it was sent | Chat <br>Profile |

## Review 
                                                                                                                                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                                                                
| ------------- | ------------- |                                                                                                                                                                                                 
| Stores one entrant's rating (1 to 5) and written review of a campsite <br>Stores the campsite, the reservation it came from, and the entrant's ID and name <br>Stores the time it was written | isting <br>Reservatio<br>Profile <br>ReviewViewModel <br>AdminReviewsViewMode |                                                                    
                                                                                                                                                                                             
## MessageScreenViewModel                                                                                                                                                                  
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Finds the Chat between an owner and an entrant, or creates one if none exists <br>Listens for new messages in the Chat, oldest to most recent <br>Sends a Message and adds it to the Chat <br>Gets the name of a profile in the Chat | DatabaseModel <br>Chat <br>Message <br>Profile |                                        

## DatabaseModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Contains an instance of the Firebase database <br>Stores a local copy of each collection (Listings, Lotteries, Profiles, Reservations, Messages, Chats, Notifications) <br>Listens for changes in these collections and updates the local copy | Listing <br>Lottery <br>Profile <br>Reservation <br>Notifications <br>Chat <br> Message |

## ProfileCreatingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Reads the device id <br>Checks whether the device already has a profile <br>Creates a profile and stores it in the Profile collection | DatabaseModel <br>Profile|

## ListingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives screens ability to view Listings <br>Gives screens ability to view details about a certain Listing <br>Shows a Listing's availability by checking the Lotteries collection | DatabaseModel <br>Listing <br>Lottery |

## ReservationsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives screens ability to view all Reservations or just current, past, or cancelled ones for a particular entrant or listing | DatabaseModel <br>Reservation <br>Listing <br>Profile |

 ## ReviewViewModel
                                                                                                                                                                                                                                                                                                      
| Responsibilities | Cooperators |                                                                                                                                                                                                
| ------------- | ------------- |                                                                                                                                                                                                 
| Inherits responsibilities from ReservationsViewModel <br>Holds the star rating and review text being written <br>Checks whether a stay is over and hasn't been reviewed yet <br>Posts a Review, marks the reservation as rated, and updates the campsite's average rating and number of reviews| ReservationsViewModel <br>Review <br>Reservation <br>Listing <br>Profile |

## UserCampsiteSearchViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ListingViewModel <br>Filters all Listings by keyword, location, and selected dates <br>Tracks which dates the entrant is searching against | DatabaseModel <br>Listing <br>Lottery |

## UserProfileViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Loads the user's profile <br>Validates and saves changes to name, email and phone number <br>Changes the profile picture <br>Turns notifications on or off <br>Deletes the profile and removes the user from every lottery waitlist | DatabaseModel <br>Profile <br>Lottery |

## UserSignUpViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ProfileCreatingViewModel <br>Signs in returning devices automatically <br>Holds and validates the sign up form <br>Creates the user's profile from the form | ProfileCreatingViewModel <br>Profile |

## UserCurrentLotteriesViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives user screens ability to view Lotteries, separating current Lotteries and won Lotteries <br>Gives user screens ability to change application status of current Lotteries | DatabaseModel <br>Listing <br>Lottery <br>Profile |

## UserReservationsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ReservationsViewModel <br>Filters an entrant's reservations into current, past, and cancelled <br>Allows user screens to cancel a reservation, with a confirmation dialog <br>Creates a "reservation cancelled" notification when a reservation is cancelled <br>Lets the entrant review a campsite after stay| ReservationsViewModel <br>Reservation <br>Listing <br>Notifications |

## UserWonBookingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ListingViewModel <br>Based on a won lottery and a campsite in that lottery, provide dates available for reservation <br>Create a reservation based on selected dates <br>Lets an entrant decline a won offer | ListingViewModel <br>Listing <br>Lottery <br>Reservation <br>Notifications|

## UserWonSelectionViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Looks up a won lottery's date range and the listings tied to it <br>Formats a lottery's dates for display | DatabaseModel <br>Listing <br>Lottery |

## UserCampsiteDetailsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from ListingViewModel <br>Loads a single Listing's details and its associated lottery cards for a given date range <br>Lets an entrant select and join a lottery | ListingViewModel <br>Listing <br>Lottery |

## UserNotificationsViewModel                                                                                                                                                              
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives user screens ability to view the entrant's notifications<br>Searches notifications by keyword <br>Marks a notification as viewed | DatabaseModel <br>Notifications |

## OwnerCampSiteRegistrationViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Holds the campsite-registration form state (photos, name, location, occupancy, description, rules, tags, geolocation) <br>Converts the selected photos to Base64 <br>Publishes the form as a new Listing <br>Updates the existing Listing if editing| DatabaseModel <br>Listing <br>MapViewModel <br>GeocodingViewModel |

## OwnerSendNotificationViewModel

| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Owner ability to send a notification to all lottery entrants in the waitlist | DatabaseModel <br>Lottery <br>Notifications |                                                                                                                                                                                                       
                                                                                                                                                                
## AdminAccessViewModel                                                                                                                                                                    
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Checks whether this device belongs to an Admin <br>Lets the app show Admin screens only to Admins | DatabaseModel <br>Profile |         
                                                                                                                                                                                             
## AdminBrowseCampsiteViewModel                                                                                                                                                            
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to search for campsites <br>Deletes a campsite <br>Removes the deleted campsite from every lottery <br>Cancels future reservations at the campsite and notifies those entrants | DatabaseModel <br>UserCampsiteSearchViewModel <br>Listing <br>Lottery <br>Reservation <br>Notifications|                                                                                                   
                                                                                                                                                                                             
## AdminMessageLogViewModel                                                                                                                                                                
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view every message between owners and entrants, newest first <br>Gets the sender's and receiver's names | DatabaseModel <br>Message <br>Profile |  

## AdminBrowseProfileViewModel                                                                                                                                                             
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to search for profiles <br>Deletes a profile <br>Removes the deleted profile from every lottery waitlist <br>Cancels the deleted profile's unfinished reservations <br>Can Delete a profile picture | DatabaseModel <br>Profile <br>Lottery <br>Reservation |

## MapViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Holds MapCompose (open-source map) map state and a dropped-pin location <br>Lets the owner drop a pin and move the map to given coordinates|

## GeocodingViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Suggests addresses (from Nominatim) as the owner types <br>Converts a chosen address into coordinates|

## CampsiteReservationApp(NavHost)

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Controls navigation between screens | DatabaseModel <br>ListingViewModel <br>ReservationViewModel |


## OwnerNotifLogViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel<br>Gives Owner ability to view notifications sent by the owner <br>  Searches sent notifications by keyword <br>  Gets the name of the lottery associated with each notification| DatabaseModel <br> Notifications <br> Lottery|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
## Draw                                                                                                                                                                                    
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Runs on a schedule as a GitHub Action <br>Finds lotteries whose registration has closed and that haven't been drawn <br>Picks random winners from the waitlist <br>Moves the winners to the selected list and marks the lottery as drawn <br>Creates "won" and "lost" notifications for the entrants | Lottery <br>Notifications |       
                                                                                                                                                                                                                                                
## OwnerLotteryListViewModel                                                                                                                                                               
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Owner screens ability to view lotteries they created or joined, active ones first <br>Filters lotteries by All, Active, Completed, or Cancelled <br>Lists invitations from other owners to add a campsite to their lottery <br>Accepts or declines an invitation <br>Withdraws the owner's campsites from another owner's lottery | DatabaseModel <br>Lottery <br>Listing |                                                                                                                                          
                                                                                                                                                                                             
## OwnerWaitlistViewModel                                                                                                                                                                  
                                                                                                                                                                                             
| Responsibilities | Cooperators |                                                                                                                                                         
| ------------- | ------------- |                                                                                                                                                          
| Inherits responsibilities from DatabaseModel <br>Gives Owner screens ability to view a lottery's entrants <br>Formats the registration window and booking stay dates <br>Gets the name of each entrant | DatabaseModel <br>Lottery <br>Profile |   


## OwnerLotteryCreationViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br> Gives Owner screens ability to view their own campsites and other owners' campsites <br> Creates a lottery, keeping campsites invited from other owners as pending until they accept <br> Edits a lottery <br> Cancels a lottery | DatabaseModel <br> Lottery <br> Listing |

## CampsiteImagesViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br> Gives Admin ability to view a campsite's images <br> Deletes a campsite image | DatabaseModel <br> Listing |

## AdminReviewsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view a campsite's reviews <br>Removes a rating and recalculates the campsite's average rating and number of reviews <br>Removes a review's text | DatabaseModel <br>Review <br>Listing |

## AdminNotificationLogsViewModel

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Inherits responsibilities from DatabaseModel <br>Gives Admin ability to view every notification sent <br>Searches notifications by keyword <br>Gets the sender's name <br>Deletes a notification | DatabaseModel <br>Notifications <br>Profile |

## OwnerCampsiteDetailsViewModel

| Responsibilities | Cooperators |                                                                                                                                                                                                
| ------------- | ------------- |                                                                                                                                                                                                 
| Inherits responsibilities from ReservationsViewModel <br>Gives Owner screens ability to view one of their campsites <br>Shows the campsite's current, past and cancelled reservations <br>Gets the booked dates, the number of bookings and each guest's name | ReservationsViewModel <br>Listing <br>Reservation <br>Profile |                                                                                                                                  
                                                                                                                                                                                                                                    
## OwnerReservationDetailsViewModel
                                                                                                                                                                                                                                                                                  
| Responsibilities | Cooperators |                                                                                                                                                                                                
| ------------- | ------------- |                                                                                                                                                                                                 
| Inherits responsibilities from ReservationsViewModel <br>Gives Owner screens ability to view one reservation and the guest's profile <br>Lets the owner reject a current reservation | ReservationsViewModel <br>Reservation
                                                                                                                                  
## TripOverviewViewModel

| Responsibilities | Cooperators |                                                                                                                                                                                                
| ------------- | ------------- |                                                                                                                                                                                                 
| Finds the reservation and campsite for the Trip Overview <br>Keeps the countdown to check-in or check-out up to date <br>Loads the weather forecast for the booked days within the next 14 days | Reservation <br>Listing<br>WeatherProvider |

## NotificationWatcher

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Listens for new notifications sent to this user <br>Shows each one on the phone once, unless it was already viewed or the user turned notifications off | Notifications <br>Profile |

## TripNotifications

| Responsibilities | Cooperators |
| ------------- | ------------- |
| Turns trip reminders on or off for a reservation <br>Reminds the entrant the day before the trip and on the morning of check-in <br>Skips the reminder if the reservation was cancelled | Reservation <br>TripOverviewViewModel |
                                                                                                                                                                                                                        
                                                                                                                                                                                             