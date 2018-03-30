Intent action to open map applications. 
Supported map applications: GOOGLE MAPS, YANDEX MAPS, KAKAO MAP, NAVER MAP.

```
OmegaIntentBuilder.from(this)
                .map(MapTypes.GOOGLE_MAP)
                .latitude(56.6327622)
                .longitude(47.910693)
                .address("Omega-R")
                .createIntentHandler()
                .failToast("You don't have Google Map application")
                .startActivity();
```