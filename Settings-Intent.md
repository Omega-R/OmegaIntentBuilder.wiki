Activity Action: Show system settings.

```
OmegaIntentBuilder.from(context)
                .settings()
                .wifi()
                .createIntentHandler()
                .startActivity();
```

**Supported features:**

wifi() - Show settings to allow configuration of Wi-Fi.

locationSource() - how settings to allow configuration of current location sources.


