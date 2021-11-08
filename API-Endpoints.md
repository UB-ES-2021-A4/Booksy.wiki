In this page are explained, as an overview, the endpoints of the API and the different options that they grant. The given paths will be only the resource path, we asume that you have already introduced the hostname and the port, if necessary.

 # /admin
> :warning: **This option should only be used when debugging**
This resource gives access to the admin portal provided by Django. It's useful for debugging and administrative purposes.

# api/login/
> OPTIONS: POST
## POST
This endpoint gives the access to the log in resource. In order to do it you have to provide a username and password. The returned data should be a token for the user.

# api/signUp/
> Options: GET, POST

## GET
Non idea

## POST
This request needs: 


# api/product/
> Options: GET, POST, PATCH, DELETE

## GET
The get option retrieves a list of all the products in the web's database. There can be two attributes provided: `?id=X`, will return only the product with the given ID. `?category='XX'`, will return a list of all the products with the given category.

## POST
Requires:
`category`: Two char long category code.
`user`: id number of an existing username.
`title`: String up to 250 chars.
`description`: String up to 1000 chars.
`author`: String up to 50 chars.
`price`: Float.

An image should be asked by the frontend in another step.

## PATCH
Requires:
`id`: Integer id of the existing product.
`category`: Two char long category code.
`user`: id number of an existing username, must be the creator of the product in the first place.
`title`: String up to 250 chars.
`description`: String up to 1000 chars.
`author`: String up to 50 chars.
`price`: Float.

## DELETE
Requires:
`?id=X`: Integer with the id number on the search bar.
`user auth`: The user deleting the item has to be authorized to check if the user deleting the product is the one who uploaded it.


