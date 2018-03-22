Activity Action: open an URL from code in the built-in web browser.

```
OmegaIntentBuilder.from(context)
                .web("https://omega-r.com/")
                .createIntentHandler()
                .chooserTitle("Omega-R")
                .failToast("You don't have app for open urls")
                .startActivity();
```