# Routes
 
# # Frontend Routes

Content: Log in Page Route: /login

Content: Sign Up Page Route: /signup

Content: Main home page Route: /dashboard

Content: Activity Page showing all comments etc. Path: /activity

Content: Expenses Path: Expenses

Content: Friend page  Path: /friends/:friendId

content: group page Path: /groups/groupid

Content: Bill Path: /Bill/Bill_id

Content: Comments: /Bill/id/comments

# # BackEnd Routes

users

GET /api/users - returns the user information for the User Search feature

POST /api/users - sign up

GET /api/bills - returns relevant Bills

GET /api/bills/:id - returns Bill

POST /api/bills- creates a Bill

PATCH /api/bills/:id - edit a Bill

DELETE /api/bills/:id - remove a Bill

splits

POST /api/splits - Split a Bill

DELETE /api/splits - Delete a Split

comments

post api/splits - comment a bill

delete /api/comments -delete a comment
