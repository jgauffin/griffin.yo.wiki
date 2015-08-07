There are several rendering examples in the [demos](https://github.com/jgauffin/griffin.yo/tree/master/demos/html/Rendering) folder.

### How it works

There exists no bindings in this library (like in other SPA frameworks). Hence each time you want to update the view you have to invoke the render method. You typically have some kind of JSON document that you use to render the view:

```javascript
context.render(yourJson);
```
Views should do not contain decorators or similar. Instead you use directives during the rendering to control how information is rendered.

To localize dates you could for instance use:

```javascript
var directives = { 
    CreatedAtUtc: text(value) { 
        return new Date(value).toLocalString(); 
    }
};
context.render(yourJson, directives);
```

That localization works as long as the user have specified it's language in the browser settings. To force a specific locale you need to use a third party library like `globalize`.

### Directives

Directives is an object that mirrors the json document that you are rendering. The only difference is that instead of the actual value it contains a set of functions. Each function represents a HTML attribute with the exception of `html` and `text`. The represents `innerText` and `innerHtml`.

Thus if you would want to change the style of a tag you could use this:

```javascript
var json = { FirstName: 'Jonas' };
var directives = { FirstName: style(value) { return 'color:red'; } };
context.render(json, directives);
```

### Partial updates

There is no need to render the entire view in one go. It's perfectly fine do partial updates.

For instance if you first render a huge document:

```javascript
var hugeJson = { /*Lots of fields*/ };
context.render(hugeJson);
```
you could later on only update a subset:

```javascript
var partial = { Order: { Delivery: { Address { FirstName: 'Jonas' } } } };
context.render(partial);
```

.. as the other fields are not defined they will not be cleared.