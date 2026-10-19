# CRC Cards

## Listing

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Stores campsite name, photo, description etc. <br>Stores the owner of the campsite| Lottery <br>Profile|

## Lottery

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Stores the campsite the lottery is for and a waiting list of profiles| Campsite <br>Profile|

## Profile

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Stores profile pic, name, phone number etc. <br>Stores device id <br>Stores type of account| Campsite <br>Lottery|

## Reservation

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Stores reservation dates, campsite, and reserver| Campsite|

## LogEntry

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Stores the log ID, timestamp, sender (System or Owner Email), recipient (User Email), message content, and log type (Notification/Message) | Profile|

## Chat

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Stores a list of log entries of type message, oldest to most recent | Profile|

## NotificationManager

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Generates LogEntry objects for Joined, Won, Loss, Reservation Confirmed notifications <br> Triggers SMS alerts to all registrants when a lottery is cancelled <br>Displays push notifications (e.g., "You won the Pine Valley Retreat lottery!"). | LogEntry<br>DataBaseModel?|

## DataBaseModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Contains an instance of the Firebase database <br>Stores a local copy of the each collection (Listings, Lotteries, Profiles, Reservations)<br>Listens for changes in these collections and updates the local copy |Listing <br>Lottery <br>Profile|

## ListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits responsibilities from DataBaseModel <br>Gives screens ability to view Listings <br>Gives screens ability to view details about a certain Listing <>Shows a Listing's availability by checking the Lotteries collection| Lottery <br>Listing|

## UserListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits responsibilities from ListingViewModel <br>Adds ability to search for listings based on filters| Lottery <br>Listing|


## UserBookingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits responsibilities from DataBaseModel <br>Gives user screens ability to book dates for a Lottery they won <br>Creates a reservation based on those dates and adds it to the database| Lottery <br>Listing <br>Reservation|

## UserProfileViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits responsibilities from DataBaseModel <br>Gives user screens ability to view and change profile details|Profile|

## UserLotteryViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits responsibilities from DataBaseModel <br>Gives user screens ability to view Lotteries, separating current Lotteries and won Lotteries <br>Gives user screens ability to change application status of current Lotteries|Lottery|

## OwnerListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from responsibilities ListingViewModel <br>Adds ability to add a Listing <br> Adds ability to edit a listing| Lottery <br>Listing|

## OwnerLotteryViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits responsibilities from DataBaseModel <br>Gives Owner screens ability to view their Lotteries <br>Gives owner screens ability to view lottery details (list of applicants, deadline, etc.) <br>Gives owner screens ability to notify lottery winners <br> Handles the "Cancel Lottery Draw" action: updates the Lottery status and calls NotificationManager to trigger SMS alerts to all registrants|Lottery <br>Campsite <br> NotificationManager|

##OwnerReservationViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits responsibilities from DataBaseModel <br>Gives Owner screens ability to view their all reservations <br>Gives owner screens ability to view reservations on a single campsite <br>Gives Owner screens ability to view past, present, and cancelled reservations <br> Allows owner to reject a present reservation|Reservation <br>Campsite|

## AdminProfileViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from DataBaseModel <br>Gives Admin abiliy to view and manage Users and Owners<br> Handles Profile deletion requests (triggers confirmation dialogs)|Profile|

## AdminListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from ListingViewModel <br>Adds ability to search for listings based on filters <br> Adds ability to delete Listings<br> Adds abilitiy to view and delete Listing Images| Listing|

## AdminLogsViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from DataBaseModel<br> Gives Admin ability to view Notification Logs and Message Logs<br>Adds ability to filter logs (e.g., "Last 30 days")| Profile <br> Lottery <br> LogEntry?|

## ImpersonationViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Gives Admin ability to impersonate a User or Owner <br>Temporarily swaps the active session context to view the app as the target user<br> Allows the Admin to exit out of Impersonation mode | Profile|



