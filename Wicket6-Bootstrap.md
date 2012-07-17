## Render Resource References
To add Bootstrap support to your pages, add this in the renderHead method:

```java
@Override
public void renderHead(IHeaderResponse response) {
    super.renderHead(response);

    Bootstrap.renderHead(response);
}
````

This will render a dependency to the Twitter bootstrap CSS and JS files, including the required dependency to JQuery.