Before running the application for the first time you'll need to generate the `firebase_options.dart` file.

To do this you'll need to install `firebase-tools`.


## Step 1: Install `firebase-tools`
### With `npm`

```shell
npm install -g firebase-tools
```

### With `brew` _(MacOS)_

```shell
brew install firebase-cli
```

## Step 2: Login to Firebase

```shell
firebase login
```

A login screen will appear, please register with your Invest it! Account.

Then run:

```shell
dart pub global activate flutterfire_cli
``` 
and then:

```shell
flutterfire configure -o lib/firebase/firebase_options.g.dart -p linum-dev -y --platforms="android,ios"
```

> Alternatively, use the `get-firebase-options.sh` or `get-firebase-options.bat`

## Step 3: Run your app to test the connection

Now you can start the application with 

```shell
flutter run
```

If you can log into the app with your account (you might need to create one), everything works as intended.