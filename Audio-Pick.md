Allow the user to select a audio files and return it.

```
OmegaIntentBuilder.from(this)
                .pick()
                .audio()
                .multiply(false)
                .createIntentHandler(this)
                .startActivityForResult(new ActivityResultCallback() {
                    @Override
                    public void onActivityResult(int resultCode, @Nullable Intent data) {
                        // Handle result
                    }
                });
```