# React Component Hierarchy

## Functional Component Hierarchy 

* Root
  * App
    * NavBar 
    * MainPage
    * Footer

# Nav Bar
* Nav Bar
  * Components
      SessionButtonsContainer + SessionButtons
      * State: session

# Session
* SessionFormConatiner + SessionForm


# Main DashBoard Component
* Left Nav Component
* DashBoard Component
  * DashBoard Nav Component
    * Bill Create Form  
    * User Bill Infor
  * Bill Visual Component
    * Visual Chart/Graph

# Left Nav Component
* User Component + Friend Component + Group Component
  * User Component
    * DashBoard Link
    * User Bill Index Link

  * Friend Component
    * Friend Create Button
    * Friend Index 
      * Link to Friend Show

    Group Component
     Group Create Button
    * Group Index 
      * Link to Group Show

# AddingBillContainer + AddBill Form + SplitBillForm
* Bill Add(can be used for friends or groups)
* Split Add(will have a bill id)

# Bill Index Container + Bill Index
* Left Nav Component
* Bill Index Container
  * Bill Index
    * Date
    * how much paid
    * how much user owes

# Friend Show Component
* Friend Show Container + Friend Show
  * Friend Show Container
    * Bill Create Form
    * Bill Index with Friend Bills
* Left Nav Component
* Right Nav Component
  * Bill Index (total with Friend)
  * Bill Index Summary
    * Friend Group Summary
    * Friend Bill Summary



 
