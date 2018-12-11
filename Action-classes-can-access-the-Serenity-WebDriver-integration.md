You can also write your own `Action` classes. If the actor has the `BrowseTheWeb` ability, the` Action` class can integrate with the Serenity WebDriver support in several ways.

One approach is to use the `BrowseTheWeb` class to access the WebDriver instance associated with an actor. To do this, you use the BrowseTheWeb.as(theActor) method, as shown here:

```
/**
 * An example of a custom WebDriver Action.
 */
public class JSClick implements Task {

    private final Target target;

    public JSClick(Target target) {
        this.target = target;
    }

    @Override
    @Step("{0} clicks on #target")
    public <T extends Actor> void performAs(T theActor) {
        // WebElement targetElement= BrowseTheWeb.as(theActor).findBy(pathTo(target));
        WebElement targetElement = target.resolveFor(theActor);
        BrowseTheWeb.as(theActor)
                    .evaluateJavascript("arguments[0].click()", targetElement);
    }

    public static Task on(Target target) {
        return instrumented(JSClick.class, target);
    }

}
```

```
/**
 * Custom Action using a low-level WebDriver API
 */

public class DoubleClick implements Task {

    public static DoubleClick on(Target target) {
        return instrumented(DoubleClick.class, target);
    }

    private final Target target;

    public DoubleClick(Target target) {
        this.target = target;
    }

    @Step("{0} double-clicks on #target")
    public <T extends Actor> void performAs(T actor) {
        WebElement element = target.resolveFor(actor);

        as(actor).doubleClick(element).perform();
    }

    private Actions as(Actor actor) {
        return new Actions(BrowseTheWeb.as(actor).getDriver());
    }
}

```

```
public class Refresh implements Interaction {
    @Override
    public <T extends Actor> void performAs(T actor) {
        BrowseTheWeb.as(actor).getDriver().manage().deleteAllCookies();
        //BrowseTheWeb.as(actor).getDriver().navigate().refresh();
    }

    public static Refresh theBrowserSession() {
        return new Refresh();
    }
}
```