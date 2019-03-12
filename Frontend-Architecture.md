# Flutter

Flutter works using a Widget object. A Widget can be "Stateful" or "Stateless", meaning it either has state variables which affect the UI, or it doesn't. This unified object model allows you to design your own component hierarchy, and so this page will layout the front-end hierarchy of Widgets for this project.

# `main.dart`

* Main entrypoint of the application
* `TasteTheWaste` contains a `currentIndex` state variable which changes based on the value of the BottomNavigationBar
* The main screen is handled with the function `_handleMainScreen()` which will pick a Widget to display based on user login state, or the `currentIndex` state variable.

