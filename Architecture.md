This page provides a detailed description of the app’s architecture. It begins with an overview of the general architecture, followed by the specific MVVM pattern applied to each data class.

# General Architecture

This section outlines the general structure and flow of the application, showcasing how the components interact to ensure a seamless user experience.

*Image Placeholder*

# Specific Architecture

## Data Classes

### Recipes

The `Recipes` represents recipes within the app, including properties such as ingredients, instructions, and associated metadata.

*Image Placeholder*

### Ingredient

The `Ingredient` class captures the details of individual ingredients, including their name, quantity, and image information.

*Image Placeholder*

### FridgeItem

The `FridgeItem` class models items stored in the fridge, allowing users to track ingredients they already have at home.

*Image Placeholder*

### Users

The `User` represents user profiles, including their created recipes, liked recipes and virtual fridge item.

*Image Placeholder*

## Images

### Retrieving Images from OpenFoodFacts

In the app, ingredient data is sourced from OpenFoodFacts, which includes URLs pointing to ingredient images. These images are retrieved, stored in Firebase Storage, and a new URL is generated. This URL is then associated with the respective ingredient object within the app.

*Image Placeholder*

### Storing Images Locally

When storing ingredients or recipes locally, Firebase Storage URLs cannot be used directly. Instead, the app saves these images locally and generates a URI to reference them. This locally generated URI replaces the URL in the associated object, ensuring compatibility with offline functionality.

*Image Placeholder*

---

