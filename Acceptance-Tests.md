## Content 
* [App Image Icon Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#app-image-icon-test)
* [Advanced Search Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#advanced-search-test)
* [Settings Icon Test (part of menu enhancements)](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#settings-icon-test)
* [Home Listings Page Test (incl. item picture)](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#home-listings-page-test)
* [Item's Description Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#items-description-test)
* [Menu Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#bottom-menu-test)
* [Sign Up Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#sign-up-test)
* [Login Button Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#login-button-test)
* [Profile Page Test (incl. enhancements)](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#profile-page-test)
* [Favorites Page Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#favorites-page-test)
* [Add Item Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#add-item-test)
* [Advanced and Category Search Test](https://github.com/davidberard2/SOEN341GROUPC/wiki/Acceptance-Tests#advanced-and-category-search-test)

***



### [App Image Icon Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the app image icon (a lime) is apparent on different platforms.
* Expected results: The app image icon should appear on the emulator or on the user's android phone.
* The user should: 

    Emulator:
    * 1 . Launch Android Studio 
    * 2 . Click on emulator icon (green start symbol) 
    * 3 . Locate the app, by looking at the app image icon

    Android Phone:
    * 1 . Launch Android Studio 
    * 2 . Download the app on an android phone 
    * 3 . Locate the app, by looking at the app image icon

* Actual results: The app image icon (a lime) appears on both the emulator and an android phone. / **PASS**


### [Advanced Search Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the app's search feature can filter through the listings.
* Expected results: The advanced search feature should allow users to filter the listings. Each letter added to the current string in the search should atomically update and should display the listings containing the current string of letter(s) inputted). If no input, no filtering should be performed in the background.
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and go on the home listings page (far left bottom menu icon)
    * 4 . Locate and press in the input search area (top of page) 
    * 5 . Tap a letter from the keypad (preferably one contained in the listings name) 
    * 6 . Repeat step 3 until desired filtering is achieved 

* Actual results: When a letter is added to the current string in the search, the filtering is atomically updated and displays the listings containing the current string of letter(s) inputted. When there is no input by the user, listings does not change. / **PASS**


### [Settings Icon Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the settings icon is visible and functional.
* Expected results: The settings icon should be visible on the home listings page. Moreover, when clicking the icon, both the login and sign up button should appear, if logged out. Additionally, only the logout button should appear when logged in.
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and navigate to the home listings page (top right)
    * 3 . Press the settings icon 

* Actual results: The settings icon is visible on the home listings page. Moreover, when clicking the icon, both the login and sign up button appear, when logged out. On the other hand, only the logout buttons appears when logged in. / **PASS**


### [Home Listings Page Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if items with their attributes appear on the listings page. Additionally, it will check if it is an infinite scroll page which depends on the number of items listed.
* Expected results: Items' cards should be apparent with their respective name, price and picture. Thus, the page length should depend on the number of items and therefore should be an infinite scroll page.
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and navigate to the home listings page with the bottom menu (left most tab)
    * 3 . Try scrolling the page (the scrolling should be limited to the number of items displayed)


* Actual results: Items' cards is apparent along with their respective name, price and picture. Thus, the page length depends on the number of items and therefore has the infinite scroll capability. / **PASS**


### [Item's Description Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if each item for sale contains a the following name, picture, price and short description.
* Expected results: When clicking on any item for sale, its name, picture, price and a short description should be visible.
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and navigate to the home listings page with the bottom menu (left most tab)
    * 3 . Select & click on an item which you would like more information about

* Actual results: When clicking on any item for sale, its name, picture, price and a short description is visible. / **PASS**


### [Menu Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if each tab in the bottom menu work and illustrates the correct content.
* Expected results: Each tab in the bottom menu should work and represents the correct content. Menu tabs include: home listings, search, add item, profile and favourites.
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and navigate to the home listings page with the bottom menu (left most tab)
    * 3 . Locate and navigate to the search page with the bottom menu (right of home listings tab)
    * 4 . Locate and navigate to the add item page with the bottom menu (right of home search tab)
    * 5 . Locate and navigate to the profile page with the bottom menu (right of add item tab)
    * 6 . Locate and navigate to the favourites page with the bottom menu (right most tab)

* Actual results: Every tab in the bottom menu works and represents the correct content (the exact content for each page is represented in another test). / **PASS**


### [Sign Up Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the user is able to input the required date and to successfully sign up, hence create a new account.
* Expected results: The new app user should be able to input his/her personal information in order to create an account. Once the account is created, the user could use the login feature. 
* The user should: * This is for any sign up button throughout the app*
    * 1 . Press sign up button
    * 2 . Input first name
    * 3 . Input last name
    * 4 . Input email address 
    * 5 . Input phone number
    * 6 . Input ZIP code
    * 7 . Input phone number
    * 8 . Input/ confirm phone number
    * 9 . Press sign up

* Actual results: The new app user is able to input first personal information in order to create an account. Once the account is created, the user could use the login feature. When the sign up button is pressed, a notification appears stating "signed up". / **PASS**


### [Login Button Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the user is able to input the required date in order to successfully login
* Expected results: Current app user should be able to input personal email address and password which should allow the user to login into his/her personal account.
* The user should: * This is for any login button throughout the app*
    * 1 . Press login button
    * 2 . Input email address (linked to account)
    * 3 . Input password (linked to account)
    * 4 . Press login 

* Actual results: Current app user is able to input personal email address and password which allows the user to login into his/her personal account. A small notification indicates "logged in". / **PASS**


### [Profile Page Test (includes ehancements](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the current app users with an account can access his/her profile and change their personal information.
* Expected results: Current app users should be able to login and change their personal information at their own discretion, this includes name, address, profile picture, etc. Once finished, they could simply press the logout button.
* The user should: 
    * 1 . Launch the app
    * 2 . Locate and select profile tab on bottom menu bar (second to last tab to the right)
    * 3 . If logged out, select sign up (if no account) or login with email and password
    * 4 . When logged in, user can select the text field they wish to modify
    * 5 . Modify the text field 
    * 6 . Repeat step 4 and 5 to their discretion
    * 7 . User may also choose to change the image my selecting the image of their choice 
    * 8 . User can either logout or continue browsing the listings page 

* Actual results: The profile page is fully customizable when the user is logged in under his/her account.Once finished with their modifications, users can either logout from the profile page or continue browsing the listings page. / **PASS**


### [Favorites Page Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the user can add items to his favourites list.
* Expected results: Current app users should be able to view their list of favorite items in the favorites listing page. 
The item cards should be displayed exactly as those in the home listings page
* The user should: 
    * 1 . Launch the app
    * 2 . Locate and select favorites tab on bottom menu bar (last tab to the right)
    * 3 . If logged out, sign in by going to the profile page.
    * 4 . When logged in, the user can view and select item listing in the favorites listing page.

* Actual results: The favorites listing page is filled with all the favorite items of the current user. The item cards
are displayed exactly as those in the home listings page. / **PASS**


### [Add Item(s) Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if a user can add an item for sale.
* Expected results: When pressing the "add item" button (the "+" sign on the bottom menu), a new page with a form should appear. The form should contain the following text input fields: item's name, price, description and  picture of the item. When the inputs are filled, the user should be able to press the "add item" button in order to add this item to the listings' page.
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and press on the add items tab (bottom menu, "+" sign) 
    * 3 . On the new page, input the desired data in the text fields: item's name, price and description
    * 4 . Add a picture from your phone's photo gallery 
    * 5 . Press on the "add item" button to add the item to the listing's page

* Actual results: When pressing the "add item" button (the "+" sign on the bottom menu), a new page with a form appears. The form contains the following text input fields: item's name, price, description and picture. When the inputs are filled, the user is able to press the "add item" button in order to add this item to the listings' page. / **PASS**


### [Advanced and Category Search Test](https://github.com/davidberard2/SOEN341GROUPC/issues/81)
* This test will evaluate if a user can filter a search by name, price range and category (two level) 
* Expected results: When inputing values in the name, price range field and selecting a category (not all should be required to be filled) and pressing the "search" button, only the items matching those input fields and categories should be returned and displayed. 
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and press on search tab (bottom menu, magnifying glass icon) 
    * 3 . On the advanced and category search page, input the desired data in the text fields: name or characters, price (min and max) 
    * 4 . Select the category desired from the two pull down menus (two levels) if desired
    * 5 . Press on the "Search" button 

* Actual results: When inputing values in the name, price range field and selecting the category (not all are required to be filled) and pressing the "search button", only the items matching those input fields and categories are returned and displayed.  / **PASS**
