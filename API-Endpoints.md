In this page are explained, as an overview, the endpoints of the API and the different options that they grant. The given paths will be only the resource path, we assume that you have already introduced the hostname and the port, if necessary.

 # /admin
> :warning: **This option should only be used when debugging**
This resource gives access to the admin portal provided by Django. It's useful for debugging and administrative purposes.

# api/account/login/
> OPTIONS: POST
## POST
This endpoint gives the access to the log in resource. In order to do it you have to provide a username and password. The returned data should be a token for the user.

# api/account/signup/
> Options: GET, POST

## GET
Non idea

## POST
This request needs: 


# api/product/
> Options: GET, POST, PATCH, DELETE

## GET
The get option retrieves a list of all the products in the web's database. There can be two attributes provided: `?id=X`, will return only the product with the given ID. `?category='XX'`, will return a list of all the products with the given category.
If  `?search='string'` is provided, the endpoint will return a list of all the products containing the requested string, being case insensitive.

## POST
Requires:<br/>
`category`: Two char long category code.<br/>
`user`: id number of an existing username.<br/>
`title`: String up to 250 chars.<br/>
`description`: String up to 1000 chars.<br/>
`author`: String up to 50 chars.<br/>
`price`: Float.<br/>
<br/>
An image should be asked by the frontend in another step.

## PATCH
Requires:<br/>
`id`: Integer id of the existing product.<br/>
`category`: Two char long category code.<br/>
`user`: id number of an existing username, must be the creator of the product in the first place.<br/>
`title`: String up to 250 chars.<br/>
`description`: String up to 1000 chars.<br/>
`author`: String up to 50 chars.<br/>
`price`: Float.<br/>
<br/>
## DELETE
Requires:<br/>
`?id=X`: Integer with the id number on the search bar.<br/>
`user auth`: The user deleting the item has to be authorized to check if the user deleting the product is the one who uploaded it.<br/>


# api/product/image/
> Options: GET, POST, PATCH, DELETE
## GET
Requires:<br/>
`?id=XX`: On the search bar, it's the product ID not the image id. This will return the path to the image related to the product.<br/>

## POST
Requires:<br/>
`id`: This ID is the product ID we want to create a relation with.<br/>
`file`: This file will be the image. The name doesn't matter as it will be treated in order to prevent overwriting.<br/>

## PATCH
`id`: This ID is the product ID we want to create a relation with.<br/>
`file`: This file will be the new image. The name doesn't matter as it will be treated in order to prevent overwriting.<br/>
`user auth`: Authenticated user to check if it's the same one who created the product.<br/>

## DELETE

# api/product/category/
> Options: GET
## GET
Returns a list of all the current available categories.<br/>
`category_name`: Code of 2 chars of the category.<br/>
`category_description`: Full string of the category name.<br/>
<br/>
Alternatively, if `?category=XX` is given, the GET request will try to return the `category_name` and the `category_description`.