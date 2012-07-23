## Html Tag

The `HtmlTag` is a `TransparentWebMarkupContainer` which adds some attributes like `lang` and `class` to the html tag.

```java
new HtmlTag("html").locale(Locale.ENGLISH)
```

```html
<!DOCTYPE html>
<html wicket:id="html" xmlns:wicket="http://wicket.apache.org">
    <head>
```

the generated markup will look like (with useModernizr(true)):

```html
<!-- all none IE Browsers and IE > 8 -->
<html class="no-js" lang="en">
<!-- IE < 7 -->
<html class="no-js lt-ie9 lt-ie8 lt-ie7" lang="en">
```

## Meta Tag