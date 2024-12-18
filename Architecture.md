This page provides a detailed description of the app’s architecture. It begins with an overview of the general architecture, followed by the specific MVVM pattern applied to each data class.

# General Architecture

This section outlines the general structure and flow of the application, showcasing how the components interact to ensure a seamless user experience. The original diagram can be found on the [Figma](https://www.figma.com/design/lWFaH9B1YIkVyy45Cva9yk/M3?node-id=526-1216&t=mZfTlI6osyWYOkyQ-1).

![image](https://github.com/user-attachments/assets/5546b135-db79-4219-b172-c8a1145f6564)


# Specific Architecture

## Data Classes

### Recipes

The `Recipes` represents recipes within the app, including properties such as ingredients, instructions, and associated metadata.

![image](https://github.com/user-attachments/assets/4d6c794a-cf5b-461d-afa5-b2a4e44b033b)


### Ingredient

The `Ingredient` class captures the details of individual ingredients, including their name, quantity, and image information.

![image](https://github.com/user-attachments/assets/4c6f7313-e44b-4855-9de0-6b49256979b1)


### FridgeItem

The `FridgeItem` class models items stored in the fridge, allowing users to track ingredients they already have at home.

![image](https://github.com/user-attachments/assets/c815bb91-a10f-4bb0-ab24-d54368bca2b3)


## Images

### Retrieving Images from OpenFoodFacts

In the app, ingredient data is sourced from OpenFoodFacts, which includes URLs pointing to ingredient images. These images are retrieved, stored in Firebase Storage, and a new URL is generated. This URL is then associated with the respective ingredient object within the app.
Here is a schema explaining how we fetch an ingredient from OpenFoodFact and store it inside our Firestore collection. 

![image](https://github.com/user-attachments/assets/8e31ae53-93b4-486b-bdf4-df6eeb220b68)


### Storing Images Locally

When storing ingredients or recipes locally, Firebase Storage URLs cannot be used directly. Instead, the app saves these images locally and generates a URI to reference them. This locally generated URI replaces the URL in the associated object, ensuring compatibility with offline functionality.
Here is a schema explaining how we store locally a recipe.

![image](https://github.com/user-attachments/assets/2fb6ab87-b74b-458b-a0be-cfb2fca5e7b8)


---

