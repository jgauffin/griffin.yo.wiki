1. Start by downloading the script (`Griffin.Yo.js` or `Griffin.Yo.ts`)
2. Create a new empty HTML page in your project (the layout HTML)
3. Add a DIV in it where the content should be rendered, give it the attribute `id="YoView"` 
4. Add the script and routes.

Example page:

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>Demo</title>
</head>
    <body>
        <div id="YoView">
        </div>
        <div class="navigation">
            <a href="#users/1">Show user</a>
            <a href="#/">Index</a>
        </div>
        <script src="Yo.js" type="text/javascript"></script>
        <script type="text/javascript">
            var spa = new Griffin.Yo.Spa('DemoApp');
            spa.mapRoute('', 'home/index');
            spa.mapRoute('user/:id', 'users/details');
            spa.mapRoute('users/', 'users/list');
            spa.run();
        </script>
    </body>
</html>
```

If you take a look at the routes you'll see that the user details route contains `:id`. That's how you bind variables in routes. To access them in view models you would in this case use `context.routeData['id']`.

The `DemoApp` argument to the constructor is used for namespacing/closures. The view model is declared in it. 

View models should per default be located in the folder specified in the route. For instance the `DetailsViewModel` should be located in the folder `ViewModels\Users\DetailsViewModel.js`, while the `IndexViewModel` should be located in the `ViewModels\Home\IndexViewModel.js` folder. 

Views are located under the `Views` folder. In the above example they are defined as `Views\Home\Index.html` and `Views\Users\Details.html`


### View model

The purpose if the view model is to take the information from your business layer and adapt it for a view (or take the information from the view and adapt it for the business layer).

Thus all logic in it should have just that specialized purpose. This library do not care if your business logic is located server side (and interacted with using ajax/websockets) or if it's somewhere else in the website as javascript. That's entirely up to you. 



TypeScript example:

```javascript
/// <reference path="../../Griffin.Yo.ts"/> 
 
module DemoApp.Users {
    import Yo = Griffin.Yo;
 
    export class DetailsViewModel implements Yo.IViewModel {
        public getTitle(): string {
            return 'User details';
        }
 
        public activate(context: Yo.IActivationContext): void {
 
            //rendering.
            context.render({ Name: 'Hello world users' });
 
            //You can load data like this:
            Yo.Http.get('/user/' + context.routeData['id'], xhr => {
                context.render(xhr.responseBody);
            });
        }
 
        public deactivate() {
          //invoked when the user navigates to another page.
        }
    }    
}
```

... or in plain JavaScript:

```javascript
var BasicApp = BasicApp || {};
BasicApp.Users = BasicApp.Users || {};
BasicApp.Users.DetailsViewModel = (function () {
    function DetailsViewModel() {
    }
    DetailsViewModel.prototype.getTitle = function () {
        return 'User details';
    };
    
    // the context keeps everything scoped
    // to within the element (i.e. section of the main view)
    // that is the target for this view model.
    //
    // thus the VM only needs to know how to render information
    // and not where.
    DetailsViewModel.prototype.activate = function (context) {
        
        //Data is rendered into view 
        //before it's appended to the document
        context.render({ Name: 'Listing users' });
        
        //resolve = model ready to be rendered.
        context.resolve();
    }
    
    DetailsViewModel.prototype.deactivate = function () {
    };
    return DetailsViewModel;
})();
```

### View

The view is just plain HTML with a view special attributes:

* data-name: Identifies the property in your DTO/json object.
* data-collections: Identifies the property in your DTO/json object (should be rendered as a collection).

`data-name` can be exchanged with the regular `name` and `id` attributes, while `data-collection` always have to be used for collections.

```html
<div id="DetailsView">
    <h1 data-name="Name"></h1>
    <table>
        <tbody>
            <tr data-collection="Users">
                <td data-name="Id"></td>
                <td data-name="UserName"></td>
            </tr>
 
        </tbody>
    </table>
    <div data-unless="Users">No users have been added</div>

    <div data-name="Address">
        <div data-name="Postal">
            <span data-name="ZipCode"></span>
            <span data-name="City"></span>
            <input name="Name" />
        </div>
    </div>
</div>
```

### Navigation

The library listens on the `hashchange` event and will load new view models when the hash changes.

Hence you do not need to do anything more than change the hash like `window.location.hash = "#/user/1"` to load another view model.

That means that you can also use regular links in your views to trigger navigation (as long as they are hash links).

The library also support `hashbangs` (#!) as long as you take care of the server side requests.

### Conclusion

That's all that is required to get started. Read the other wiki pages for more information about rendering, routes or view models.