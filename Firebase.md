##  Introduction to Contact Us using Firebase Nodemailer
### Create Firebase Project
https://console.firebase.google.com

***

### Initialize Firebase in Project Directory
~~~
npm install -g firebase-tools
firebase login
firebase init
~~~
#### Select on functions and other feature you wish to use such as hosting
#### then select the existing Firebase project you created

***

### Change Directory to functions 
`cd ./functions`

### Install Nodemailer
`npm install nodemailer cors`

#### Remove Default Code in index.js for Firebase Cloud Functions
#### Keep the import of firebase-functions const

### Checkout Nodemailer for usage
https://nodemailer.com/about/

***

### Configure Auth in Firebase Environment Config for Security Purpose (Work in Production only)
`firebase functions:config:set someservice.key="THE API KEY" someservice.id="THE CLIENT ID"`
https://firebase.google.com/docs/functions/config-env

### Checkout more on run functions locally at link below
https://firebase.google.com/docs/functions/local-emulator#run_the_emulator_suite

***

### Allow Access to Gmail Account
https://accounts.google.com/b/0/DisplayUnlockCaptcha

### Enable Less Secure App
https://myaccount.google.com/lesssecureapps

***

### Emulate using local HTTP functions before deploy
`firebase serve`
### Depoly
`firebase deploy`
### Optional Flag
~~~
--only hosting
--only functions
~~~
#### Use Fetch methods to call the Firebase Cloud Functions
#### check you functions URL in Firebase Console
https://console.firebase.google.com/project/{project-id}/functions/list