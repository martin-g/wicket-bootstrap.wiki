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