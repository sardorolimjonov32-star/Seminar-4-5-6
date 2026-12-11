# Seminar 3 — Android Studio, Git & GitHub, Activity/Fragments/Navigation

**Practice answers — Questions 1–37**

> These answers follow the order and terminology of the practice worksheet. The worksheet refers to lecture-specific details that are not included in the question document; where an exact lecture example or exact lecture wording is missing, a standard Android/Git explanation is provided and clearly identified.

## Section 1 — Introduction to Android Studio

### 1. What is Android Studio, and what four core things does it bundle into one workspace?

Android Studio is the official IDE for Android application development. It brings together:
1. A code editor for writing Kotlin and Java.
2. Build tools for compiling and packaging an application.
3. A debugger for finding and fixing errors.
4. An Android Emulator for running and testing apps on virtual devices.

### 2. Name three reasons developers love Android Studio, and briefly explain each.

1. **Code assistance:** code completion, inspections and quick fixes help developers write code faster and catch mistakes.
2. **Integrated testing and debugging:** developers can run an app, set breakpoints and inspect variables without leaving the IDE.
3. **Layout and device tools:** previews, the emulator and device tools help developers check how an app looks and behaves on different devices.

### 3. List the four steps to install Android Studio, and state the recommended minimum RAM and free disk space.

1. Download Android Studio from the official Android Developers website.
2. Run the installer and select the required components.
3. Follow the setup wizard to install the Android SDK and other tools.
4. Open Android Studio, finish the initial setup and create or open a project.

**Note:** The question sheet does not state the lecture's exact RAM and disk-space figures. Check the lecture slide or the current Android Studio system-requirements page for the figures your teacher expects.

### 4. When creating a new project, name four settings you must configure besides picking a starting template.

- Project name.
- Package name.
- Save location.
- Programming language (Kotlin or Java).

The wizard may also ask for the minimum SDK.

### 5. Name the six zones of the main Android Studio window and describe each.

1. **Toolbar:** contains common actions such as Run, Debug and device selection.
2. **Navigation bar:** helps navigate through the project and current file.
3. **Editor window:** where source code and other files are opened and edited.
4. **Tool window bar:** provides access to panels such as Project, Logcat and Build.
5. **Status bar:** shows information about the IDE, current file and background tasks.
6. **Tool windows:** panels that provide focused functions, such as viewing files, logs, build output and device information.

### 6. In the Android view, what do manifests, kotlin+java and res contain?

- **manifests:** contains `AndroidManifest.xml`, which declares app components and important app configuration.
- **kotlin+java:** contains Kotlin and Java source code.
- **res:** contains resources such as layouts, images, icons, strings, colors and other non-code files.

### 7. What is the difference between Basic completion and Smart completion?

- **Basic completion (`Ctrl+Space`)** suggests names, keywords and symbols that match what has been typed.
- **Smart completion (`Ctrl+Shift+Space`)** uses the expected type and context to suggest expressions that are more likely to fit at the current position.

### 8. What does setting a breakpoint and running in Debug mode let you do?

A breakpoint pauses the program at a chosen line. In Debug mode, you can execute code step by step, inspect variable values and the call stack, and find where a problem occurs. Normal Run mode executes the app without stopping at breakpoints.

### 9. Name three key tool windows and their shortcuts.

- **Project:** `Alt+1` — browse project files.
- **Logcat:** commonly `Alt+6` — view app and system logs.
- **Build:** commonly `Alt+0` — inspect build output and errors.

Shortcuts can vary by operating system and Android Studio keymap.

## Section 2 — Introduction to Git & GitHub

### 10. What is version control, and what three things does it let you do?

Version control is a system for tracking changes to files over time. It lets you:
1. Keep a history of changes.
2. Compare versions and restore earlier work.
3. Work with other people and combine their changes.

### 11. Explain the difference between Git and GitHub.

**Git** is a version-control system that tracks changes in a project on your computer.

**GitHub** is an online platform for hosting Git repositories and collaborating through features such as pull requests, issues and code review.

### 12. Write the two commands to configure Git identity for the first time.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use your own name and email address.

### 13. What is the difference between `git init` and `git clone <url>`?

- `git init` creates a new, empty Git repository in the current folder. Use it when starting version control for a local project.
- `git clone <url>` downloads an existing remote repository, including its files and history. Use it when you want to work on a repository that already exists.

### 14. List the four commands of the core Git workflow and explain each.

```bash
git status
git add .
git commit -m "Describe the changes"
git push
```

- `git status` shows which files have changed.
- `git add .` stages changes for the next commit.
- `git commit` saves the staged changes in the local repository.
- `git push` uploads local commits to the remote repository.

### 15. Write the three commands to connect a local repository to GitHub, upload commits, and fetch/merge remote changes.

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
git pull origin main
```

Replace the URL with your repository URL. The first command connects the local repository to GitHub, the second uploads commits, and the third downloads and merges remote changes.

### 16. Write one command that creates and switches to `feature/login`.

```bash
git switch -c feature/login
```

### 17. What do Git conflict-marker sections represent, and what must you do before committing?

`<<<<<<< HEAD` marks the current branch's version. `=======` separates it from the incoming branch's version, which ends at `>>>>>>> branch-name`.

Open the file, decide which changes to keep (or combine both), remove all conflict markers, save the file, test the result, then stage and commit the resolved file.

### 18. A typo was pushed in a commit message to a shared branch. What two commands fix it safely without breaking teammates' clones?

Do not rewrite a shared branch's published history without coordinating with the team. A safe approach is to add a follow-up commit that clearly records the correction:

```bash
git commit --allow-empty -m "Clarify previous commit message"
git push
```

This does not change the original commit message; it adds a clear correction to the shared history. Rewriting the original message with amend and force-push can disrupt teammates who already pulled it.

### 19. How do you squash the last three messy commits into one clean commit before opening a pull request?

On your own feature branch:

1. Run `git status` and make sure your working tree is clean.
2. Start an interactive rebase for the last three commits:

```bash
git rebase -i HEAD~3
```

3. Keep `pick` for the first commit and change the next two entries to `squash` (or `fixup`).
4. Save and close the editor.
5. Write one clear commit message when Git asks.
6. Test the project and check the history with `git log --oneline`.
7. Push the rewritten feature branch:

```bash
git push --force-with-lease
```

Use this only on a branch where rewriting history is acceptable, not on a shared branch that teammates are using.

### 20. Why might a team use Git LFS or a package registry instead of committing a 40 MB `.aar` file directly?

Large binary files make a normal Git repository larger and slower to clone and maintain. Git LFS stores large files using a separate storage mechanism, while a package registry is designed to publish and distribute versioned build artifacts such as `.aar` libraries.

### 21. What is the difference between a reviewer and an assignee on a pull request?

A **reviewer** is asked to inspect the code and approve it or request changes. An **assignee** is the person responsible for handling the pull request or its work.

### 22. What is the difference between a label and a milestone, and when would you use a Project?

- **Label:** categorizes an issue or pull request, for example `bug`, `documentation` or `urgent`.
- **Milestone:** groups issues and pull requests around a target or release.
- **Project:** provides a broader planning board or table for tracking work, status, priorities and progress across multiple issues and pull requests.

### 23. Write a one-line PR description that automatically closes issues #42 and #17 when the PR merges.

```text
Closes #42 and Closes #17
```

### 24. Name three things GitHub CLI (`gh`) lets you do, including the exact command to open a pull request.

GitHub CLI lets you work with repositories, issues and pull requests from the terminal. For example, you can view repository information, list issues and create a pull request.

Exact command to create a pull request:

```bash
gh pr create
```

## Section 3 — Activity, Fragments & Navigation

### 25. List the Activity lifecycle callbacks in the typical order when a user opens the app, backgrounds it, then returns without the Activity being destroyed.

Typical sequence:

```text
onCreate()
onStart()
onResume()
onPause()
onStop()
onRestart()
onStart()
onResume()
```

These are seven distinct lifecycle callback methods; `onStart()` and `onResume()` occur again when the Activity returns.

### 26. Name three Fragment lifecycle callbacks without direct Activity equivalents and explain each.

- **`onCreateView()`** creates the Fragment's UI view.
- **`onViewCreated()`** runs after the view has been created and is ready for setup.
- **`onDestroyView()`** runs when the Fragment's view is being destroyed, so view-related references can be cleaned up.

### 27. Why do fragments generally have a lower memory footprint than starting a new Activity for the same content?

A Fragment is a smaller, reusable part of an Activity's UI. It can be placed inside an existing Activity instead of creating another Activity and its separate window, so switching content can require fewer resources.

### 28. How do fragments enable more seamless UI transitions than switching between Activities?

Fragments can be replaced or added inside the same Activity. The Navigation Component can animate these changes and manage the back stack, so the app can change screens without launching a separate Activity each time.

### 29. Give a tablet example of showing more information without navigating away.

A tablet email app can show the email list in one Fragment and the selected email's contents in another Fragment beside it. The user can read an email while the list remains visible.

### 30. What problem does the Navigation Component solve, and where are navigation paths defined?

The Navigation Component organizes movement between destinations and manages the back stack and arguments. Navigation paths are defined in a navigation graph, commonly `res/navigation/nav_graph.xml`, instead of writing all fragment transactions manually.

### 31. Write two Gradle dependencies for Navigation Component and explain Safe Args.

Example dependencies (use versions compatible with the project's AndroidX setup):

```kotlin
implementation("androidx.navigation:navigation-fragment-ktx:<version>")
implementation("androidx.navigation:navigation-ui-ktx:<version>")
```

Safe Args is a Gradle plugin that generates type-safe classes for passing arguments and actions between navigation destinations. It reduces errors caused by manually using argument keys and bundles.

### 32. In `nav_graph.xml`, what do `startDestination`, `<fragment>` and `<action>` represent?

- **`startDestination`:** the destination shown first when the navigation graph opens.
- **`<fragment>`:** declares a Fragment destination in the graph.
- **`<action>`:** declares a navigation path from one destination to another.

### 33. What is a NavHost, and which XML element typically hosts it in `activity_main.xml`?

A **NavHost** is a container that displays the current destination from a navigation graph. In a view-based layout, it is commonly hosted using a `FragmentContainerView` with `app:navGraph` and `app:defaultNavHost` attributes.

### 34. Write Kotlin code to navigate to `detailFragment` without Safe Args and with Safe Args.

Without Safe Args:

```kotlin
findNavController().navigate(R.id.detailFragment)
```

With Safe Args (assuming the generated action is named `actionListFragmentToDetailFragment`):

```kotlin
val action = ListFragmentDirections.actionListFragmentToDetailFragment()
findNavController().navigate(action)
```

The generated action name depends on the source and destination IDs in the project's navigation graph.

### 35. Declare an `itemId` String argument and read it in `DetailFragment` using Safe Args.

In `nav_graph.xml`:

```xml
<argument
    android:name="itemId"
    app:argType="string" />
```

In `DetailFragment.kt`:

```kotlin
val args: DetailFragmentArgs by navArgs()
val itemId = args.itemId
```

The argument must be declared inside the `detailFragment` destination. Safe Args generates `DetailFragmentArgs`.

### 36. What line makes the toolbar Up button work with a NavController, and what Activity override integrates the system Back button?

For the toolbar Up button:

```kotlin
NavigationUI.setupActionBarWithNavController(this, navController)
```

In the Activity, add:

```kotlin
override fun onSupportNavigateUp(): Boolean {
    return navController.navigateUp() || super.onSupportNavigateUp()
}
```

For system Back handling, the Navigation Component normally integrates with Android's back dispatcher when the NavHost is configured as the default host. The exact Activity override requested by some older lecture examples may depend on the setup used in class.

### 37. What does `<deepLink>` let a user do? Give the lecture's URI example and explain it.

A `<deepLink>` associates a URI with a navigation destination. When a matching link is opened, Android can launch the app and navigate directly to that destination.

The question sheet does not include the lecture's exact URI, so it cannot be verified from the provided worksheet. Example URI:

```text
myapp://item/42
```

If this URI is configured for the detail destination, opening it can launch the app and open the detail screen for item `42`.

---

## Submission checklist

- [ ] Save this file as `Seminar-03-Answers.md`.
- [ ] Add it to the existing `Mobile-Application-Development` GitHub repository.
- [ ] Check that the Markdown file opens correctly on GitHub.
- [ ] Confirm lecture-specific values and the deep-link URI against the lecture slides before submitting.
