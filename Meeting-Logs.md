# October 9th, 2026

- Met to discuss our overall gameplan for this project, as well as how we would start on project 2
- Jacob mapped our ideas on the whiteboard as to what we want the screens to look like and how it all connects with eachother.
- After setting an overall gameplan for the screens, we went over most of the User Stories to add to/adjust our initial mapping of the screens.
- We also discussed how the formatting of the code should be. Does every view require a model? Can we reuse views or models for different screens? Will we require Classes for every view, or will we limit our classes to overall features, users, and structures.
- Finally we delegated tasks to everyone. Adam took over the Product Backlog, Nicholas and Jonathan took over CRC cards, and Jacob, Jeel and Joseph took on the Mockups + Storyboard.

Collaboration in between meetups was all through messaging.

# October 18th, 2026

Met up virtually via Google Meets and discussed/worked on the following:

Briefly reviewed CRC cards
Went through the screens of the mockups to ensure they all met the every single user story requirement. Made adjustments where necessary.
Collaborated on filling in the details for these screens and deciding on the features that the screens should represent in the sequencing chart.
Went through each user story on the backlog and decided on the difficulty + priority of each story. Decided to use t-shirt sizes to measure difficulty (s, m, l, xl, xxl).

# Oct 23, 2026

### Current App architecture
[![Missing SVG file](viewmodel_diagram.svg)](Note: Generated with Claude)


### Issue 1: Too many screens
- we go over figma, every member is assigned 1 group/part of screens on sequence board
- we pick a screen as a refrence
- then we go over assigned screen is there is a similarity
- Cut down duplicates, choose a base screen or choose to create one
- 

### Issue 2: Naming Consistency and File/Directory Organization
- Views and with "Screen"
- Views start with "User/Owner/Admin"
- In between is functionality
- No spaces or underscores; only capitalization on new words
- Associated ViewModel is the same name as the view, except "Screen" is replaced with "ViewModel" or "ScreenModel"?
- Models have to end with "Model" 
- Should smaller screens (Calendar, Map) that are reused be named differently?

Examples:
Views:
UserLoginScreen
AdminGettingSomethingScreen

Associated View Models:
UserLoginViewModel
AdminGettingSomethingViewModel

Models (no data flow to screen/view)
- ResositoryModel
- ListingModel

#### File/Directory organization:

- Every model, view, ViewModel has a separate file?
- Associated ViewModel is in the same file with View (what should the file be named)
- Directory based around screen similarities: BaseScreen directory -> other screens BaseScreen is based on?
- 



### Issue 3: Backlog and workflow
- decouple the current backlog
- do we assign each other tasks or do we simply pick ones to work on
- how strict are we going to be with testing, do we need to write tests for every model with Unit Test? Is the one writing the code creating the UnitTest? Or do we just give the finished task to another member to personally test/doublce check? Do we do both?

### Meeting Solutions:

##### Issue 1:
- we will reduce screens as we go, communicating to the chat if we find a screen to remove/change
##### Issue 2:
- Naming convention agreed upon, The file name will be the Screen name and the model and helper functions associated will be in the same file
##### Issue 3:
- we will divide tasks by screens and associated model, then assign the attached user story to the screen by our screen description page and/or wiki.

##### Sprint planning:
We created 7 tasks/screens that encompass half of our user stories that we need to finish by project part 3, if a member has extra time to work on another screen they will add the screen to the backlog, find the associated user story with that screen and assign the user stories and new task to themselves. Once a task is finished it will be moved to the "review" column and update the chat so another member will review it. We also booked our next in person meeting. 

