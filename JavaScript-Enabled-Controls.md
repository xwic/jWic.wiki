For some controls, you might want to add additional behavior that should run on the client side using JavaScript. For this, jWic allows you to add JavaScript code to a control that is executed during the lifecycle of the control within the client page.

To add behavior to a control, you need to add the annotation `@JavaScriptSupport` to the class itself. This way jWic will search and add a JavaScript file to the updates. The JavaScript file is using the template name of the control with a `.js` extension. Usually, it is in the same package as the control itself, so you will end up with a structure like this:

    MyControl.java
    MyControl.vtl
    MyControl.js

The JS file is a velocity template itself, that is merged with the control before it is send together with the updated vtl code to the client. [Open standard JavaScript Template](/xwic/jWic/blob/master/jWic/doc/BasicControlScript.js)