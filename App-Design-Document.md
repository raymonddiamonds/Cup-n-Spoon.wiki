Welcome to the Cup-n-Spoon wiki!

## **APP DESIGN**

**Objective:**
The app connects those who cafe crawl with a variety of nearby local cafes. Users can tap on a set of filters for it to generate a list of recommendations. (wifi, noise-level, vegan-friendly, laptop-friendy, etc). 

**Audience:**
With such a strong cafe culture in Montreal, the app primarily targets the student community of coffee lovers who enjoy their latte while studying. Whether the user wakes up or finishes class, he or she is able to use the app to locate a cafe that suits his/her needs. 

**Experience:**
As an avid coffee drinker, when I wake up in the morning I want to be able to locate a cafe that fulfills my productivity needs while getting my caffeine fix. 



Apps to compare: Yelp

---


## **TECHNICAL ASPECTS**

**Screens:**
The first screen would be a table view with individual local cafes taking up each table view cell. Once the user taps on a specific cell, the view controller will segue to a new one with more details on the cafe. The user can then add a review about the cafe (wifi, noise level, couch space etc…).( reviews would need to be flaggable) 
[bullets with sub-bullets for element on screen]

## **Paper Prototype Photos**

![img_0585](https://user-images.githubusercontent.com/25166790/28050444-a903fc64-65b2-11e7-9d37-4435a387c1a4.JPG)
![img_0635](https://user-images.githubusercontent.com/25166790/28050448-a92747e6-65b2-11e7-9897-9c0a4e60e0d0.JPG)
![img_0636](https://user-images.githubusercontent.com/25166790/28050446-a9123e5a-65b2-11e7-9a0d-4cbc7d25a266.JPG)
![img_0637](https://user-images.githubusercontent.com/25166790/28050445-a9114810-65b2-11e7-9362-33ceb7fd0259.JPG)
![img_0638](https://user-images.githubusercontent.com/25166790/28050447-a913897c-65b2-11e7-9bd7-59056a6639a9.JPG)







**External services:**
* [list which APIs or external services will your app use?]
Yelp API, Instagram API (post MVP), Firebase (reviews)

Views, View Controllers, and other Classes:
Views:
  *table view cell 

**View Controllers:**
  * Table View Controller (listCafeTableViewController) - add properties (IBoutlets, funcs)
  *Regular View Controller (cafeDetailViewController)
  * AddReviewViewController

**Other Classes:**
  * ReviewService
  * YelpAPIHelper
  * InstagramAPIHelper

-be able to make changes programmatically to our view controllers

**Data models:**
* [list all Parse data models your app will need]
Not sure - maybe firebase for storing reviews?
Include sample json -- firebase database looks like

-cafes
   -yelp_id
       -total_ratings_count: 
       -hashtags
           -slow_wifi_count: 
           -fast_wifi_count:



---

**## MVP Milestones**
_[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]_

**Tasks:**

-reading up on appropriate APIs/SDKs (yelp and insta) (2 days)
-creating list of Cafes to feature (1 day)
-figure out how to use square tiles (0.5 day)
-building Tile View Controller (3 days)
-building the detailed cafe view controller (3 days)
-implementing yelp and insta api with it (2 days)
-building welcome screen (1 day)
-creating graphics (2 days)
-implementing firebase (3 days??)

120 hours

**Week 1: planning your app**
- [x] Figure out how to implement square tiles)
- [x] read up on collection views - 1 hour
- [x] decide collection view or table view
- [x] get started on creating the List Cafe View Controller (Th-T)
- [x] create repository and xcode project - few minutes
- [x] create view controller - 45 minutes
- [x] table/collection view with dummy data - 30 minutes
- [x] custom table view cell storyboard - 30-60 minutes
- [x] subclassing table view cell - 60 minutes
- [x] build detailed cafe view controller
- [x] dd appropriate elements to the view controller and connect IBO/IBAs to the VC (textfields/views/buttons) - 30 minutes
- [x] Read up on Yelp API - 3 hours
- [x] Implement the API - 3 hours
- [x] Write out YelpAPIHelper class - 1.5 hour
- [x] Testing - 30 minutes
- [] Build add review view controller
- [x] Add appropriate elements to the view controller and connect appropriate IBO/IBAs - 30 minutes
- [x] Read up on Yelp Reviews API - 2 hours
- [x] Implement the API - 2 hours

- [ ] Build add review view controller
- [ ] Set up Firebase - HELLA LONG jk 6 hours
     - [ ] initial set up (create dashboard) - 30 mins
     - [ ] 
think of which service structs
each subtask = function 

REPEAT
Test the full reviews function - 45 minutes
Build info view controller (including the report/flag function)
Add table view for about controller, flag controller etc - 30 minutes
Custom table view story board  - 30 minutes
Add flagging view controller - 1 hour
Create Graphics
Figure something out - 4 hours
---- MVP---
Implement Apple Map Kit 


Implement Insta Api
Add filter


Week 3:
* [goals for the week]
*reading up on appropriate APIs (M-W)
*implementing API (Th-F)

Week 4:
* [goals for the week, should be finishing all core features]
*creating welcome screen (M-T)
*creating graphics (W-T)
Week 5:
_starting the polish_
* [goals for the week]