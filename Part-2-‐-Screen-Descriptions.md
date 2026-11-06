**Contents:**

* [Owner UI](#owner-ui)
* [User UI](#user-ui)
* [Admin UI](#admin-ui)


# Owner UI

## Owner Sign Up

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="OwnerSignUpScreen" src="https://github.com/user-attachments/assets/0a18ec6d-0cb5-40a8-9fcf-77c1ab744284" />
</td>
<td valign="top">
If the device is not recognized, the owner is prompted to sign up. This collects their name, campsite name, email address and phone number.
<br><br>
Because they are recognized by their device, they don't need a password. The username is only for display purposes.
<br><br>
Clicking “here” takes them to the user account creation page.
<br><br>
</td>
</tr>
</table>

## Owner Home Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Home Screen" src="https://github.com/user-attachments/assets/2e5e94a8-381d-40c7-b008-20d35bb49290" />
</td>
<td valign="top">
From the home screen, campsite owners can manage their lotteries and current campsite listings, create new campsite listings, and view their notification history.
<br><br>
They do not need to manage their profile, so their profile button reveals their account info.
<br><br>
<b>User stories:</b> US 02.01.01, US 02.03.01, US 02.10.02
</td>
</tr>
</table>

## Owner Listings Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Listings Screen" src="https://github.com/user-attachments/assets/c35fa9ce-ea85-4f9d-beb2-16a2059b437e" />
</td>
<td valign="top">
The owner can view a list of their registered campsites. They can view the details for each campsite, edit its info, or access its unique QR code.
<br><br>
They also have the option to register a new campsite.
<br><br>
<b>User stories:</b> US 02.01.01, US 02.02.01
</td>
</tr>
</table>

## Owner Register Campsite

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Register Campsite" src="https://github.com/user-attachments/assets/51bc32f8-f162-44f0-b76f-fe5485a9611c" />
</td>
<td valign="top">
The owner can register a new campsite. They can upload photos and enter basic information (site name, location, and max occupancy).
<br><br>
They can also write campsite descriptions and mandatory rules/policies, add tags, and pin the exact location on an interactive map.
<br><br>
<b>User stories:</b> US 02.01.01, US 02.01.02, US 02.11.01
</td>
</tr>
</table>

## Owner Campsite Details

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Campsite Details" src="https://github.com/user-attachments/assets/4785482b-c33f-4b4a-b374-a8c059d24b9d" />
</td>
<td valign="top">
The owner can view details for a specific registered campsite, including its location, occupancy limits, description, and an interactive availability calendar showing reserved vs. unbooked dates.
<br><br>
It also lists active reservations (e.g., guest names, dates, and group sizes), providing access to manage, message, or reject bookings.
<br><br>
<b>User stories:</b> US 02.01.04, US 02.06.01
</td>
</tr>
</table>

## Owner Lotteries List

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Lotteries List" src="https://github.com/user-attachments/assets/8700be0a-65d4-4203-af2c-05e43a005bd1" />
</td>
<td valign="top">
The owner can view and manage all their campsite lottery events, filtered by status (Active, Completed, Cancelled).
<br><br>
Each lottery card displays registration dates, booking windows, winner rules, and entrant counts, with options to view the list of entrants, edit the details of the lottery draw, or create a new lottery event.
<br><br>
<b>User stories:</b> US 02.07.01, US 02.07.02, US 02.07.03
</td>
</tr>
</table>

## OwnerLotteryCreation

<table>
<tr>
<td width="300" valign="top">

<img width="280" alt="Owner lottery creation" src="P3-Assets/OwnerLotteryCreation.png"/>
</td>
<td valign="top">
The owner can set up a new lottery event for one or multiple campsites. They can select target campsites, configure lottery start and end dates, and define registration/booking time windows.
<br><br>
They can also set quotas, including the total number of winners to draw and an optional waitlist capacity cap.
<br><br>
<b>User stories:</b> US 02.04.01, US 02.04.02, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07
</td>
</tr>
</table>

## Owner Edit Lottery Draw Details

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Edit Lottery Draw Details" src="https://github.com/user-attachments/assets/c5c1aa18-7792-44e1-bd19-e840993bda9d" />
</td>
<td valign="top">
The owner can modify the details of an existing lottery. They can update the lottery title, registration window, stay dates, winner quotas, and waitlist cap.
<br><br>
They can also cancel the lottery draw.
<br><br>
<b>User stories:</b> US 02.04.06
</td>
</tr>
</table>

## Owner Reservation Details

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Reservation Details" src="https://github.com/user-attachments/assets/0abd2f3a-a82b-4e07-bd79-336bfb0d0ae4" />
</td>
<td valign="top">
The owner can view information for a specific guest's booking, including campsite details, guest contact info (email, phone), guest count, and booked dates.
<br><br>
From this screen, the owner can directly message the reserving guest or reject the reservation if needed.
<br><br>
<b>User stories:</b> US 02.08.01, US 02.12.01
</td>
</tr>
</table>

## Owner Send Notification

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Send Notification" src="https://github.com/user-attachments/assets/f9a7b332-024e-4cd6-b268-9564fac80f47" />
</td>
<td valign="top">
The owner can send broadcast push notifications to all entrants on a lottery waitlist for a specific campsite event.
<br><br>
<b>User stories:</b> US 02.10.01
</td>
</tr>
</table>

## Owner Notification History

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Notification History" src="https://github.com/user-attachments/assets/987707ae-b8e0-4613-aa56-175fefe34c18" />
</td>
<td valign="top">
The owner can view a complete log of all notifications previously sent to waitlisted entrants or confirmed guests, including automatic notifications sent during draw events.
<br><br>
Each entry displays the target audience, timestamp, and message summary.
<br><br>
<b>User stories:</b> US 02.10.02, US 02.05.01
</td>
</tr>
</table>

## Owner Lottery Waitlist

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Owner Lottery Waitlist" src="https://github.com/user-attachments/assets/5a8e6fea-83b9-432b-85d9-84975ef40d53" />
</td>
<td valign="top">
The owner can view the complete list of entrants on the waitlist and send a notification to all of them.
<br><br>
<b>User stories:</b> US 02.09.01
</td>
</tr>
</table>

## Map Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Map" src="https://github.com/user-attachments/assets/e666423a-f640-49a2-af24-892b10c8b5df" />
</td>
<td valign="top">
Campsite owners upload the geocode of their campsite location, and when user/owner clicks the location of the campsite, it will present them with the location on a map. 
<br>
<br><br>
<b>User stories:</b> US 02.01.02, US 01.01.04 
</td>
</tr>
</table>

# User UI


## User Sign Up

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserSignUpScreen" src="https://github.com/user-attachments/assets/8b1af97a-766b-429f-ad7c-42012fee6c1a" />
</td>
<td valign="top">
If the device is not recognized, the user is prompted to sign up. This collects their name, username, email address and phone number.
<br><br>
Because they are recognized by their device, they don't need a password. The username is only for display purposes.
<br><br>
Clicking “here” takes them to the camp owner account creation page. They can also view the Policies & Guidelines before creating an account.
<br><br>
<b>User stories:</b> US 01.09.01, US 01.11.01
</td>
</tr>
</table>

## User Home Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserHomeScreen" src="https://github.com/user-attachments/assets/104cd70f-cfda-4ff1-9db6-db2ffe9c0a7d" />
</td>
<td valign="top">
From the home screen, users can search for campsites, view their lotteries and reservations, and view their notifications and profile.
<br><br>
<b>User Stories:</b> US 01.01.01, US 01.01.03, US 01.06.01, US 01.06.02
</td>
</tr>
</table>

## User Profile Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserProfileScreen" src="https://github.com/user-attachments/assets/c8ce50b3-8f20-4397-84c5-83a4b5ce4de2" />
</td>
<td valign="top">
User can view their profile information, and edit their profile picture, name, username, email address, and phone number, and delete their profile. They can also turn on/off notifications and view Policies & Guidelines.
<br><br>
<b>User Stories:</b> US 01.07.03, US 01.08.01, US 01.10.01, US 01.11.01
</td>
</tr>
</table>

## User Search Campsites

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserSearchScreen" src="https://github.com/user-attachments/assets/eb5a8450-499b-42e5-8d61-e34e87b075ad" />
</td>
<td valign="top">
User can search for campsites by location, available dates, and occupancy. The resulting listing gives a summary of the campsite (name, location, rating, occupancy) and includes a photo. They can click on the resulting listings to view more details and to see lotteries associated with that campsite.
<br><br>
<b>User Stories:</b> US 01.01.01, US 01.01.02, US 01.01.03, US 01.01.04
</td>
</tr>
</table>


## User Campsite Details

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserCampsiteDetailsScreen" src="https://github.com/user-attachments/assets/5703df48-1462-4e2c-a47f-6af3b8279425" />
</td>
<td valign="top">
User can view all the details of a campsite. This includes the name, location, occupancy, owner, description, tags, date, and extra photos. They can also select the specific lottery they wish to join that the campsite is a part of.
<br><br>
<b>User Stories:</b> US 01.01.05, US 01.01.06, US 01.02.01
</td>
</tr>
</table>

## User Current Lotteries Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserLotteriesScreen" src="https://github.com/user-attachments/assets/6e3c3a29-6f52-4c32-889f-21d83b54736d" />
Or, if we decide to remove the user waitlist screen:
<img width="280" alt="UserLotteriesScreen2" src="https://github.com/user-attachments/assets/7eefdb3e-3e27-42f2-828e-c96db0aaf8b6" />
</td>
<td valign="top">
User can view the active lotteries that they are a part of. If a lottery is over, it will be grayed out. They can view the waitlist and details of the lottery by clicking View Waitlist. Lotteries that they have won will have a "Claim" button to claim the campsite and dates that they want.
<br><br>
<b>User Stories:</b> US 03.12.01
</td>
</tr>
</table>

## User Reservations Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserLotteriesScreen (1)" src="https://github.com/user-attachments/assets/7ec82c11-4559-4789-9ef3-eaa19604a957" />
</td>
<td valign="top">
The user can view all their active and past campsite reservations. They can filter bookings by status (Reserved, Past), view reservation details and also leave a rating for the past reservation. They can also cancel an active reservation.
<br><br>
<b>User Stories:</b> US 01.06.01, US 01.06.02, US 01.07.01
</td>
</tr>
</table>

## User Reservation Screen (rating)

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="image" src="https://github.com/user-attachments/assets/1adfabf3-5a33-499d-8d8d-dae1a6b96550" />
</td>
<td valign="top">
The user can rate and review a campsite after completing their stay.
<br><br>
<b>User Stories:</b> US 01.13.01
</td>
</tr>
</table>

## User Reservation Screen (Cancelling)

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="image" src="https://github.com/user-attachments/assets/540b7617-3602-45e2-8d8b-4e4ea3b23ccb" />
</td>
<td valign="top">
The user can cancel an upcoming reservation.
<br><br>
<b>User Stories:</b> US 01.07.01
</td>
</tr>
</table>

## User Reservation Details Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="image" src="https://github.com/user-attachments/assets/56207800-4585-451b-b551-517c55258866" />
</td>
<td valign="top">
The user can view the details for an upcoming reservation
<br><br>
<b>User Stories:</b> US 01.06.01
</td>
</tr>
</table>


## UserWonSelection

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserSelectCampsiteScreen" src="P3-Assets/UserWonSelection.png"/>
</td>
<td valign="top">
Once user has won a lottery and clicks "Claim" on their lotteries page, they can select which campsite from the lottery they wish to choose (if it was a multi-campsite lottery).
<br><br>
<b>User Stories:</b> US 01.04.02
</td>
</tr>
</table>

## User Won Booking Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserWonCampScreen" src="https://github.com/user-attachments/assets/6f3332cc-5206-485f-b023-d6c2cd6bf3c7" />
</td>
<td valign="top">
Once user receives notification or clicks on the won listing, they will be taken to this page to book the dates, or decline the offer. Once booked or declined they will receive a notification.
<br><br>
<b>User Stories:</b> US 01.04.01, US 01.04.03, US 01.05.01
</td>
</tr>
</table>

## User Lottery Waitlist Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserLotteryWaitlistScreen (1)" src="https://github.com/user-attachments/assets/61fa29ca-7f2a-4b59-9943-15d2ddb0c62d" />
</td>
<td valign="top">
## NOTE: We will likely remove this screen
The user can view the details of the listing, including the lottery duration, summary info for the location, and the waitlist.
<br><br>
There is a button for the user to leave the waitlist.
<br><br>
<b>User stories:</b> US 01.02.01, US 01.02.02
</td>
</tr>
</table>

## User Reservation Confirmation

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="Reservation Confirmation" src="https://github.com/user-attachments/assets/ce00a53f-39af-4007-8d89-b39c220b0091" />
</td>
<td valign="top">
User gets a notification that they have successfully confirmed a reservation and have the option to download the CSV version of the confirmation.
<br><br>
<b>User Stories:</b> US 01.05.01, US 01.05.02
</td>
</tr>
</table>

## User Reservation Cancellation

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserLostCampScreen" src="https://github.com/user-attachments/assets/71d2fb8a-6236-48c3-a9b2-142ac0cb4424" />
</td>
<td valign="top">
The user gets a notification that they have successfully cancelled a reservation, with the option to download a CSV version of the confirmation.
<br><br>
<b>User stories:</b> US 01.07.02
</td>
</tr>
</table>

## User Notifications

<table>
<tr>
<td width="300" valign="top">
<img width="280"  alt="UserLockScreenNotification" src="https://github.com/user-attachments/assets/c3519bb5-1dd8-44b4-be47-b13f5d84c4ac" />
</td>
<td valign="top">
User will receive notifications when they have:
<ul>
<li>Won a lottery</li>
<li>Lost a lottery</li>
<li>Claimed reservation</li>
<li>Canceled reservation</li>
</ul>
<b>User Stories:</b> US 01.03.01, US 01.03.02, US 01.05.02, US 01.07.02
</td>
</tr>
</table>

## User Notification Log

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="UserNotifLogsScreen" src="https://github.com/user-attachments/assets/6824a3a9-0329-43f4-9f4f-be83421a0cf0" />
</td>
<td valign="top">
User can browse messages sent by campsite owners and view won and lost lotteries and other notifications. They can also opt out of receiving notifications.
<br><br>
<b>User Stories:</b> US 01.05.02, US 01.03.01, US 01.03.02, US 01.07.02, US 01.10.01
</td>
</tr>
</table>

# Admin UI

## Admin Home Screen

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminHomeScreen" src="https://github.com/user-attachments/assets/948b03df-372b-4b39-9165-59caa335f0ff" />
</td>
<td valign="top">
Admin accounts' main screen, where they navigate to managing campsites, profiles, notifications, and messages. They can also impersonate a user or a campsite owner.
<br><br>
Choosing User or Campsite Owner under Impersonate switches the admin into that account's view.
<br><br>
<b>User Stories:</b> US 03.11.01, US 03.12.01, US 03.08.01, US 03.04.01, US 03.05.01
</td>
</tr>
</table>

## Admin Impersonation

<table>
<tr>
<td wid
th="300" valign="top">
<img width="280" alt="AdminImpersonateScreen" src="https://github.com/user-attachments/assets/737b20b7-6504-4c6d-8528-f8ade2299de1" />
</td>
<td valign="top">
While impersonating, admin accounts will have a footer at the bottom prompting the admin to exit their impersonation.
<br><br>
Tapping "Exit impersonation" returns the admin to the Admin Home Screen.
<br><br>
<b>User Stories:</b> US 03.11.01
</td>
</tr>
</table>

## Admin Browse Profiles

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminProfilesScreen" src="https://github.com/user-attachments/assets/74e624cb-edcc-436b-bf85-09d148b7c9ac" />
</td>
<td valign="top">
Admin can search for profiles by user or campsite owner. They can search by name/contact info, filter by account creation date, and delete the profile.
<br><br>
The tabs at the top switch between user profiles and campsite owner profiles.
<br><br>
<b>User Stories:</b> US 03.05.01
</td>
</tr>
</table>

## Admin Delete Profiles

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminDeleteProfile" src="https://github.com/user-attachments/assets/5ff16e1b-7509-4a9d-a9b6-413fe7f74aa5" />
</td>
<td valign="top">
After selecting the delete button beside a user, or campsite owner who has violated the policies, they will be given a warning message for deletion.
<br><br>
Back cancels and returns to the list; Confirm permanently deletes the profile.
<br><br>
<b>User Stories:</b> US 03.02.01, US 03.07.01
</td>
</tr>
</table>

## Admin Browse Campsite Owner Profiles

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminOwnerProfilesScreen" src="https://github.com/user-attachments/assets/f61a4ae6-ca4e-4967-b085-3d07632a13c7" />
</td>
<td valign="top">
Admin can browse campsite owner profiles after switching to the "Browse Campsite Owners" tab. They can search by name/contact info, filter by account creation date, and delete an owner's profile.
<br><br>
The delete button beside an owner opens a warning message for deletion.
<br><br>
<b>User Stories:</b> US 03.05.01
</td>
</tr>
</table>

## Admin Delete Campsite Owner Profile

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminOwnerDeleteProfile" src="https://github.com/user-attachments/assets/c5cc45aa-2d83-4383-8d87-efecf5823430" />
</td>
<td valign="top">
After selecting the delete button beside a campsite owner who has violated the policies, the admin is given a warning message for deletion.
<br><br>
Back cancels and returns to the list; Confirm permanently deletes the owner's profile.
<br><br>
<b>User Stories:</b> US 03.02.01, US 03.07.01
</td>
</tr>
</table>

## Admin Browse Campsites

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminCampsitesScreen" src="https://github.com/user-attachments/assets/d23a3a59-436b-483b-a0a9-bd7163c5b2e3" />
</td>
<td valign="top">
Admin can browse the current listings, where they can search by location and filter by date/occupancy. They can view the details of the listing or choose to delete the listing. They can also choose to browse by images.
<br><br>
The "Browse Images" tab switches from the listing view to an image-based view.
<br><br>
<b>User Stories:</b> US 03.04.01
</td>
</tr>
</table>


## Admin Delete Campsites

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminDeleteCampsite" src="https://github.com/user-attachments/assets/7392dd5f-53d9-439c-9851-cfb2d958db2d" />
</td>
<td valign="top">
After selecting the delete button beside a listing, they will be given a warning message for deletion.
<br><br>
Back cancels and returns to the list; Confirm permanently deletes the listing.
<br><br>
<b>User Stories:</b> US 03.01.01
</td>
</tr>
</table>

## Admin Browse Images

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminImagesScreen" src="https://github.com/user-attachments/assets/84336a9f-9b52-4d1e-b277-faeb0fd52a88" />
</td>
<td valign="top">
Since a listing may have multiple images, admin can choose to browse by image to simply remove the image as opposed to the whole campsite listing. Can search by location info and filter by dates/occupancy.
<br><br>
Each image has a "Remove Image" button that deletes only that photo, not the listing.
<br><br>
<b>User Stories:</b> US 03.06.01, US 03.03.01
</td>
</tr>
</table>

## Admin Notifications Log

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminNotifLogsScreen" src="https://github.com/user-attachments/assets/3188f4e3-ccac-44ec-885c-a8607d3c7495" />
</td>
<td valign="top">
Admin can view a log of all notifications sent to users. They can search for notifications and filter by date. Notifications show timestamp, who sent (System or Campsite Owner name), who received the notification, and the contents of the notification. Clicking on sender/recipient takes admin to their profile.
<br><br>
<b>User Stories:</b> US 03.08.01
</td>
</tr>
</table>

## Admin Message Log

<table>
<tr>
<td width="300" valign="top">
<img width="280" alt="AdminMessageLogsScreen" src="https://github.com/user-attachments/assets/407bb48e-42d5-4470-b4dd-cbdfd8b3c48f" />
</td>
<td valign="top">
Admin can browse messages sent from campsite owner to entrants who reserved their campsite. They can view the timestamp, the owner who sent the message, the recipient, and the message contents. They can also search by message and filter by date. Clicking recipient/owner name takes admin to their profile.
<br><br>
<b>User Stories:</b> US 03.12.01
</td>
</tr>
</table>

