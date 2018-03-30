Pick image for cropping from Gallery or Internet.

```
// Crop from gallery
OmegaIntentBuilder.from(this)
                .cropImage()
                .property(OUTPUT_X, OUTPUT_Y)
                .bitmap(BitmapFactory.decodeResource(getResources(), R.drawable.crop_image))
                .createIntentHandler()
                .failToast("You don't have app for cropping image")
                .startActivityForResult(new ActivityResultCallback() {
                    @Override
                    public void onActivityResult(int resultCode, @NotNull Intent data) {
                        onResult(resultCode, data);
                    }
                });
```

```
// Crop from internet
OmegaIntentBuilder.from(this)
                .cropImage()
                .property(OUTPUT_X, OUTPUT_Y)
                .fileUrlWithMimeType("https://avatars1.githubusercontent.com/u/28600571?s=200&v=4", MimeTypes.IMAGE_PNG)
                .download(new DownloadCallback() {
                    @Override
                    public void onDownloaded(boolean success, @NotNull ContextIntentHandler contextIntentHandler) {
                        hideProgress();
                        contextIntentHandler.startActivityForResult(new ActivityResultCallback() {
                            @Override
                            public void onActivityResult(int resultCode, @NotNull Intent data) {
                                onResult(resultCode, data);
                            }
                        });
                    }
                });
```

```
private void onResult(int resultCode, Intent data) {
        if (resultCode == RESULT_OK) {
            Bundle extras = data.getExtras();
            if (extras != null) {
                Bitmap cropped = extras.getParcelable("data");
                imageView.setImageBitmap(cropped);
            }
        } else if (resultCode == RESULT_CANCELED) {
            Toast.makeText(this, "Crop cancelled", Toast.LENGTH_SHORT).show();
        }
    }
```
