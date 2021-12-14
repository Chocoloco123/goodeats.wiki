![goodeats_db_schema](https://res.cloudinary.com/dsz4sha80/image/upload/v1639459564/Yelp_Clone_4_c5xxw9.png)

---

**dbdiagram.io link**

```
https://dbdiagram.io/d/61b7b4b78c901501c0ee92b3
```

**dbdiagram.io string**

```
Table Users {
  id integer PK
  username varchar
  email varchar
  hashedPassword varchar
  createdAt timestamp
  updatedAt timestamp
}

Table Reviews {
  id int PK
  userId int
  businessId int
  rating int
  answer text
  createdAt timestamp
  updatedAt timestamp
}

Table Business {
  id int PK
  name varchar
  address varchar
  city varchar
  state varchar
  zipCode varchar
  lat decimal
  lng decimal
  stars decimal
  review_count int
  is_open int
  categoryId int
  hours text
  ownerId int 
  imageUrl varchar
  createdAt timestamp
  updatedAt timestamp
}

Table Categories {
  id int PK
  name varchar
  created_at timestamp
  updated_at timestamp
}

Table Images {
  id int PK
  imageUrl varchar
  businessId int
  userId int
}

Ref: Users.id < Business.ownerId
Ref: Users.id < Reviews.userId
Ref: Business.id < Reviews.businessId
Ref: Categories.id < Business.categoryId
Ref: Business.id < Images.businessId
Ref: Users.id < Images.userId
```