## Bilal-App Local Dev

**This needs to be updated with the new app**

**Steps to get working on local machine:**

1. Clone repo 
    1. `git clone https://github.com/Project-Bilal/bilal-app.git`
2. add `.env` file to root of the project.
3. Add this code to `.env` file

```yaml
EXPO_PUBLIC_GOOGLE_API_KEY=AIzaSyBkUwOVJlHXq8qZrhElBGANV1RvJcjiJbo
EXPO_PUBLIC_GET_ATHANS_LIST_URL=https://us-central1-project-bilal-338505.cloudfunctions.net/get-athans-list
EXPO_PUBLIC_GET_ATHAN_MP3_URL=https://storage.googleapis.com/athans/
```

1. run `npm install` 
2. run `npm run ios`
    
    First time running this may take a while, and require additional steps prompted by the cli.
    
3. The local build will show a QR code, and open in an ios simulator. To run local build on your physical iOS device, scan the QR code, and it will open within expo go app. 

**Things to keep in mind:**

1. To quickly refresh changes, without restarted the server, press `r` in the terminal
2. All changes in config files requires a full server restart

## Tips for Expo/EAS Build

************************************************Expo/EAS Development Console************************************************

https://expo.dev/accounts/projectbilal

**Download the eas cli tool**

```bash
npm install --global eas-cli
```
This will provide a command line tool using eas

**************************************************************Create development profile on iOS device**************************************************************

This is required to download a development build not yet deployed through either app store

```bash
eas device:create
```
This will have you login through an apple developer ID (required), and provide a link/qr code to register the device for downloading the development build app from the expo console.

**Push local `.env` to expo development console**

```bash
eas secret:push --force
```
Follow the prompt to add the path to the `.env` file. Will fail if secrets keys already exist. To overwrite existing secrets use `--force`

**********Submit build to expo development console**********

`eas build --profile preview --platform all`

This will trigger builds for both Android and iOS. There is only one profile set up, `preview`, however we will create more profiles when we create proper development deployment pipelines via github actions and deployment cycles