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