# App Style Guide

The purpose of this page is to 
- serve as a reference for the style that the app should follow
- be consistent with the app style

This page can be constantly updated, modified and re-discussed along the development of the app!


## Padding
| Variable Name          | Default Value | Description/Usage                                       |
|------------------------|---------------|---------------------------------------------------------|
| `extraSmall`           | 0.dp          | Not yet used.                                           |
| `small1`               | 0.dp          | Spacing between SOME (not all) elements of alerts cards <br> In small button (edit alert), space between the icon and the text. |
| `small2`               | 0.dp          | `Scaffold`'s `LazyColumn` vertically `spacedBy()`. <br> Add spacing to the top of a component on a screen (see `ProfileSection`) <br> In a button, space between the icon and the text. |
| `small3`               | 0.dp          | `Scaffold`'s `LazyColumn` vertical padding. <br> `Card`'s horizontal padding (and spacing for alert item). |
| `medium1`              | 0.dp          | Auth screens' in-between padding. <br> Auth's `Box` horizontal padding. |
| `medium2`              | 0.dp          | Not yet used.                                           |
| `medium3`              | 0.dp          | `Scaffold`'s `LazyColumn` horizontal padding.           |
| `large`                | 0.dp          | Auth screen's `LazyColumn`'s horizontal padding.        |
| `borderLine`           | 1.dp          | Auth's `Box`'s border <br> `HorizontalDivider` `thickness` <br> If needed, a `Button`'s border  |
| `buttonHeight`         | 40.dp         | Not yet used, but should be used (?).                   |
| `buttonRoundedPercent` | 50            | `Button`'s `shape` is `RoundedCornerShape(%)`. <br> Whatever component that needs round ends on left and right. |
| `cardElevation`        | 4.dp          | `Card`'s `elevation = CardDefaults.cardElevation(...)`. |
| `cardRounded`          | 12.dp         | `Card`'s `shape` is `RoundedCornerShape(size = ...)`.   |
| `iconSize`             | 0.dp          | Normal `Icon`'s `Modifier.size(...)`.                   |
| `iconSizeSmall`        | `iconSize * 2 / 3` | Smaller `Icon`s' size (e.g. alert's cards).        |
| `profilePictureSize`   | 190.dp        | `GlideImage`'s `Modifier.size(...)`.                    |


## Typographies
The typographies font size are adapted to the screens' size. However, there are only a few ones that have been set from the `Typography`:
| Text Style        | Usage                                                  | Example                                           |
|-------------------|--------------------------------------------------------|---------------------------------------------------|
| `headlineMedium`  | Big `Button`s                                          | `CreateAlertScreen`'s `Button`                    |
| `headlineSmall`   | `TabRow`'s `Tab` text                                  | `Tab`s in `AlertListsScreen`                      |
| `titleLarge`      | Extra big textx                                        | `AuthenticationWelcomeText`                       |
| `titleMedium`     | `TopAppBar` title                                      | `TopAppBar`'s title `Text`                        |
| `titleSmall`      | "Sections" on screens                                  | "Name" field on `ProfileScreen`, `ProfileSection` |
| `bodyLarge`       | **Short** and big instructions on screens              | Authentication screens' instruction texts         |
| `bodyMedium`      | Smaller / long instructions on screens <br> Normal buttons | Profile's description and save button             |
| `labelLarge`      | `placeholder` in `OutlinedTextField` + `DropDownMenu`s | `OutlinedTextField`s, `DropdownMenu`s <br> Alert's name |
| `labelMedium`     | `label` in `OutlinedTextField` + `DropDownMenu`s       | `OutlinedTextField`s, `DropdownMenu`s <br> Alert's data & edit button text |
| `labelSmall`      | `BottomNavigationBar`s texts                           | `NavigationBarItem`'s label's text                |

If further typographies will be needed, the above will be updated.


## Example templates
### **IMPORTANT: the layout of the scaffold**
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

### Other components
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

## Color Scheme
Light and Dark `ColorScheme` have parameters :
| **Parameter**             | **Usage**                                                              |
|---------------------------|------------------------------------------------------------------------|
| `primary`                 | Displayed most frequently, `primary` background.                       |
| `onPrimary`               | `Text` & `Icon` on `primary` background elements.                      |
| `primaryContainer`        | Containers (e.g. sections / cards) on `primary`.                       |
| `onPrimaryContainer`      | `Text` & `Icon` on `primaryContainer` background elements.             |
| | |
| `secondary`               | `FloatingActionButton`, selection controls, highlighting selected text, links and headlines. |
| `onSecondary`             | Color used for text/icons on secondary background elements, providing readability on secondary UI components. |
| `secondaryContainer`      | Background color for containers with a secondary color, providing a distinct section for secondary content. |
| `onSecondaryContainer`    | Color used for text/icons on secondary container background elements. |
| `tertiary`                | Tertiary color used for accent elements or special UI components that need to stand out. |
| `onTertiary`              | Text/icons color for tertiary background elements, ensuring accessibility and readability. |
| `tertiaryContainer`       | Background color for tertiary-themed containers or cards, making them distinct in design. |
| `onTertiaryContainer`     | Color used for text/icons on tertiary container background elements. |
| `error`                   | Color used to represent error states, warning messages, or alerts. |
| `onError`                 | Text/icons color used for error messages, ensuring legibility on error backgrounds. |
| `errorContainer`          | Background color for error states, like error boxes or alert containers. |
| `onErrorContainer`        | Color used for text/icons on error container background elements. |
| `background`              | General background color for the screen or larger surfaces, providing a consistent overall look. |
| `onBackground`            | Text/icons color used on background elements, ensuring good contrast for readability. |
| `surface`                 | Color for surfaces like cards, modals, and dialogs, creating the primary content area of the UI. |
| `onSurface`               | Text/icons color used on surface elements, ensuring readability over surface background colors. |
| `surfaceVariant`          | Variant color used for surfaces that are visually distinct but still part of the general content structure. |
| `onSurfaceVariant`        | Color for text/icons on surface variant background elements, ensuring contrast. |
| `outline`                 | Used for outlining components or borders, providing a subtle visual separation. |
| `outlineVariant`          | Color for variant outlines or borders, often for secondary or less prominent components. |
| `scrim`                   | Used for a dark overlay effect, often for dimming the background or modal effects. |
| `inverseSurface`          | Color for surfaces in dark mode or inverse themes, providing a dark background for components in such modes. |
| `inverseOnSurface`        | Color used for text/icons on inverse surfaces, ensuring contrast in dark modes. |
| `inversePrimary`          | Color for primary UI elements in inverse or dark mode themes. |
| `surfaceDim`              | Dimmed surface color used for inactive or less prominent content, often in disabled states. |
| `surfaceBright`           | Bright surface color used for highlighted or active content, providing a high contrast for visibility. |
| `surfaceContainerLowest`  | Used for the lowest level of containers in a design hierarchy, providing subtle differentiation. |
| `surfaceContainerLow`     | Color for low-level container surfaces, slightly elevated but not as prominent as higher containers. |
| `surfaceContainer`        | Default container surface color, used for most general containers in the UI. |
| `surfaceContainerHigh`    | Color for high-level container surfaces, often elevated or with high prominence. |
| `surfaceContainerHighest` | Used for the highest level of container surfaces, providing maximum elevation or prominence. |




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