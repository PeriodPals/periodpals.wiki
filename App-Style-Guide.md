# App Style Guide

The purpose of this page is to 
- serve as a reference for the style that the app should follow
- be consistent with the app style

This page can be constantly updated, modified and re-discussed along the development of the app!


## General Padding and Typography

### Padding
```kotlin
Scaffold(
  modifier = Modifier.fillMaxSize().testTag(SCREEN),
  topBar = { TopAppBar(title = SCREEN_TITLE) },
  bottomBar = {
    BottomNavigationMenu(
      onTabSelect = { route -> navigationActions.navigateTo(route) },
      tabList = LIST_TOP_LEVEL_DESTINATION,
      selectedItem = navigationActions.currentRoute(),
    )
  },
) { paddingValues ->
  LazyColumn(
    modifier =
      Modifier.fillMaxSize().padding(paddingValues)
        .padding(horizontal = MaterialTheme.dimens.medium3, vertical = MaterialTheme.dimens.small3),
    horizontalAlignment = Alignment.CenterHorizontally,
    verticalArrangement = Arrangement.spacedBy(MaterialTheme.dimens.small2, Alignment.CenterVertically),
  ) {
    // Components on the screen should have no padding.
    // However, e.g. profile section, if you need more padding, it should be as follow
    item {
      Text(
        text = ...,
        modifier = Modifier.padding(vertical = MaterialTheme.dimens.small1,
      )
    }
  }
}
```

```kotlin
Card(
  modifier =
    Modifier.wrapContentSize()
      .clip(RoundedCornerShape(size = MaterialTheme.dimens.small2))
      .testTag(AlertListsScreen.NO_ALERTS_CARD),
  elevation = CardDefaults.cardElevation(MaterialTheme.dimens.small1),
) {
  Column(
    modifier = Modifier.wrapContentSize().padding(MaterialTheme.dimens.small3),
    horizontalAlignment = Alignment.CenterHorizontally,
    verticalArrangement =
      Arrangement.spacedBy(MaterialTheme.dimens.small2, Alignment.CenterVertically),
  ) {
    ...
  }
}
```


### Typographies
The typographies font size are adapted to the screens' size. However, there are only a few ones that have been set from the `Typography`:
| Text Style        | Usage                                                  | Example                                           |
|-------------------|--------------------------------------------------------|---------------------------------------------------|
| `headlineMedium`  | Big `Button`s                                          | `CreateAlertScreen`'s `Button`                    |
| `headlineSmall`   | `TabRow`'s `Tab` text                                  | `Tab`s in `AlertListsScreen`                      |
| `titleLarge`      | Extra big textx                                        | `AuthenticationWelcomeText`                       |
| `titleMedium`     | `TopAppBar` title                                      | `TopAppBar`'s title `Text`                        |
| `titleSmall`      | "Sections" on screens                                  | "Name" field on `ProfileScreen`, `ProfileSection` |
| `bodyLarge`       | **Short** and big instructions on screens              | Authentication screens' instruction texts         |
| `bodyMedium`      | Smaller / long instructions on screens, normal buttons | Profile's description and save button             |
| `labelLarge`      | `placeholder` in `OutlinedTextField` + `DropDownMenu`s | `OutlinedTextField`s, `DropdownMenu`s, alert's name |
| `labelMedium`     | `label` in `OutlinedTextField` + `DropDownMenu`s       | `OutlinedTextField`s, `DropdownMenu`s, alert's data & edit button text |
| `labelSmall`      | `BottomNavigationBar`s texts                           | `NavigationBarItem`'s label's text                |


If further typographies will be needed, the above will be updated.

### Example templates

```kotlin
// Outlined Text Fields, example with email
var isFocused by remember { mutableStateOf(false) }

OutlinedTextField(
  modifier =
   Modifier.fillMaxWidth().wrapContentHeight().testTag(testTag).onFocusEvent { focusState ->
      isFocused = focusState.isFocused
   },
   value = email,
   onValueChange = onEmailChange,
   textStyle = MaterialTheme.typography.labelMedium,
   label = {
     Text(
       text = "Email",
       style =
         if (isFocused || email.isNotEmpty()) MaterialTheme.typography.labelSmall
         else MaterialTheme.typography.labelMedium)
  })
```

```kotlin
// General instruction texts
Text(
  modifier = Modifier.fillMaxWidth().wrapContentHeight().testTag(testTag),
  text = ...,
  textAlign = TextAlign.Center,
  style = MaterialTheme.typography.bodyLarge)
```

```kotlin
// Buttons
Button(
  modifier = Modifier.wrapContentSize().testTag(testTag),
  onClick = ...,
  enable = true,
  shape = RoundedCornerShape(50),
) {
  Text(text = text, style = MaterialTheme.typography.bodyMedium)
}
```


## Basic Rules
_Note: This wiki page is mostly a paraphrasing and summary of the style guide found in https://m3.material.io/_.

These are the very basic rules to follow when implementing the design.

### Standard way of implementing the UI

- Investigate what is the **standard way of implementing UI**. 
- For instance, for dialogs, use the `Dialog` composable: https://developer.android.com/develop/ui/compose/components/dialog

### Contrast

- Use high contrast.
- **Contrast ratios**: represent how different one color is from another color. The greater the difference in relative luminance between the colors, the greater the difference between the colors.


| Text type                                                    | Color contrast ratio         |
|--------------------------------------------------------------|------------------------------|
| Large text (at 14 pt bold/18 pt regular and up) and graphics | 3:1 against the background   |
| Small text                                                   | 4.5:1 against the background |

### Structure
- Place important actions at the top or bottom of the screen (reachable with shortcuts)
- Place related items of a similar hierarchy next to each other

### Headings 
- Identify headings based on content hierarchy, rather than visual styling
- Headings should not skip a level, for example, don't go from H2 to H4 without using an H3 
- Map content on your pages to headings (H1–H6) in sequential order based on the hierarchy of your content
- A single H1 for the page title is recommended

| Heading | Font size (in dp) |
|---------|-------------------|
| H1      | 32                |
| H2      | 24                |
| H3      | 21                |
| H4      | 16                |
| H5      | 12                |
| H6      | 11                |

### Target sizes

- Touch targets are the parts of the screen that respond to user input, extending beyond the visual bounds of an element.
<img src="https://github.com/user-attachments/assets/677c3523-ebce-4a63-8c76-b87345ea80b9" width="600"/>

<img src="https://github.com/user-attachments/assets/7717efdd-a58c-4270-a415-31092a30b4ce" width="600"/>

### Design Tokens

* Design tokens point to style values like colors, fonts, and measurements
* Use design tokens instead of hardcoded values
* Each token is named for how or where it’s used (for example, md.fab.container.color sets the container color for a FAB)
* Even if a token’s end value is changed, its name and use remain the same
* They ensure consistency between the mock-up and the implementation
* A token consists of:
    - A code-like name, such as **md.ref.palette.secondary90**
    - An associated value, such as **#E8DEF8**

<img src="https://github.com/user-attachments/assets/2b7c680e-0b3d-49dd-a9e4-6c26866d4f3b" width="600"/>

* Types of tokens:
    - **Reference tokens**: All available tokens with associated values
    - **System tokens**: Decisions and roles that give the design system its character, from color and typography, to elevation and shape
    - **Component tokens**: The design attributes assigned to elements in a component, such as the color of a button icon


## Theme
From #16 [comments](https://github.com/PeriodPals/periodpals/issues/16#issuecomment-2411557414)