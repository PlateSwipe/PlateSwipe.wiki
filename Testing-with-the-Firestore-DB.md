For testing purposes we will need to change the name of the collection otherwise we will need to regenerate the whole production database. 

This can be made through a few steps:

## 1) Create your collection of Firebase
- Go to the `Firestore` of the PlateSwipe Project
![image](https://github.com/user-attachments/assets/06cd7db8-3782-4fa7-b386-b53b833c4291)

- Create a new collection by clicking on the `start collection`
![image](https://github.com/user-attachments/assets/7b443f04-fa65-4ab0-ada8-44d70adb1904)


- Write a name starting by `test` to let others know that it's a test database and then give it some name:
`test$yourname$`
![image](https://github.com/user-attachments/assets/81dc7973-bed7-44f6-894b-32c310011cf0)


- Click on next to confirm changes and now your database is created.


## 2) Change the name of the constant in the Project

In the `resources/C` file there is a value where you have to paste the name of your collection in order to use your personal test database :
```kotlin
const val FIRESTORE_COLLECTION_NAME = "recipes"
```
Here replace the `"recipes"` by the name of your collection $\rightarrow$ `"test$name$"`

# You re all set !!


# Adding a new Filter to the Swipe Page
1. Add your filter to the `Filter` class so the filter can have as argument the thing you want to filter and this way the code stays more consistent.
2. Then add your filter to the indicated zone in the `filterSearch` method in the `FirestoreRecipesRepository` class.
## If there is not a lot of filters
3. After these steps lauch the application and you need to :
    * Open `LogCat`
    * Perform every combination of possible filters and apply them so you can see the filtered `Recipe`s in the `SwipePage`.
    * Normally, no `Recipe`s should be displayed **THIS IS NORMAL!**
    * In you `LogCat` look for a message like this :
    ![image](https://github.com/user-attachments/assets/4a68aea0-0eec-44c7-85de-3a16f1cdaab9)
    * You need to create the indexing for your combinations of filters
        * **Click on the first link**

4. After clicking on the link, you will be redirected to `Firebase`
    * It will propose to you to create this index, so you need to click on `Save`.
    * You should then see your index building linke in the image :
    ![image](https://github.com/user-attachments/assets/31251484-926e-4c20-9007-cca85ae975b8)
    * Once it's built it should appear this way:
    ![image](https://github.com/user-attachments/assets/2deebce3-52db-4b9b-9162-591f9df74531)
    **You are all set**
## If there is a lot of filters
3. Go on this page, where you can create your index manually : https://console.firebase.google.com/u/0/project/plateswipe/firestore/databases/-default-/indexes
4. You will need to create your index manually :
* Click on `Add index` :
![image](https://github.com/user-attachments/assets/003b15fa-7968-411a-8041-a093ecd0c924)
5. You will then need to add your fields, for example `category` and `time` fields from the `Firestore` database and specify the collection ID:
![image](https://github.com/user-attachments/assets/c67007ba-eced-4bff-a262-884c645d61f3)
6. Once you did this you should see your composite index building.
7. When the index is enabled, **You are all set**

