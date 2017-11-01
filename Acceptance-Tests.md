## Content 


### Test (User Story)
* Brief overview 
* Expected results
* Steps to achieve end goal
* Actual results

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

* Actual results: The app image icon (a lime) appears on both the emulator and an android phone 


### [Advanced Search Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the app's search feature can filter through the listings.
* Expected results: The advanced search feature should allow users to filter the listings. Each letter added to the current string in the search should atomically update and should display the listings containing the current string of letter(s) inputted). If no input, no filtering should be performed in the background.
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and go on the home listings page (far left bottom menu icon)
    * 4 . Locate and press in the input search area (top of page) 
    * 5 . Tap a random letter from the keypad 
    * 6 . Repeat step 3 until desired filtering is achieved 

* Actual results: When a letter is added to the current string in the search, the filtering is atomically updated and displays the listings containing the current string of letter(s) inputted. When there is no input by the user, listings does not change.


### [Settings Icon Test](https://github.com/davidberard2/SOEN341GROUPC/issues/60)
* This test will evaluate if the settings icon is visible and functional.
* Expected results: The settings icon should be visible on all fragments. Moreover, when clicking the icon, both the login ... should ....
* The user should: 
    * 1 . Launch the app 
    * 2 . Locate and go one of the pages (top right)
    * 3 . Press the settings icon 
    * 4 . If logged in, a logout button should appear. If logged out out, go to step 5.
    * 5 . If logged out, a login button should appear.

* Actual results: