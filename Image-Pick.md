Allow the user to select a image files and return it.

```
OmegaIntentBuilder.from(this)
                .pick()
                .image()
                .multiply(false)
                .createIntentHandler(this)
                .startActivityForResult(new ActivityResultCallback() {
                    @Override
                    public void onActivityResult(int resultCode, @Nullable Intent data) {
                        if (resultCode == RESULT_OK && data != null) {
                            try {
                                Bitmap bitmap = MediaStore.Images.Media.getBitmap(getContentResolver(), data.getData());
                                imageView.setImageBitmap(bitmap);
                            } catch (IOException exc) {
                                exc.printStackTrace();
                            }
                        } else if (resultCode == RESULT_CANCELED) {
                            Toast.makeText(getApplicationContext(), "Pick cancelled", Toast.LENGTH_SHORT).show();
                        }
                    }
                });
```