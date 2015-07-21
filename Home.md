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

## Comments on **PART THREE: ADDING A VIEW**
1. What is a shared view? Which shared view are you using in your application?
2. What is the ViewBag?
ViewBag is a dynamic object that allows you to share values from the controller to the view. You define the properties for it. Used to pass objects between the template and the layout file.
3. What does the @Html directive do?
Connects to the RazorView
   What does the ActionLink method generate in your page?

## Comments on **PART FOUR: ADDING A MODEL**
1. What is a DBContext<Movie>? (use the C# names “generics” and “collection”)
DbContext is the primary class that is responsible for interacting with data as object. It constructs a new context instance using conventions to create the name of the database to which a connection will be made.
2. What is the {get; set;} syntax, and what does it do?
Get and set are accessors, meaning they're able to access data and info in private fields and usually do so from public properties. Accessors contain the executable statements associated with getting (reading or computing) or setting (writing) the property

## Comments on **PART FIVE: CONFIGURING DATABASES**
1. How does your DBContext derived class find the database?
2. Where are ConnectionStrings stored?
3. What is the format for a connection string?

## Comments on **PART SIX: ACCESSING YOUR MODEL'S DATA FROM A CONTROLLER**
1. What file handles validation for numbers in this application?
in the Scripts folder jquery.validate.js
2. What is the razor directive to repeat each movie?
In the Index.cshtml file the @foreach loop that displays the variables for each movie.
3. In what folder is your database stored?

## Comments on **PART SEVEN: EXAMINING THE EDIT METHODS AND THE EDIT VIEW**
1. Which HTTP verb is used to load the Edit form?
2. Which HTTP verb is used to store updates?
3. Name 4 Razor directives that can help build a form to edit an item in your model. Describe what each of them do.