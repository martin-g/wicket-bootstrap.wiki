# Components

## assertTag
The `Components.assertTag` helper method verifies that the given component tag matches the given tag name, if not a MarkupException will be thrown.

```java
Components.assertTag(component, currentComponentTag, "div")
```
```java
Components.assertTag(component, currentComponentTag, "h1","h2")
```
```java
Components.assertTag(component, currentComponentTag, Sets.newHashSet("h1","h2"))
```