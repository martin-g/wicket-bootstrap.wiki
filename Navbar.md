# Static navbar example
An example of a static (not fixed to the top) navbar with project name, navigation, and search form.

![static navbar](http://agilecoders.de/wicket/navbar-static.png)

## Navbar Wicket Component
This is a sample implementation of the Navbar component. The Navbar component adds the necessary css class names (e.g. active state of buttons).

    Navbar navbar = new Navbar("wicket-markup-id");
    navbar.fluid();
    navbar.brandName(Model.of("Project name"));
    
    navbar.addButton(Position.LEFT,
            new NavbarButton<Home>(Home.class, Model.of("Home")),
            new NavbarButton<LinkPage>(LinkPage.class, Model.of("Link")),
            ...);

## Navbar Wicket Markup
The wicket markup for the `Navbar` component must be a `div` tag else you will get a MarkupException while rendering the page.

    <body>
        <div wicket:id="wicket-markup-id"></div>
    </body>