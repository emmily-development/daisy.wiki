<h1>Setup# </h1>

---------------------------------------------------------------------------

Here you'll learn how to set up Daisy in your own plugin.
In order to set up Daisy you have to create a DynamicMenuRegistry.

---------------------------------------------------------------------------

```java
public class ExamplePlugin extends JavaPlugin {
  private DynamicMenuRegistry registry = ...;

  @Override
  public void onEnable() {
    DaisySetup.injectListeners(this, registry);
    DaisySetup.injectScheduler(this, registry);
  }
}
```