# How to Create a New Page in the App
## Create a Composable Function and a UI composable method
Define a new composable function that will represent the UI of the new page and define the MyPrincipalComposable() function that contains the core UI logic. Follow the given structure :
```kotlin 
@Composable
fun MYNewPage() {
  val selectedItem = navigationActions.currentRoute()

  Scaffold(
      modifier = Modifier.fillMaxWidth(),
      topBar = {
        TopAppBar(
            title = { Text("PlateSwipe") },
            colors =
                TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.background,
                ),
            modifier = Modifier.testTag("topBar"))
      },
      bottomBar = {
        BottomNavigationMenu(
            onTabSelect = { tab -> navigationActions.navigateTo(tab) },
            tabList = LIST_TOP_LEVEL_DESTINATIONS,
            selectedItem = selectedItem)
      }) { paddingValues ->
        MyPrincipalComposable()
      }
}
@Composable
fun MyPrincipalComposable() {...} 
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
