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

## ListingModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Contains an instance of the Firebase database <br>Stores a local copy of the Listings collection <br>Listens for changes in the Listings collection and updates the local copy |Listing|

## LotteryModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Contains an instance of the Firebase database <br>Stores a local copy of the Lotteries collection <br>Listens for changes in the Lotteries collection and updates the local copy |Lottery|

## ProfileModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Contains an instance of the Firebase database <br>Stores a local copy of the Profiles collection <br>Listens for changes in the Profiles collection and updates the local copy |Profiles|

## UserListingViewModel

| Responsibilities  | Cooperators |
| ------------- |:-------------:|
| Inherits from ListingModel <br>Gives user screens ability to view certain Listings|Profile <br>Listing|

