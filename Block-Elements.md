## Heading

> ![Heading h1 to h6](http://agilecoders.de/wicket/heading.png)

The `Heading` component simply asserts the correct html tag `h1` to `h6`. You can use the `Heading` component, which inherits from `org.apache.wicket.markup.html.basic.Label`:

```java
Heading heading = new Heading("wicket-markup-id", Model.of("Heading Title"));
add(heading);
```

or use the `HeadingBehavior`:

```java
Label heading = new Label("wicket-markup-id", Model.of("Heading Title"));
heading.add(new HeadingBehavior());
add(heading);
```

the associated markup has to be look like this:

```html
<body>
    <h1 wicket:id='wicket-markup-id'>Heading Title</h1>
</body>
```

## Code

> ![Heading h1 to h6](http://agilecoders.de/wicket/code.png)

The Code block transforms a pre or code html tag into a prettified version. It is also possible to add linenumbers with `.addLineNumbers()` or to choose the language with `.language(CodeBehavior.Language.HTML))`. If you don't want to show the first lines of code you can use the `.from(int)` method to define a start point.

### Static Code Block

```java
add(new Code("code-btn-group")
       .addLineNumbers()
       .language(CodeBehavior.Language.HTML));
```

```html
<pre wicket:id="code-btn-group">
    &lt;div class="btn-group"&gt;
      &lt;button class="btn"&gt;1&lt;/button&gt;
      &lt;button class="btn"&gt;2&lt;/button&gt;
      &lt;button class="btn"&gt;3&lt;/button&gt;
    &lt;/div&gt;
</pre>
```

### Dynamic Code Block

```java
IModel<String> model = Model.of("" + 
    "<div class='btn-group'>" +
    "<button class='btn'></button>"
    ...
    "</div>"
);

add(new Code("code-btn-group", model)
       .addLineNumbers()
       .language(CodeBehavior.Language.HTML));
```

```html
<pre wicket:id="code-btn-group">
</pre>
```

## Label

## Badge

## Tooltip

## ProgressBar

### UpdatableProgressBar