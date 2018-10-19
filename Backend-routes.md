## HTML
* GET / StaticPagesController #root
## API EndPoints
### users
* GET /api/users 
* GET /api/users/:id - user profile page
* PATCH /api/users/:id 
* POST /api/users
* DELETE /api/users 
### session
* POST /api/session - log in
* DELETE /api/session - log out
### orders
* GET /api/orders 
* GET /api/orders/:id 
* PATCH /api/orders/:id 
* POST /api/orders
### order_lines
* GET /api/orders/:id/order_lines 
* POST /api/orders/:id/order_lines
* PATCH /api/order_lines/:id 
* DELETE /api/order_lines/:id
### rackets
* GET /api/rackets 
* GET /api/rackets/:id 
* PATCH /api/rackets/:id 
* POST /api/rackets
### cords
* GET /api/cords 
* GET /api/cords/:id 
* PATCH /api/cords/:id 
* POST /api/cords