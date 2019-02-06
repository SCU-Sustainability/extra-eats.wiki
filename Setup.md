# Setup

## Install git

Click to install [Git](https://git-scm.com/downloads) for your OS.

## Install node & npm

Click [here](https://nodejs.org/en/) to install node & npm.

3. Install flutter

Click [here](https://flutter.io/docs/get-started/install). Follow the instructions all the way until they require you to run `flutter new ...`.

3b. Add flutter to your PATH (Mac)

[Mac](https://flutter.io/docs/get-started/install/macos)

For Mac, update your bash profile with a new path:  

`export PATH="$PATH:[PATH_TO_FLUTTER_GIT_DIRECTORY]/flutter/bin";`

If there is an existing path set, separate the existing path with a single colon, then provide the path of flutter.

To set the changes, refresh using: source $HOME/.bash_profile, or simply restart the terminal.


4. Install Xcode (Mac) or Android Studio (Win)
5. Install VS Code (Mac) [recommended]
5. Clone the repository
6. cd server
7. run npm install
8. npm start to test
9. cd client
10. Open VS Code or Android Studio in directory
11. Run flutter doctor.
12. Follow instructions in the console
13. Install Xcode. 
14. Install Xcode command-line tools using: sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer. 
15. Run: sudo xcodebuild -license to sign the license agreement.
16. Setup the iOS simulator by running: open -a Simulator.
17. Navigate to the client folder in the project repository. Then run: flutter run to start the app in the simulator.
