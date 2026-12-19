> [!WARNING]
> **This repository is deprecated and archived. It is no longer maintained.**
>
> Opening the Easytransac app from your own mobile app is now documented directly in the Easytransac public documentation, with no separate SDK:
> - English: https://www.easytransac.com/en/documentation#tag/Mobile-integration
> - Français : https://www.easytransac.com/fr/documentation#tag/Integration-mobile
>
> Already using `easytransac://pay`? See the migration guide: https://www.easytransac.com/en/documentation#tag/Mobile-integration/Migrating-from-version-1
>
> Existing integrations using the `easytransac://pay` URL scheme keep working. This repository is kept read-only for reference only.

# Easytransac iOS SDK

## Overview

The Easytransac iOS SDK allows you to securely process payments from your iOS application by sending a payment request to the Easytransac app, directly from your app.

The integration is simple and provides your users with an optimal payment experience.

Our iOS SDK **allows you to use card scanning, manual entry, remote payments via Email, SMS and QR Code, as well as multiple payments**, all very easily by sending a list of parameters to the Easytransac application from your mobile app using a URL.

You can also discover the Android version of this SDK here:  
https://github.com/easytransac/easytransac-android-sdk/

## Requirements

- Easytransac application installed on the device  
- Easytransac version 7.9.0 or higher  

To download the application and use the SDK:  
https://apps.apple.com/fr/app/easytransac/

## How it works

The SDK is embedded directly within the Easytransac application available on the App Store. To use it, you need to call the application using the following URL scheme:

easytransac://pay

## Documentation and parameters

The parameters related to the SDK configuration are available in our public documentation:  
https://www.easytransac.com/en/documentation#tag/Mobile-integration

## General information

- All dates are based on the Europe/Paris timezone (UTC/GMT +1)  
- Character encoding is ISO 8859-1  

## Sample app

This project includes an iOS application demonstrating how to integrate the SDK.

You can clone the repository and build the sample app to test the integration.
