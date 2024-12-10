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




