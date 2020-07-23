Welcome to the leadiro-exam wiki!

# On this project we have 5 end points:

 **1. /validate/email** - This end point will let you validate email address. If valid will return true and false if not.
 Request Parameter: email
### 
 **2. /validate/postcode** - This end point will let you validate if the post code is existing and if valid the return will be it's region.
 Request Parameter: postcode
### 
 **3. /parse/name** - This end point is cleaning or parsing the name to first name and last name. The response of this are first and last name.
 Request Body: Array of names
### 
 **4. /museum** - This end point is for searching of keyword, response are array of matching ids and titles.
 Request Body: Array of keywords
### 
 **5. /museum/{id}** - This end point is for searching by book id, response is book details
 Request Parameter: id