The concept of this library is based on MVVM (Model, View, ViewModel) where you is responsible of the model (aka business layer).

This page is more about explaining the mechanics of each part in the library. Read the quick start if you are more interested in just using them.

### Basic requirement

Each view model must be related to a single view. 

The motivation to that is that a VM is just used to take information from the model (BL) and but it in the view or vice versa. That means that all code in the view model is just for that responsibility. Wanting to let a VM to do more than that would defeat the purpose of a view model.

### Initialization

Once a new route have been selected this library will load the view model and the view from server side. Those documents (the JavaScript and the html page) will then be cached within the library. So the next time the same route is requested the documents will just be taken from the cache.

Once the documents are loaded the library will generate a new `HTMLElement` and put the contents of the view inside it. The element is not attached to the document yet. Once the view is loaded the library will put the script inside a `SCRIPT` tag and then load the view model.

Once the VM is loaded the `activate` function will be invoked. The VM know have a chance to load information from the server (through ajax) or do whatever it need to do be able to populate the view. Once the VM has all it's information it can use `context.render` to populate the view.

Once the VM is ready it MUST invoke `context.resolve()` to tell Griffin.Yo that the view is ready to be displayed. Only then will the view be attached to the HTML document.

This technique eliminates partial updates of the view (especially if you fetch information from server side).

### View models

View models must implement the `IViewModel` interface that looks like this:

```csharp
 /**
     * A view model (controlling what is presented in a view and also acts on events)
     */
    export interface IViewModel {
        /**
         * Document title
         * Will be invoked after activate as been run
         */
        getTitle(): string;

        /**
         * This viewModel just became active.
         */
        activate(context: IActivationContext): void;

        /**
         * User is navigating away from this view model.
         */
        deactivate();
    }
```

Activation means that the view model is about to get displayed in the document. 

The library only leaves the following guarantees for view models:

* The context passed in `activate` is valid until `deactivate` is invoked.
* The view is only displayed between the `context.resolve()` invocation and the `deactive` method is invoked.

The same VM object can therefore be reused each time the same route is invoked. It's therefore recommended that you do all bootstrapping in the `activate` method and not the constructor.

During activation the VM can use the following interface to get ready:

```csharp
/**
      * Context used when a view model is activated.
      * Do note that the VM MUST invoke either resolve or reject once all data have been loaded. No rendering
      * will take place unless so.
      */
    export interface IActivationContext {
        /**
         * Information resolved from the route mapping.
         * For instance if the route is 'user/:userId' then this will be the object '{ userId: 10 }'.
         */
        routeData: any;

        /**
         * Element that the view is being rendered into. It has not been attached to the document yet.
         */
        viewContainer: HTMLElement;

        /**
         * Should be used to populate the view with information
         * @param data data to populate the view with
         * @param directives directives that adopts the data to fit the view.
         */
        render(data: any, directives?: any);

        /**
         * Render partial view
         * @param partialSelector Id/Selector for the part to update
         * @param data data to populate the part with
         * @param directives directives that adopts the data to fit the view.
         */
        renderPartial(partialSelector: string, data: any, directives?: any);


        /**
         * Used to identify elements in the view
         */
        select: Selector;

        /**
         * Used to subscribe on events in the view.
         */
        handle: EventMapper;

        /**
         * View model has been initialized OK, View can be loaded.
         */
        resolve(): void;

        /**
         * View model failed to load OK
         */
        reject(): void;
    }
```

### Displaying content

Typically the result from the view/viewmodels are rendered into the main content div `#YoView`. But that is not an requirement.

ViewModels can be mapped to any HTML element in the main layout HTML page. Simply specify the target id when adding the routes:

```javascript
spa.mapRoute('/', 'home/index');
spa.mapRoute('/user/:userId/brief', 'user/brief', "sideBar");
spa.mapRoute('/forum/:forumId/brief', 'forum/brief', "sideBar");
```

In that way you do not have to keep track of where content should go inside the VMs. Just render links as normal and let the library push the view into the correct view container.

### Routes

This library will execute the router each time the document hash have been changed, not matter if the user clicked on a link with a hash `<a href="#/user/1">Display user</a>` or if you used JavaScript `document.location.hash = "#/user/1";`.

Another nice feature is that the library will automatically resolve route data in all links that are present in views. i.e. if you have  `<a href="/user/:userId/details">Back to user</a>` the `:userId` will be replaced with the correct id before the view is attached to the HTML document.


