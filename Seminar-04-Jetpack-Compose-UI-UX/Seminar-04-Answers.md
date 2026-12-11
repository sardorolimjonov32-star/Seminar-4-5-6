# Seminar 4 — Jetpack Compose & Modifiers

**Material 3 · Responsive Layout · Jetpack Compose & the Modifier System**  
**Lecture 9 — UI & UX | 42 questions**

> Part A (Questions 1–15) includes answers supplied in the worksheet. Part B and Part C below are completed practice answers. Some questions refer to exact lecture-slide wording or examples that are not included in the question document; those points are marked for checking against the slides rather than guessed.

---

# Part A — Compose Modifier Essentials

## 1. What is a Modifier? Make the padding appear outside the yellow background.

A `Modifier` is an immutable, chainable set of elements that describes how a composable is measured, laid out, drawn, and how it handles input and semantics.

```kotlin
Text(
    text = "Hi",
    modifier = Modifier
        .padding(16.dp)
        .background(Color.Yellow)
)
```

`padding()` comes first, so it reserves empty space around the content. The background is drawn inside the remaining area, leaving space around the yellow rectangle.

## 2. Make the yellow background fill the Text area, with 16dp padding inside it.

```kotlin
Text(
    text = "Hi",
    modifier = Modifier
        .background(Color.Yellow)
        .padding(16.dp)
)
```

The background is applied first and fills the available area. Padding is then added inside the yellow area. Modifier order changes the result.

## 3. Compare clickable before and after padding.

```kotlin
// Larger tap target
Box(
    modifier = Modifier
        .clickable { onIconClick() }
        .padding(12.dp)
        .size(24.dp)
)

// Smaller tap target
Box(
    modifier = Modifier
        .padding(12.dp)
        .clickable { onIconClick() }
        .size(24.dp)
)
```

In the first chain, the clickable area includes the padded region. In the second, padding is applied before clickable, so the clickable area is smaller.

## 4. Make a Continue button fill the available width.

```kotlin
Button(
    onClick = { onContinueClick() },
    modifier = Modifier.fillMaxWidth()
) {
    Text("Continue")
}
```

`fillMaxWidth()` makes the button use all the width offered by its parent.

## 5. Make a Box exactly 12dp by 12dp.

```kotlin
Box(
    modifier = Modifier
        .size(12.dp)
        .background(Color.Green)
)
```

`size(12.dp)` sets both dimensions to 12dp, subject to the parent's constraints.

## 6. Add 16dp horizontal and 8dp vertical padding.

```kotlin
Column(
    modifier = Modifier.padding(
        horizontal = 16.dp,
        vertical = 8.dp
    )
) {
    // Card content
}
```

The `horizontal` value applies to start and end; `vertical` applies to top and bottom.

## 7. Give a Column a light-purple background with 12dp rounded corners.

```kotlin
Column(
    modifier = Modifier
        .background(
            color = Color(0xFFEADDFF),
            shape = RoundedCornerShape(12.dp)
        )
        .padding(16.dp)
) {
    // Card content
}
```

`background()` accepts a shape, and `RoundedCornerShape(12.dp)` creates rounded corners.

## 8. Add a 1dp primary-colored rounded border.

```kotlin
Column(
    modifier = Modifier
        .border(
            width = 1.dp,
            color = MaterialTheme.colorScheme.primary,
            shape = RoundedCornerShape(12.dp)
        )
        .background(
            color = Color(0xFFEADDFF),
            shape = RoundedCornerShape(12.dp)
        )
        .padding(16.dp)
) {
    // Card content
}
```

The border and background use the same shape so their corners match. The border color comes from the Material 3 theme.

## 9. Move a composable 4dp right and 2dp down without changing layout.

```kotlin
Box(
    modifier = Modifier.offset(x = 4.dp, y = 2.dp)
) {
    // Tooltip content
}
```

`offset()` changes the drawn position without changing the space reserved during layout. `padding()` changes layout and can move siblings.

## 10. Give a Row label twice the remaining width of a Switch.

```kotlin
Row(modifier = Modifier.fillMaxWidth()) {
    Text(
        text = "Enable notifications",
        modifier = Modifier.weight(2f)
    )
    Switch(
        checked = isEnabled,
        onCheckedChange = { isEnabled = it },
        modifier = Modifier.weight(1f)
    )
}
```

`weight()` divides the Row's remaining width proportionally. A weight of 2 receives twice the width of a weight of 1.

## 11. Center a logo inside a full-screen Box.

```kotlin
Box(
    modifier = Modifier.fillMaxSize(),
    contentAlignment = Alignment.Center
) {
    Image(
        painter = painterResource(R.drawable.logo),
        contentDescription = null,
        modifier = Modifier.align(Alignment.Center)
    )
}
```

`contentAlignment` centers Box children by default. The child's `align()` can override the parent's default alignment. In this example both are centered intentionally.

## 12. Create a reusable UserAvatar that accepts a Modifier.

```kotlin
@Composable
fun UserAvatar(
    name: String,
    modifier: Modifier = Modifier
) {
    Box(
        modifier = modifier
            .size(48.dp)
            .clip(CircleShape)
            .background(Color.LightGray)
    ) {
        Text(
            text = name.first().toString(),
            modifier = Modifier.align(Alignment.Center)
        )
    }
}

// Caller
UserAvatar(
    name = "Mukhammadamin",
    modifier = Modifier.padding(8.dp)
)
```

A composable should accept `modifier: Modifier = Modifier` and apply it to its root layout. This lets callers add layout or interaction behavior without changing the composable itself.

## 13. Keep Text at its natural size and center it in a full-screen Box.

```kotlin
Box(modifier = Modifier.fillMaxSize()) {
    Text(
        text = "Loading…",
        modifier = Modifier
            .fillMaxSize()
            .wrapContentSize(Alignment.Center)
    )
}
```

`fillMaxSize()` gives the Text the available space. `wrapContentSize(Alignment.Center)` places the text at its natural size in the center of that space.

## 14. Make an Image fill the width and keep a 16:9 ratio.

```kotlin
Image(
    painter = painterResource(R.drawable.product_photo),
    contentDescription = "Product photo",
    modifier = Modifier
        .fillMaxWidth()
        .aspectRatio(16f / 9f),
    contentScale = ContentScale.Crop
)
```

`aspectRatio(16f / 9f)` calculates the height from the available width, keeping a widescreen shape.

## 15. Create a 56dp circular avatar with a 2dp primary ring and centered initial.

```kotlin
Box(
    modifier = Modifier
        .size(56.dp)
        .border(
            width = 2.dp,
            color = MaterialTheme.colorScheme.primary,
            shape = CircleShape
        )
        .padding(2.dp)
        .clip(CircleShape)
        .background(Color.LightGray),
    contentAlignment = Alignment.Center
) {
    Text(text = "M", color = Color.White)
}
```

`size()` sets the outer diameter. `border()` draws the ring. `padding()` creates space inside the ring. `clip()` makes the inner fill circular, and `background()` fills that clipped area.

---

# Part B — Compose Modifier Practice

## 16. Make a Column vertically scrollable. What state must be remembered?

```kotlin
@Composable
fun SettingsScreen() {
    val scrollState = rememberScrollState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .verticalScroll(scrollState)
    ) {
        // Settings rows
    }
}
```

Use `rememberScrollState()` to keep the scroll position across recompositions. `verticalScroll()` enables vertical scrolling.

## 17. Make a Row of category chips horizontally scrollable.

```kotlin
@Composable
fun CategoryBar() {
    val scrollState = rememberScrollState()

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .horizontalScroll(scrollState)
    ) {
        // Category chips
    }
}
```

`horizontalScroll()` lets the user swipe sideways instead of wrapping the chips onto another line.

## 18. Tag a Button with a stable test identifier and name the test lookup function.

```kotlin
Button(
    onClick = { submit() },
    modifier = Modifier.testTag("submit_button")
) {
    Text("Submit")
}
```

A Compose UI test can find it with:

```kotlin
composeTestRule.onNodeWithTag("submit_button")
```

The test tag stays the same even if the button's visible text is translated.

## 19. What accessibility descriptions should a decorative divider and meaningful warning icon use?

A decorative divider should not be announced by a screen reader. It can use:

```kotlin
Modifier.clearAndSetSemantics { }
```

A meaningful warning icon should have a useful description, for example:

```kotlin
Icon(
    imageVector = Icons.Default.Warning,
    contentDescription = "Warning"
)
```

Decorative content should not add noise for screen-reader users. Meaningful icons need text that communicates their purpose.

## 20. Animate alpha using graphicsLayer.

```kotlin
@Composable
fun FadingCard(isVisible: Boolean) {
    val alpha by animateFloatAsState(
        targetValue = if (isVisible) 1f else 0f,
        label = "cardAlpha"
    )

    Card(
        modifier = Modifier.graphicsLayer {
            this.alpha = alpha
        }
    ) {
        Text("Card content")
    }
}
```

The `graphicsLayer` block applies the alpha during drawing. Reading frequently changing state inside the layer block can avoid making the composable's content recompose for every animation frame.

## 21. Rotate and scale a spinner in one graphicsLayer.

```kotlin
Modifier.graphicsLayer {
    rotationZ = angle
    scaleX = scaleFactor
    scaleY = scaleFactor
}
```

One graphics layer groups the transformations together and can avoid creating separate transformation layers for each modifier.

## 22. Draw the first Box card above the second while dragging.

```kotlin
Box {
    Card(
        modifier = Modifier
            .zIndex(if (isBeingDragged) 1f else 0f)
    ) {
        Text("First card")
    }

    Card {
        Text("Second card")
    }
}
```

`zIndex()` controls the drawing order of overlapping siblings. A larger value is drawn above a smaller value.

## 23. Create a reusable dashedBorder Modifier extension. Should it be @Composable?

```kotlin
fun Modifier.dashedBorder(
    color: Color,
    strokeWidth: Dp
): Modifier = drawBehind {
    val stroke = strokeWidth.toPx()

    drawRoundRect(
        color = color,
        style = Stroke(
            width = stroke,
            pathEffect = PathEffect.dashPathEffect(
                floatArrayOf(10f, 6f)
            )
        )
    )
}
```

It should not be marked `@Composable`. It is a normal Modifier extension that adds drawing behavior; it does not call composable functions or create Compose state.

## 24. Support both a tap and a long press on a map marker.

```kotlin
Box(
    modifier = Modifier.pointerInput(Unit) {
        detectTapGestures(
            onTap = { selectLocation() },
            onLongPress = { showContextMenu() }
        )
    }
) {
    Icon(
        imageVector = Icons.Default.LocationOn,
        contentDescription = "Map marker"
    )
}
```

`pointerInput` with `detectTapGestures` supports both callbacks on the same composable.

## 25. Difference between size(100.dp) and requiredSize(100.dp).

`Modifier.size(100.dp)` requests a 100dp size but respects the parent's constraints. If the parent allows only 60dp, the child can be measured at 60dp.

`Modifier.requiredSize(100.dp)` forces the child to use the requested 100dp size even when it exceeds the parent's constraints. It can therefore overflow the parent's visible area.

## 26. Add spacing before the first and after the last LazyColumn item.

Use `contentPadding` on the `LazyColumn`:

```kotlin
LazyColumn(
    contentPadding = PaddingValues(
        vertical = 16.dp
    )
) {
    items(messages) { message ->
        MessageRow(message)
    }
}
```

`contentPadding` adds space inside the scrollable content at its beginning and end. Unlike padding around the LazyColumn itself, it does not shrink the scrollable viewport.

## 27. Make a Box sibling match the size of the other content without affecting measurement.

Use `matchParentSize()`:

```kotlin
Box {
    Image(
        painter = painterResource(R.drawable.avatar),
        contentDescription = "Avatar"
    )

    Box(
        modifier = Modifier
            .matchParentSize()
            .background(Color(0x332196F3))
    )
}
```

`matchParentSize()` is available in `BoxScope`. It matches the size determined by the other Box content but does not contribute to measuring the Box. `fillMaxSize()` participates in measurement and can affect the size calculation.

## 28. Why does weight() fail in a plain helper function?

`weight()` is a scope-specific Modifier extension provided by `RowScope` or `ColumnScope`. A normal helper function does not have that scope.

Make the helper a composable extension on `RowScope`:

```kotlin
@Composable
fun RowScope.MyRowContent() {
    Text("A", modifier = Modifier.weight(1f))
    Text("B", modifier = Modifier.weight(1f))
}

// Usage
Row {
    MyRowContent()
}
```

## 29. Make a TextField use 80% of the parent's width and center it.

```kotlin
Box(
    modifier = Modifier.fillMaxWidth(),
    contentAlignment = Alignment.Center
) {
    TextField(
        value = query,
        onValueChange = { query = it },
        modifier = Modifier.fillMaxWidth(0.8f)
    )
}
```

The TextField uses 80% of the available width. The Box centers it, leaving 10% on each side.

## 30. Why does clip() after background() fail? Rewrite the chain.

The background is drawn before the later clip modifier is applied, so that background drawing is not clipped by the later modifier.

Correct version using a shaped background:

```kotlin
Box(
    modifier = Modifier.background(
        color = Color.Cyan,
        shape = RoundedCornerShape(20.dp)
    )
)
```

Or use clip before background:

```kotlin
Box(
    modifier = Modifier
        .clip(RoundedCornerShape(20.dp))
        .background(Color.Cyan)
)
```

---

# Part C — Material 3, Responsive Layout & Compose Fundamentals

## 31. Why is Material Design a system rather than just a visual style?

Material Design is a design system: it provides shared rules and reusable guidance for building interfaces, not only a collection of colors or rounded buttons. Its shared vocabulary includes color, typography, shape, layout, elevation, motion and components. Following a system improves consistency, accessibility, usability and predictable behavior across the app.

**Check against lecture slides:** the worksheet asks for the exact list of design dimensions and the exact benefits named on the slide. The question document does not reproduce that list, so compare this answer with Lecture 9 before submission.

## 32. What is dynamic color, where does it come from, and what Android version supports it?

Material You dynamic color creates an app color scheme based on colors extracted from the user's device wallpaper. Android 12 (API 31) and later support the system dynamic color palettes.

A typical theme uses a fallback color scheme on older Android versions:

```kotlin
val colorScheme = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
    if (darkTheme) dynamicDarkColorScheme(context)
    else dynamicLightColorScheme(context)
} else {
    if (darkTheme) DarkColors
    else LightColors
}
```

The version check is necessary because dynamic color APIs are available from Android 12. Older versions use the app's predefined colors.

## 33. Contrast Material 2 and Material 3 color systems.

Material 2 used a smaller set of predefined color roles, commonly described through a 12-color theme palette. Material 3 uses tonal palettes to generate a larger set of roles for light and dark themes, including container/on-container roles, surface levels and fixed color roles.

**Check against lecture slides:** the worksheet asks for the exact count and exact generation description from the lecture. Confirm the stated Material 2 count against the slide before submitting.

## 34. Why can component shapes look different after moving from Material 2 to Material 3?

Material 2 used a smaller shape scale, while Material 3 defines a more detailed shape system with more categories and component-specific shape tokens. As a result, components that previously shared a radius can receive different shapes in Material 3. Components such as cards, buttons, dialogs and snackbars can use different shape categories.

**Check against lecture slides:** the exact number of shape categories and the two components highlighted by the teacher are not specified in the question document itself.

## 35. Why does AppTheme check whether Android is version S or newer?

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean,
    content: @Composable () -> Unit
) {
    val context = LocalContext.current

    val colors = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        if (darkTheme) dynamicDarkColorScheme(context)
        else dynamicLightColorScheme(context)
    } else {
        if (darkTheme) DarkColors
        else LightColors
    }

    MaterialTheme(
        colorScheme = colors,
        content = content
    )
}
```

On Android 12/API 31 and later, the theme can use wallpaper-based dynamic colors. On older versions, it uses predefined app colors. The `AppTheme` composable is normally placed near the root of the app, around the app's main content, so all screens inherit the same theme.

## 36. Choose Material 3 button emphasis for Save, Preview and Cancel.

```kotlin
Row {
    Button(onClick = { save() }) {
        Text("Save")
    }

    FilledTonalButton(onClick = { preview() }) {
        Text("Preview")
    }

    OutlinedButton(onClick = { cancel() }) {
        Text("Cancel")
    }
}
```

- `Button` is the strongest filled action, so it is used for the main action: Save.
- `FilledTonalButton` gives Preview medium emphasis.
- `OutlinedButton` gives Cancel lower emphasis.

This creates a clear visual hierarchy instead of making all three actions compete equally.

## 37. What are the three WindowSizeClass width breakpoints?

The standard width size classes are:

| Width class | Width range |
|---|---:|
| Compact | less than 600dp |
| Medium | 600dp to less than 840dp |
| Expanded | 840dp or greater |

Examples: compact commonly describes a phone in portrait; medium can describe a phone in landscape or a small tablet; expanded commonly describes a large tablet or desktop-sized window.

**Check against lecture slides:** the worksheet requests the lecture's own examples and ranges. These are the commonly used width breakpoints; confirm whether the slides use the same device examples.

## 38. Show bottom bar, navigation rail or permanent drawer based on width size.

```kotlin
@Composable
fun AdaptiveNavigation(
    windowSizeClass: WindowSizeClass
) {
    when (windowSizeClass.widthSizeClass) {
        WindowWidthSizeClass.Compact -> {
            BottomNavigationBar()
        }

        WindowWidthSizeClass.Medium -> {
            NavigationRailMenu()
        }

        WindowWidthSizeClass.Expanded -> {
            PermanentNavigationDrawer(
                drawerContent = {
                    NavigationDrawerContent()
                }
            ) {
                MainScreen()
            }
        }
    }
}
```

Compact uses a bottom navigation bar, medium uses a navigation rail, and expanded uses a permanent navigation drawer. The names of the example composables can be adapted to the project.

## 39. Why avoid manual screen-width checks and checking only once at startup?

Manual checks such as `screenWidthDp > 600` create inconsistent breakpoints across the app. Standard window size classes provide shared, reusable categories.

Checking only once at startup is not enough because a foldable device can change from a narrow screen to a wider screen when unfolded. The app should respond to window-size changes while it is running.

## 40. Explain imperative versus declarative UI in Compose.

In an imperative View-based approach, code directly changes a view, for example `textView.text = "$count"`.

Compose is declarative: the UI is described from the current state. When the state changes, Compose updates the affected UI:

```kotlin
@Composable
fun CounterText(count: Int) {
    Text("$count")
}
```

Instead of manually changing a TextView, pass the current value to `Text()`.

## 41. What does remember do, and what is recomposition?

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }

    Column {
        Text("Count: $count")

        Button(onClick = { count++ }) {
            Text("Increase")
        }
    }
}
```

`mutableStateOf(0)` creates observable state, but calling it directly during every recomposition creates a new state object. `remember` stores the state object across recompositions while the composable remains in the Composition.

Recomposition is the process where Compose reruns composable functions whose observed state has changed. Compose can skip unaffected parts, so only the UI that reads the changed state needs to be recomposed.

## 42. Rewrite Counter using state hoisting.

```kotlin
@Composable
fun CounterScreen() {
    var count by remember { mutableStateOf(0) }

    Counter(
        count = count,
        onIncrement = { count++ }
    )
}

@Composable
fun Counter(
    count: Int,
    onIncrement: () -> Unit
) {
    Column {
        Text("Count: $count")

        Button(onClick = onIncrement) {
            Text("Increase")
        }
    }
}
```

State is hoisted because `CounterScreen` owns the state and passes the value and event callback to `Counter`. This makes `Counter` reusable and lets other composables share or control the same count.

---

## Submission checklist

- [ ] Save as `Seminar-04-Answers.md`.
- [ ] Upload the file inside `Seminar-04-Jetpack-Compose-UI-UX/`.
- [ ] Check the Markdown preview on GitHub.
- [ ] Compare the marked Material 3 and breakpoint details with Lecture 9 slides before submitting.
