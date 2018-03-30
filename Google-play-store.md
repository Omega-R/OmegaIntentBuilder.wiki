Activity action: open the Google Play Store directly from your application.

```
OmegaIntentBuilder.from(this)
                .playStore()
                .packageName("com.omegar.coloring")
                .startActivity();
```