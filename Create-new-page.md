# How to Create a New Page in the App
## Create a Composable Function and a UI composable method
Define a new composable function that will represent the UI of the new page and define the MyPrincipalComposable() function that contains the core UI logic. Follow the given structure with the `PlateSwipeScaffold` method:
```kotlin 
@Composable
fun MYNewPage(navigationActions: NavigationActions) {
  val selectedItem = navigationActions.currentRoute()

  PlateSwipeScaffold(navigationActions, selectedItem, showBackArrow = false,
        content = { padding ->
            MyPrincipalComposable(padding)
        })
}
@Composable
fun MyPrincipalComposable(paddingValues: PaddingValues) {...} 
```
# Instruction
## Support Multiple Device Sizes
To ensure your page adapts well to different device sizes, you should utilize weight in your layout. This allows UI components to scale proportionally within their parent container, providing a responsive design across various screen sizes.

- Using Weight: When working with Column or Row, assign weights to child components to distribute space based on their respective proportions. For example:
```kotlin
Row(modifier = Modifier.fillMaxWidth()) {
    Box(modifier = Modifier.weight(1f)) { /* First component (1/3% of the page) */ }
    Box(modifier = Modifier.weight(2f)) { /* Second component takes double the space (2/3% of the page) */ }
```
take a look at it: https://stackoverflow.com/questions/58650272/weights-in-jetpack-compose

- Using Modifier.fillMaxWidth() or Modifier.fillMaxSize() to adjust layout based on available space. Make sure to always fill the entire space of the screen

- Use devices with different size for testing.

## Utility functions
There are a few composables you should use in your project:
- RecipeList, if you want to show a list of recipes for any reason
- SearchBar, if you want to show use a search bar for whatever reason

## Constant 
- For all values (`Int`, `Double`, ...), define them in a separate constants file (`resources/C`) to ensure they are reusable and easily adjustable. Ensure to always comment in which file they appears: 
```kotlin
// MYNewPage
const val MY_CONSTANT = 1500f
```

- For all user-visible text (`String`), they should be externalized into string resource files (`res/values/strings.xml`). Define this way:
```kotlin
<string name="recipe_image">Recipe Image</string>
```

And use it this way:

```kotlin
Text(text = stringResource(R.string.recipe_image))
```

**DO NOT DELETE ANY CONSTANTS NOT IN YOUR FILE!!!**

## Testing
Testing your composable functions is crucial to ensure they behave as expected. Here’s how to set up your tests effectively:

### Setting Up the Composable for Testing
In your test setup, initialize the composable within the setUp method. This ensures that your UI is ready for interaction tests:

```kotlin
@Before
  fun setUp() {
     composeTestRule.setContent {
         MYNewPage(mockNavigationActions, recipesViewModel) // Set up the MYNewPage directly
     }
}
```
### Testing Private Methods
When you need to test private methods or components, use the `useUnmergedTree` parameter to access them. For instance, to verify if a node is displayed, you can use:

```kotlin
composeTestRule.onNodeWithTag("MyTextInButtonInsideAPrivateMethod", useUnmergedTree = true)
    .assertIsDisplayed()
```
This allows you to interact with nodes that might not be part of the primary composable tree.

### Testing Coroutines
For testing coroutines within your composables, wrap your test logic inside runTest {}. This provides a coroutine scope that allows you to control the execution of coroutines. You can also use advanceUntilIdle() to progress time until all coroutines have completed:

```kotlin
@Test
  fun myBeautifulTest() = runTest {
    // Coroutine testing logic here
    advanceUntilIdle()
}
```
Take a look at the official documentation: https://developer.android.com/kotlin/coroutines/test

If your UI includes animations, use `composeTestRule.waitForIdle()` to wait until the animations complete before making assertions.

### Screen Size Considerations
Keep in mind that the CI emulator may have different screen sizes compared to actual devices. Therefore, it’s essential to use weights for layout proportions. This ensures that your UI remains responsive across varying screen sizes. Issues may arise where composables are displayed during local testing but not in the CI environment.

### Handling Interaction Events
For interaction events like swiping, you may need to force specific values to avoid issues with threshold limits. Here’s an example of how to perform a swipe action on a draggable item:

```kotlin
composeTestRule.onNodeWithTag("draggableItem")
    .performTouchInput { swipeRight(0f, 10000f) }
```
By specifying the swipe parameters, you ensure that the interaction behaves consistently, regardless of device configurations.

### Mocking
When testing your composables, you’ll need to mock certain dependencies, specifically `NavigationActions` and your `repository`. Follow these steps for effective mocking:
1. Define mocks:
Create mock instances for `NavigationActions` and `RecipeRepository` (example repositories, use your own) in your test class:

```kotlin
private lateinit var mockNavigationActions: NavigationActions
private lateinit var mockRepository: RecipeRepository
private lateinit var recipesViewModel: RecipesViewModel

@Before
fun setUp() {
    mockNavigationActions = mock(NavigationActions::class.java)
    mockRepository = mock(RecipeRepository::class.java)
    recipesViewModel = RecipesViewModel(mockRepository)
}
```
2. Mocking Navigation Actions: use Mockito to specify how your mock navigation actions should behave. For example:
```kotlin
`when`(mockNavigationActions.currentRoute()).thenReturn(Route.SWIPE)
`when`(mockNavigationActions.navigateTo(Route.AUTH)).then {}
```
This allows your tests to simulate navigation actions without needing the actual implementation.

### ViewModel Testing 
To test the `ViewModel`, focus on the `StateFlow` variables. Check that these variables change appropriately in response to actions. After performing actions in your tests, observe the `StateFlow` changes to verify expected outcomes.
If your ViewModel uses coroutines, make sure to include advanceUntilIdle() to handle coroutine execution properly:
```kotlin
runTest {
    advanceUntilIdle()
    // Verify the expected changes in StateFlow variables here
}
```
This ensures your tests account for any asynchronous operations.

Here is an example of testing side effect of a ViewModel, with coroutines:
```kotlin
@Test
  fun testDraggingNotEnough() = runTest {
    val currentRecipe = recipesViewModel.currentRecipe.value
    //make sure the screen is displayed
    composeTestRule.onNodeWithTag("draggableItem").assertIsDisplayed()

    //simulate a drag event
    composeTestRule.onNodeWithTag("draggableItem").performTouchInput {
      swipeRight(0f, 1f)
      swipeLeft(0f, -1f)
    }
    //wait for the coroutines to be executed
    advanceUntilIdle()
    //wait for UI to be updated
    composeTestRule.waitForIdle()
    //Check the displayedRecipe have changed when swiping in the SwipePage
    assertEquals(currentRecipe, recipesViewModel.currentRecipe.value)
  }
```
### themes

1. Color Usage
- onPrimary, onSecondary, onTertiary: These colors are used for font colors in your UI. They ensure that text remains readable against the backgrounds.
- Primary, Secondary, Tertiary: These colors are used for the backgrounds and composable colors. Use these for buttons, cards, and other UI elements to maintain consistency with the overall theme.

All colors are defined in com/android/sample/ui/theme/Theme.kt. If you need to add colors, please consult with the team first.

2. Typography
For font styling, utilize the Typography defined in com/android/sample/ui/theme/Type.kt. This provides a consistent approach to text styles across your app.

3. Example Usage
Here’s an example of how to apply the theme colors and typography in a text composable:

```kotlin
Text(
    text = "Your Text Here",
    style = MaterialTheme.typography.bodyLarge,
    color = MaterialTheme.colorScheme.onSecondary
)
```
In this example, bodyLarge sets the font style, while onSecondary defines the text color, ensuring it is readable against its background.

### Icons and images
Download locally all icons or images you used for the UI


## Plate Swipe Button
The `PlateSwipeButton` is a reusable composable function designed for the **PlateSwipe** app. This button component provides a consistent style for large buttons across various UI screens in the app, ensuring a unified design and user experience.

## Code Usage

### Import Statement
To use the `PlateSwipeButton`, import it into your Compose UI file:
```kotlin
import com.android.sample.ui.utils.PlateSwipeButton
```

### Parameters
| Parameter  | Type            | Description                              |
|------------|-----------------|------------------------------------------|
| `text`     | `String`        | The text displayed on the button.        |
| `modifier` | `Modifier`      | A Compose `Modifier` to customize the button's appearance and behavior. |
| `onClick`  | `() -> Unit`    | A lambda function to define the button's click behavior. |

---

## Example Usage

Below is an example of how to use the `PlateSwipeButton` in a Composable:

```kotlin
@Composable
fun ExampleScreen() {
    PlateSwipeButton(
        text = "Create Recipe",
        modifier = Modifier,
        onClick = { 
            // Define the action to perform on button click
            println("Button clicked!")
        }
    )
}
```

---

## Design Details

1. **Width & Height**:  
   The button's dimensions are defined by constants:
   - `BUTTON_WIDTH`: Sets the button's width.
   - `BUTTON_HEIGHT`: Sets the button's height.

2. **Rounded Corners**:  
   The corner radius is determined by the `ROUNDED_CORNER_SHAPE` constant, ensuring a polished, modern design.

3. **Colors**:  
   - **Background**: `MaterialTheme.colorScheme.primary`
   - **Text Color**: `MaterialTheme.colorScheme.onPrimary`

4. **Typography**:  
   Text within the button is centered using the `TextAlign.Center` property.

---

## Constants
The following constants are defined in `C.Dimension.CreateRecipeListInstructionsScreen` and `C.Tag.PlateSwipeButton`:

| Constant Name               | Description                               |
|-----------------------------|-------------------------------------------|
| `ROUNDED_CORNER_SHAPE`      | Defines the corner radius for the button. |
| `BUTTON_WIDTH`              | Sets the width of the button.            |
| `BUTTON_HEIGHT`             | Sets the height of the button.           |

---

### Best Practices
- Use `PlateSwipeButton` for all primary actions across the app to maintain visual consistency.
- Pair with appropriate `onClick` actions relevant to the current screen context.
- Leverage the `Modifier` parameter to customize placement and alignment in layouts.


For any updates or customization needs, refer to the `com.android.sample.ui.utils` package.
