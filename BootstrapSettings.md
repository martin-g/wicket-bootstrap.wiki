You have to override the `Application.init()` method and call `Bootstrap.install(this, settings)` where `settings` is a new instance of `BoostrapSettings` or your own implementation of `IBootstrapSettings`.  

```java
    /**
     * @see org.apache.wicket.Application#init()
     */
    @Override
    public void init() {
        super.init();

        BootstrapSettings settings = new BootstrapSettings();
        settings.minify(true); // use minimized version of all bootstrap references

        Bootstrap.install(this, settings);
    }
```