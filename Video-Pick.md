Allow the user to select a video files and return it.

```
OmegaIntentBuilder.from(this)
                .pick()
                .video()
                .multiply(false)
                .createIntentHandler(this)
                .startActivityForResult(new ActivityResultCallback() {
                    @Override
                    public void onActivityResult(int resultCode, @Nullable Intent data) {
                        // Handle result
                    }
                });
```