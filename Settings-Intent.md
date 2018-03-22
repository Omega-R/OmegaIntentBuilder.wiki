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
