Activity Action: Show system settings.

```
OmegaIntentBuilder.from(context)
                .settings()
                .wifi()
                .createIntentHandler()
                .startActivity();
```

**Supported features:**

wifi() - show settings to allow configuration of Wi-Fi.

locationSource() - show settings to allow configuration of current location sources.

accessibility() - show settings for accessibility modules.

addAccount() - show add account screen for creating a new account.

airplaneMode() - show settings to allow entering/exiting airplane mode.

apn() - show settings to allow configuration of APNs.

applicationDetails() - show screen of details about a particular application.

development() - show settings to allow configuration of application development-related settings.

application() - show settings to allow configuration of application-related settings.

batterySaver() - show battery saver settings.

bluetooth() - show settings to allow configuration of Bluetooth.

captioning() - show settings for video captioning.

cast() - show settings to allow configuration of cast endpoints.

dataRoaming() - show settings for selection of 2G/3G.

data() - show settings to allow configuration of date and time.

deviceInfo() - show general device information settings (serial number, software version, phone number, etc.).

display() - show settings to allow configuration of display.

dream() - show Daydream settings.

keyboard() - show settings to configure the hardware keyboard.

home() - show Home selection settings.

ignoreBackgroundDataRestrictions() - show screen for controlling background data restrictions for a particular application.

ignoreBatteryOptimization() - show screen for controlling which apps can ignore battery optimizations.

inputMethod() - show settings to configure input methods, in particular allowing the user to enable input methods.

inputMethodSubtype() - show settings to enable/disable input method subtypes.

internalStorage() - show settings for internal storage.

locale() - show settings to allow configuration of locale.

manageAllApps() - show settings to manage all applications.

manageApps() - show settings to manage installed applications.

manageDefaultApps() - show Default apps settings.

manageOverlay() - show screen for controlling which apps can draw on top of other apps.

manageWrite() - show screen for controlling which apps are allowed to write/modify system settings.

memoryCard() - show settings for memory card storage.

networkOperator() - show settings for selecting the network operator.

nfsSharing() - show NFC Sharing settings.