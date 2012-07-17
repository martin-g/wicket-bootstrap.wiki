# Static navbar example
An example of a static (not fixed to the top) navbar with project name, navigation, and search form.

![static navbar](http://agilecoders.de/wicket/navbar-static.png)

## Navbar Wicket Component
This is a sample implementation of the Navbar component. The Navbar component adds the necessary css class names (e.g. active state of buttons).

```java
Navbar navbar = new Navbar("wicket-markup-id");
navbar.fluid();
navbar.brandName(Model.of("Project name"));
    
navbar.addButton(Position.LEFT,
        new NavbarButton<Home>(Home.class, Model.of("Home")),
        new NavbarButton<LinkPage>(LinkPage.class, Model.of("Link")),
        ...);
```

## Navbar Wicket Markup
The wicket markup for the `Navbar` component must be a `div` tag else you will get a MarkupException while rendering the page.

```html
<body>
    <div wicket:id="wicket-markup-id"></div>
</body>
```

## Dropdown
> ![Dropdown](http://agilecoders.de/wicket/dropdown.png)

```java
Navbar navbar = new Navbar("wicket-markup-id");
navbar.addButton(Position.RIGHT,
                  new NavbarDropDownButton("button").setButtonLabel(Model.of("More..."))
                          .addMenuButton(new MenuPageButton<Home>(Home.class, Model.of("Overview")).setIcon(new Icon(IconType.Home)),
                                         new MenuDividerButton(),
                                         new MenuHeader(Model.of("Header")),
                                         new MenuPageButton<Scaffolding>(Scaffolding.class, Model.of("Scaffolding")).setIcon(new Icon(IconType.AlignJustify))));
```

## Responsive Design

The default implementation of the `Navbar` component adds automatically all necessary markup to react on different resolutions (Smartphone, Tablet, Browser). It wraps the nav content in a containing div, .nav-collapse.collapse, and adds the navbar toggle button, .btn-navbar.

>![navbar with responsive design (closed)](http://agilecoders.de/wicket/navbar-responsive-closed.png)
>![navbar with responsive design (opened)](http://agilecoders.de/wicket/navbar-responsive-opened.png)

```html
    <div class="navbar">
      <div class="navbar-inner">
        <div class="container">
     
          <!-- .btn-navbar is used as the toggle for collapsed navbar content -->
          <a class="btn btn-navbar" data-toggle="collapse" data-target=".nav-collapse">
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
          </a>
     
          <!-- Be sure to leave the brand out there if you want it shown -->
          <a class="brand" href="#">Project name</a>
     
          <!-- Everything you want hidden at 940px or less, place within here -->
          <div class="nav-collapse">
            <!-- .nav, .navbar-search, .navbar-form, etc -->
          </div>
 
        </div>
      </div>
    </div>
```