For some controls, you might want to add additional behavior that should run on the client side using JavaScript. For this, jWic allows you to add JavaScript code to a control that is executed during the lifecycle of the control within the client page.

To add behavior to a control, you need to add the annotation `@JavaScriptSupport` to the class itself. This way jWic will search and add a JavaScript file to the updates. The JavaScript file is using the template name of the control with a `.js` extension. Usually, it is in the same package as the control itself, so you will end up with a structure like this:

    MyControl.java
    MyControl.vtl
    MyControl.js
    MyControl.static.js <- optional

## The MyControl.js File

The JS file is a velocity template itself, that is merged with the control before it is send together with the updated vtl code to the client. [Open JavaScript Template File](/xwic/jWic/blob/master/doc/BasicControlScript.js)

The content of the file must be a proper JavaScript object that has a couple of functions that handle different events. Those are:

* `beforeUpdate()` - This is invoked before the update is performed. 
* `doUpdate(element)` - Invoked when the element is being updated. This may be used by a control to update the element via JavaScript and prevent the HTML to be replaced with the content of the rendered vtl file. In that case, the method needs to return true, to prevent jWic from replacing the elemtn.
* `afterUpdate(element)` - Invoked after the update was done and the element was either updated by the doUpdate(..) method or by replacing the HTML piece. This is useful to further manipulate the element via JavaScript
* `destroy(element)` - Invoked when the element is about to be removed from the DOM. This happens if the control itself or a parent container is removed or refreshed.


## The MyControl.static.js File

The MyControl.js file is always transfered to the client when the control is updated. Therefore, it should be keept rather small. For larger blocks of code, it is better to keep them in a custom .js file referenced from your jwic.page file OR to place it in a *.static.js file that is loaded only once. All you have to do is to add a file with the extension `.static.js`. jWic will recognize that the file exists and will load it once if the control is used. [Open JavaScript Static Template File](/xwic/jWic/blob/master/doc/BasicControlScript.static.js)
