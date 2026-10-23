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
- 