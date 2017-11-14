This is the data layout that we will be using in our Firebase database. Since everything is stored in json format, it will be up to the developers to ensure that they are following the proper structure, as it is not enforceable (as far as we know. More research is currently being done on this).

Firebase has two main sections: Authentication (where login data i.e. email is kept along with an encrypted password) and Database (where the rest of the data is stored).

Authentication format: 
- Identifier: User's email
- User UID: User's unique identifier string
- Password: Encrypted password. Not accessible. Authentication is handled by Firebase. This means that you send an identifier (email) to firebase along with a string password, and Firebase will respond whether or not the login was successful.

Database format:
Items: Parent of all items.
- Item id: Parent of item data. Needs to be a unique item id.
  - Name: Name of the item
  - Description: Item description
  - UID: User's UID
  - Price: Price of the item
  - ImageURL: Link to the item's image.
  - CategoryID: ID of the category to which it belongs.
  - SubCategoryID: ID of the sub-category to which it belongs.

Categories: Parent of all categories.
- CategoryID: Parent of all sub-categories. Needs to be a unique category id.
  - Name: Name of the Category        
  - SubcategoryID: Parent of subcategory information.     
     - Name: Name of the subcategory

UserData: Parent of all users' data
- UID: Firebase's Unique Identifier for that user.
  - Favorites: 
    - Item Id: true
  - FirstName: First name of the user
  - ImageURL: URL of user's profile image
  - LastName: Last name of the user
  - Phone: Phone number
  - Zip: Zip code


    

