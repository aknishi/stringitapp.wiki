### Components:
*  Root
   *  App
      *  Nav Bar
          *  Login
          *  Signup
      *  WelcomePage
      *  OrderIndexContainer
          * OrderDetail
              * OrderLinesIndexContainer
                  * OrderLinesIndexItem
                  * EditOrderLineFormContainer
      *  OrderFormContainer
      *  UserShowContainer
      *  CustomerFormContainer
      *  RacketIndexContainer
          * RacketIndexItem
      *  RacketFormContainer
      *  CordIndexContainer
          * CordIndexItem
      *  CordFormContainer

### Routes:
* / - Welcome page
* /login - login page
* /signup - sign up page
* /orders - admin order index
* /orders/orderform - create a new order
* /users/customerform - create a new customer
* /users/:userId - user profile
* /users/:userId/myorders - customer order index
* /users/:userId/edit - customer/admin edit pages
* /rackets - racket index
* /rackets/racketform - create a new racket
* /strings - string index
* /strings/stringform - create a new string
* /search - search people, hashtags, places