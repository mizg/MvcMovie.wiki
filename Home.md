Welcome to the MvcMovie wiki!
## Comments on **PART ONE: INTRO TO MVC**
1. HomeController is the class, and index is the method that gets called when the application is run and it displays its first page.
2. My application is running on localhost:60748.
3. When the "about" menu item is clicked on, ActionResult About() is the method that gets called. and when the "contact" menu item is clicked on,  ActionResult Contact() is the method that gets called.
 
## Comments on **PART TWO: ADDING A CONTROLLER**
1. Explain the Default route in an MVC application (controller, action, id). (controller = "Home", action = "Index", id = UrlParameter.OptionalGive) is an example of controller name, action name and a parameter.
2. The default Controller is Home and the default Action is Index.
3. Use a query with a question mark (in the address bar) to specify parameters (ex. http://localhost:60748/HelloWorld/Welcome/3?name=Rick)
or in the route information we can specify multiple parameters (in routes.MapRoute in the Route.Config file).
