## Which database are we using?

In this project we're using PostgreSQL. PostgreSQL is a relational database, so it has limitations like being unable to create lists inside a table. Because of these limitations sometimes we have to think outside the typical programming solutions that we do.

Without further ado, we'll explain how to add or modify tables with Django.

## Adding or modifying tables

In order to add a table we have to create a class that uses a Django.models in the models.py file inside an app. Inside the class that we've done we can declare the columns that the table will use.
After adding the new table, or modifying an existing one, we have to do the next commands on our console:

python manage.py makemigrations

And after everything checks all right:

python manage.py migrate

After these steps you should find in the database that you have updated the tables.

## Admin page

After modifying the tables we want to be able to modify or add new items to the tables. In order to do so we can do it via console commands, programming or using the admin page, which is the easiest and most visual way.

To access the admin page we can go to the page http://127.0.0.1:8000/admin/ with the credentials being user 'admin' and password '1234'.

To add the table to the admin page we have to go to the admin.py file and add:

admin.site.register(TABLE_NAME)

After reloading the admin page we should be able to see the updated table.