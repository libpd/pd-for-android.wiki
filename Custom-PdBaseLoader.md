If you need to use libpd on Android without initializing audio (OpenSL, etc), you can set a custom PdBaseLoader before calling PdBase:


```java
PdBaseLoader.loaderHandler = new PdBaseLoader() {
    @Override
    public void load() {
        System.loadLibrary("pd");
    }
};
```