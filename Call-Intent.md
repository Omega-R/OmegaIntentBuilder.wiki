```
OmegaIntentBuilder.from(this)
                    .call("Your phone number")
                    .createIntentHandler(this)
                    .failToast("Sorry, you don't have app for making call phone")
                    .startActivity();
```