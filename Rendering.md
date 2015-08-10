*There are several rendering examples in the [demos](https://github.com/jgauffin/griffin.yo/tree/master/demos/html/Rendering) folder.*

Views are simple HTML pages. They do not contain or facilitate a template language. All bindings are instead made with the help of different attributes. The bindings are simple. You just map your JSON object property names to the elements.

A simple example:

```html
<div id="YourView">
    <div data-name="FirstName"></div>
</div>
```

To render the view you use the `ViewRender` class.

```javascript
var renderer = new ViewRenderer("YourView");
renderer.render({ FirstName: "jonas" });

//or in the view model:
context.Render({ FirstName: "jonas" });
```

An important note is that the `dto` can be partial, only the specified parts will then be updated.

<h2>Customizing rendering</h2>
If you want to adjust something you need to use directives when calling the render method. For instance if you want to populate a link you might want to change both the URL and the link text.

View:

```html
<div id="YourView">
    <a href="" data-name="UserId"></a>
</div>
```

Code:

```javascript
var dto = { UserId: 1, UserName: "Jonas" };
var directive = { 
    UserId: {
        href: function(value) {
            return "#/user/" + value;
         },
         text: function(value, parentObject) {
             return parentObject.UserName;
         }
    }
};

var renderer = new ViewRenderer("YourView");
renderer.render(dto, directive);
```

The directive object is an mirror of the data structure, but property for each HTML attribute which should be set. The only exceptions is for "text" and "html" which corresponds to `htmlElement.innerText` and `htmlElement.innerHTML`. Thus you are free to add any amount of functions to a directive node (one per HTML attribute). 

To illustrate that let's go wild:

```html
<div id="YourView">
    <a href="" data-name="UserId"></a>
</div>
```

Code:

```javascript
var dto = { UserId: 1, UserName: "Jonas" };
var directive = { 
    UserId: {
        href: function(value) {
            return "#/user/" + value;
         },
         class: function() {
            return 'active';
         },
         "data-pioneer": function(value) {
             if (value < 10) {
                 return "true";
             } else {
                 return "false";
             }
         }
         text: function(value, parentObject) {
             return parentObject.UserName;
         }
    }
};
```

The generated HTML would look like:

```html
<div id="YourView">
    <a href="#/user/1" data-name="UserId" data-pioneer="true" class="active">Jonas</a>
</div>
```

<h3>Aggregation</h3>

You can also use directives to expose an aggregate result of other fields.

Say that you got a view containing the field "FullName":

```html
<div id="YourView">
    <h1 data-name="FullName"></h1>
</div>
```

.. but the data returned from the server only got "FirstName" and "LastName":

```javascript
{
    FirstName: "Jonas",
    LastName: "Gauffin"
}
```

To get around that problem you can create a simple directive:

```javascript
var directive: {
    FullName: function(value, parentObject) {
        return parentObject.FirstName + " " + parentObject.LastName;
    }
}

var renderer = new ViewRenderer("YourView");
renderer.render(dto, directive);
```

Which will result in the HTML element being populated.

<h2>View mappings</h2>

There are currently a few different attributes that you can use in your views. 

<h3>data-name</h3>

This is the basic one which just maps a property to a specific attribute in your view. You can also use the "id" and "name" attributes instead of "data-name".

Complex objects are of course supported. 

```html
<div id="YourView">
    <div data-name="User">
        <span data-name="FirstName"></span>
        <span data-name="LastName"></span>
    </div>
    <div data-name="Address">
        <span data-name="PostalCode"></span>
        <span data-name="City"></span>
    </div>
</div>
```

.. which would correspond to the JSON object ..

```javascript
{
    User: {
        FirstName: "Jonas",
        LastName: "Gauffin",
    },
    Address: {
        PostalCode: 12345,
        City: "Falun"
    }
}
```

<h3>data-collection</h3>

This attribute is used to process collections/lists in the JSON object.

```html
<div id="YourView">
    <table>
        <tr data-collection="Users">
            <td data-name="FirstName"></td>
        </tr>
    <table>
</div>
```

The attribute must always be set on the parent element to the element that is going to be repeated.

For a regular list you add it on the `ul` or `ol` element:

```html
<div id="YourView">
    <ol data-collection="Users">
        <li data-name="FirstName"></li>
    </ol>
</div>
```

The parent must only contain one child element, you can for instance not do this:

```html
<div id="YourView">
    <div data-collection="Messages">
        <div data-name="subject"></div>
        <div data-name="body"></div>
    </div>
</div>
```

.. instead you need to put them in a container:

```html
<div id="YourView">
    <div data-collection="Messages">
        <div>
            <div data-name="subject"></div>
            <div data-name="body"></div>
        </div>
    </div>
</div>
```

<h3>Empty collections</h3>

Rendering an empty list or table is not very aesthetic, therefore you can add an element below your collection with the attribute "data-unless". When used with an array it simply evaluates if the array is empty or not.

```html
<div id="YourView">
    <div data-collection="Messages">
        <div>
            <div data-name="subject"></div>
            <div data-name="body"></div>
        </div>
    </div>
    <div data-unless="Messages">
        No messages have been written yet. Why don't you take the initiative for once???
    </div>
</div>
```

<h2>data-if</h2>

Finally there are the `data-if` attribute. It evaluates the value as an expression in the context `{ vm: yourViewModel, ctx: <a href="https://github.com/jgauffin/griffin.yo/blob/master/src/lib/Routing/IRouteExecutionContext.ts">IRouteExecutionContext</a>}`.

You could for instance use this in you view:

```html
<div data-if="ctx.routeData['applicationState'] == 'open'">
    <!-- info -->
</div>
```

.. or ..

```html
<div data-if="vm.yourFunction()">
    <!-- info -->
</div>
```

<h2>Global directives</h2>

Sometimes you want to adjust all values of a certain kind. For instance date formatting, other localization rules or something similar. To do that you can register global value directives.

```javascript
var dateAdjuster = {
    process: function(context) {
        //I have a convention where date fields end with "Utc" such as "CreatedAtUtc"
        if (context.propertyName.indexOf("Utc", this.length - "Utc".length) !== -1) {
            context.value = new Date(context.value).toLocalString();
        }
    }
}

Griffin.Yo.ViewRenderer.registerGlobal(dateAdjuster);
```

Once done, all dates in all views will be formatted according to the user browser locale setting. The information in the context can be found <a href="https://github.com/jgauffin/griffin.yo/blob/master/src/lib/Views/IViewDirectiveContext.ts">here</a>.

<h2>Route parsing in links</h2>

If you are using the Spa features of Griffin.Yo you get another feature for free. All href attributes for links located in the views will be parsed by the library.

So if you have mapped a route link this:

```javascript
var spa = new Griffin.Yo.Spa("yourAppName");
spa.mapRoute("application/:applicationId/bug/:bugId/comment/:commentId");
```

.. you can use those values in all links in your view:

```html
<a href="#/application/:applicationId">Return to the application</a> |
<a href="#/application/:applicationId/bug/:bugId">Bug summary</a> |
<a href="#/application/:applicationId/bug/:bugId/comment/:commentId/delete">Delete comment</a>

<!-- rest of the view -->
```

.. the generated view will contain the actual values instead of the routeData specifiers.

<h2>Navigation menus</h2>

Sometimes you want to update the main menu with links that are valid only in the current context. To do that you simply just add the "data-navigation" attribute to a container node. Let's assume that your main layout looks like:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- settings -->
  </head>
  <body>
    <div class="container">
      <nav class="navbar navbar-default">
        <div class="container-fluid">
          <div id="navbar" class="navbar-collapse collapse">
            <ul class="nav navbar-nav">
              <li class="active"><a href="#">Home</a></li>
              <li><a href="#">About</a></li>
              <li><a href="#">Contact</a></li>
              <li class="dropdown">
                <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true" aria-expanded="false">Dropdown <span class="caret"></span></a>
                <ul class="dropdown-menu">
                  <li><a href="#">Action</a></li>
                  <li><a href="#">Another action</a></li>
                </ul>
              </li>
            </ul>
			
            <!-- context menu will be inserted in here -->
            <ul class="nav navbar-nav" id="main-navigation">                    
            </ul>

          </div>
        </div>
      </nav>

      <div id="YoView">
      </div>

    </div> <!-- /container -->

	<!-- scripts... -->
  </body>
</html>
```

Notice the ul with the "main-navigation" attribute. To populate with navigation items from your view, add an element somewhere in your view:

```html
<!-- your view elements here  -->
<div data-navigation="main-navigation">
<li><a href="#/applications">application list</a></li>
<li><a href="#/application/:applicationId">back to application</a></li>
</div>
```

The container will be removed from the view, and the child elements will be inserted into the main menu.

