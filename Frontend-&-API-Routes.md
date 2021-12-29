# Frontend Routes

### Landing Page
`'/'`

### About Page

`'/About'` 

### Restaurant Page

`'/restaurants/:id'` 

### New Restaurant Form Page

`'/restaurants/new_restaurant'` 

### Edit Restaurant Form Page

`'/restaurants/:id/edit'` 

### Edit Review Form Page
`'/restaurants/:id/reviews/:reviewId/edit'`

# API Routes

### Landing Page
`GET '/'` 

### Login Form
`GET '/login'`

`POST '/login'`

### Sign up Form
`GET '/sign-up'`

`POST '/sign-up'`

### Log out
`POST '/logout'`

### Single Restaurant Page 
`GET '/<int:id>'`

### Add Restaurant 
`POST '/new'`

### Update Restaurant 
`GET PATCH '/<int:id>/edit'`

### Delete Restaurant 
`GET DELETE '/<int:id>/delete'`

### Restaurant Reviews
`GET '/<int:id>'`

### Add Review
`POST '/<int:id/new'`

### Update Review
`GET PUT '/<int:id>/edit'`

### Delete Review
`DELETE '/<int:reviewId>/delete'`
 
