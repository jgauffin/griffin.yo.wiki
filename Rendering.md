There are several rending examples in the [demos](https://github.com/jgauffin/griffin.yo/tree/master/demos/html/Rendering) folder.

There exists no bindings in this library. Hence each time you want to update the view you have to invoke the render method. You typically have some kind of JSON document that you use to render the view:

```javascript
context.render(yourJson);
```

As the view do not contain any decorator or similar you use directives to control how information is rendered.

To localize dates you could for instance use:

```javascript
context.render(yourJson, { CreatedAtUtc: text(value) { return new Date(value).toLocalString(); }});
```

That works as long as the user have specified it's language in the browser settings. To force a specific locale you need to use a third party library like `globalize`.

