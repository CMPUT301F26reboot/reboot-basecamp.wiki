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
| Stores profile pic, name, phone number etc. <br>Stores device id for entrants, username and password for owners and admins| Campsite <br>Lottery|

## DataBaseModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Contains an instance of the Firebase database <br>Stores a local copy of the each collection (Listings, Lotteries, Profiles)<br>Listens for changes in these collections and updates the local copy |Listing <br>Lottery <br>Profile|

## ListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from DataBaseModel <br>Gives screens ability to view Listings <br>Gives screens ability to view details about a certain Listing, including its availability by checking the Lotteries collection| Lottery <br>Listing|

## UserListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from ListingViewModel <br>Adds ability to search for listings based on filters| Lottery <br>Listing|


## UserBookingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from DataBaseModel <br>Gives user screens ability to book dates for a Lottery they won| Lottery <br>Listing|

## UserProfileViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from DataBaseModel <br>Gives user screens ability to view and change profile details|Profile|

## UserLotteryViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from DataBaseModel <br>Gives user screens ability to view Lotteries, separating current Lotteries and won Lotteries <br>Gives user screens ability to change application status of current Lotteries|Lottery|

## OwnerListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from ListingViewModel <br>Adds ability to edit a Listing <br> Adds ability to edit a listing| Lottery <br>Listing|

## OwnerLotteryViewModel