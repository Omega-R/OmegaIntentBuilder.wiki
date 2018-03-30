Allow the user to select a files and return it. 

```
        OmegaIntentBuilder.from(this)
                .pick()
                .file()
                .mimeType(""File Mime Type)
                .createIntentHandler(this)
                .startActivityForResult(new ActivityResultCallback() {
                    @Override
                    public void onActivityResult(int resultCode, @Nullable Intent data) {
                        // Handle result
                    }
                });
```

You can use your owner MimeType String or pick it from omegaintentbuilder.types.MimeTypes;

