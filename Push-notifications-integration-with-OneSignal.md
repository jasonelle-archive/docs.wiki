# == WRITING IN PROGRESS ==

OneSignal is a platform that let you send web push, mobile push, e-mails or in-app messages (discount panels, announcements, ...) through the Dashboard (manual) or the REST API for automated notifications.

At the end of this tutorial, you will be able to send global or targeted push notifications to the users of your Jasonette-made app.

Official website : [https://onesignal.com/](https://onesignal.com/)

# 1- Create accounts and prepare the work
## 1.1 - Create a OneSignal account
Create a OneSignal account by signing up here : [https://app.onesignal.com/](https://app.onesignal.com/)

## 1.2- Create an Apple Developer account and get a Push Certificate for your app
Create an Apple Developer Account here : [https://developer.apple.com/](https://developer.apple.com/)

Once your account has been created, enroll in the Developer Program (99$/year at the time this article was redacted) : [https://developer.apple.com/programs/enroll/](https://developer.apple.com/programs/enroll/)

Once enrolled, add your app identifier in the "Certificates, Identifiers & Profiles" section of your Apple Developer Account [https://developer.apple.com/account/resources/identifiers/list](https://developer.apple.com/account/resources/identifiers/list)

Click on the + blue button next to  the "identifiers" title.
On the next screen, select "App IDs" at the top of the page then click on "Continue". When asked for the type, choose "App".
Then, fill the "description" textbox with a short description to easily retrieve this app in your Apple Developer Account. Next to "Bundle ID", select "Explicit" and fill the textbox with the Bundle ID you give to your app in Xcode (The unique one with reverse DNS style like : "com.jasonette.app").
Don't touch other values for now and save.

Congratulations, you have successfully linked your app to your Apple Dev Account, your app should now appear in your Apple Developer Account Dashboard.
 
## 1.3- Create a Google account and get a Firebase Server key for your app
Create a Google account by accessing one of their services ([Gmail](https://mail.google.com/mail/u/0/) for example)

## 1.4- Get your OneSignal App ID

# 2- Integrate OneSignal in your app
## 2.1- For Android (Android Studio)
## 2.2- For iOS (Xcode)

# == At this point, your Jasonette App is able to receive global notifications (notifications sent to all app users) sent through OneSignal Dashboard or OneSignal API ==

# 3- Extend your Jasonette app to receive targeted notifications
## 3.1- Add $onesignal.set action on Android Studio
## 3.2- Add $onesignal.set action on Xcode

#4 Limitations
TODO : Write something about the minimum iOS or Android version required for OneSignal integration