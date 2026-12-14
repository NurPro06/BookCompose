# BookCompose

A small book catalog on Jetpack Compose: a list of novels with search and a genre filter, and a detail screen for each book.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-30363D?style=flat)
![Coil](https://img.shields.io/badge/Coil-30363D?style=flat)

## Features

- **Book list** with cover, title, author and genre
- **Search** by title or author as you type
- **Genre filter** — pick a genre from a scrollable row or show all
- **Detail screen** with a large cover and description, and a button back to the list
- Covers loaded from the web with Coil

## How it is built

The UI is split into small composables, and screen state lives in `remember { mutableStateOf(...) }`:

| File | What it does |
|---|---|
| `Novel.kt` | the `Novel` data class and the in-memory catalog |
| `BookList.kt` | list screen: filters the catalog by search text and selected genre |
| `SearchField.kt` | the search text field |
| `GenreSelection.kt` | the scrollable row of genres |
| `NovelItem.kt` | one card in the list |
| `BookDetails.kt` | the detail screen |
| `MainActivity.kt` | switches between the list and the detail screen |

## Run it

1. Clone the repo and open it in Android Studio.
2. Let Gradle sync.
3. Run the `app` configuration on an emulator or a device.
