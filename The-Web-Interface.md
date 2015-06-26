### Abstracting jWic from the Web

One of the goals for jWic is to abstract the application from the surrounding environment. To reach this goal, jWic packs an application into kind of a nutshell, that has a clear interface to the outer world. But in the end, jWic applications still run in a browser, so how is this abstraction made?

The most important difference to a common web application is that the application instance is kept alive in the server’s memory during it’s lifetime (unless it is serialized out to disk in the meantime). When the user does some action in your application, eg. clicks a link, the page is submitted to the DispatcherServlet. The content of the page is actually contained within a form tag with the session ID stored in the form, so that the dispatcher can retrieve the matching SessionContext to update the state of the controls.

Each field that was submitted within the form is examined and the value is stored in the corresponding Field element of the control that has created it. The action that has lead to the submit is examined by the control and events fired to the application that contains the control to allow the application to react to the event eg. start a wizard when a link is clicked.

## Field Mapping

A HTML form often contain elements that allow the user to enter or select data. They are defined by an input, select or textarea tag. The data that is inside those fields is send to the server when the page is submitted. 
When a control uses fields, it must create a Field object that acts as a container for the data. A Field contains an String or an array of String objects.
Field-objects are very similar to Controls, except that they do not get rendered themselves. When a Field is created, it must get bound to a control and get a unique name. If no name is given, a unique ID is calculated for that field. Based upon the name and the control-id of the parent control, a unique id is generated for that field. This allows the framework to map submitted field values to the right Field object.

Fields are created like controls:

    public class TextField extends Control {
        private Field field;
        public TextField(IControlContainer container, String name) {
            super(container, name);
            field = new Field(this, "name");
            field.setValue("Default Value");
        }
    }

The velocity template that renders the HTML code must use the Field objects properties. For the above sample, it looks like this:

    #set($field = $control.getField("name"))
    <input name="$field.id" value="$jwic.formatInp($field.value)">

The resulting HTML code could look like this:

    <input name="fld_controlid.name" value="Default Value">

The control could access the field using this piece of code:

    public String getText() {
        return field.getValue();
    }
    public void setText(String text) {
        field.setValue(text);
    }

This makes a control independent from other controls on the form. It is very important not to create static field names which would create conflicting fields if you have more then one instance of the same control on your page.

A Field object provides a ValueChangedEvent, that is fired when the value has changed. 

> Note that there is a standard jWic control for every standard HTML field like input, select and textarea. As long as those standard controls fulfil your requirements, you wont have to deal with the Field object.

## Handling Actions

Most controls provide the user with some sort a interface that may trigger an event. Such an element might be a button or a link that can be clicked by the user. Whenever a user (or script) performs an action, the information must be submitted to the server, including the information which control is responsible and what kind of action has happened. 

The submit is performed by a JavaScript function defined by the framework. The syntax looks like this:

    JWic.fireAction(controlId, action, parameter);

In older jWic versions, this function was called like links that got constructed using the controls createActionURL method. This method however, is no longer the preferred way and may get deprecated in future version. Instead, it is recommended for the control to attach the behavior via a separate .js code or to directly embed it. Here are a few ways how controls can trigger actions:

**Way 1**: Attach to the event using a separate JavaScript control file (Also see [JavaScript Support](/xwic/jWic/wiki/JavaScript-Enabled-Controls))

    # MyControl.vtl: 
    <button id="my_$control.controlID">Click Me</button>

And the JavaScript control file:

    # MyControl.js
    {
        afterUpdate: function(element) {
            var btn = JWic.$('my_$control.controlID');
            if (btn) { 
                btn.click(function(event) {
                    JWic.fireAction('$control.controlID', 'click', '')
                });
            }
        }
    }

**Way 2**: Directly embed the JS link (template):

    <button onClick="JWic().fireAction('$control.controlID', 'click', '')">Click Me</button>

**Way 3**: Use the ''createActionURL method''. Note that this method is no longer recommended (but you may still see it):

    <a href="$control.createActionURL("clicked", "")">$control.title</a>
    # Results in:
    <a href="javascript:JWic.fireAction('app.mylink', 'clicked', '')">link</a>

So now what happens when such an event is triggered? The JavaScript function saves these parameters in hidden fields and submits the form via an AJAX call. The dispatcher will then get the specified control and call the controls actionPerformed(String action, String acpara) method. The default implementation of this methods will then try to find a method that starts with ‘action’ followed by the actionId and invokes it. The code for the above action would look like the following code:

    public void actionClicked(String parameter) {
        notifySelectionListeners();
    }

If the method does not expect parameter values, the String argument can be omitted:

    public void actionClicked() {
        notifySelectionListeners();
    }

If both methods exist, the method that takes a String argument is preferred.

If you do not wish to make use of this action delegation, you can override the actionPerformed method and handle the several actions on your own.

Sample:

    public void actionPerformed(String actionId, String parameter) {
        if (actionId.equals("clicked")) {
            notifySelectionListeners();
        } else if (actionId.startsWith("..")) {
            ...
        }
    }

Once the action is handled, the engine will scan the control tree to find any control that is 'dirty' and requires an update on the page. For this it evaluates the `isRequiresRedraw()` method of the control. If the value is true, the control is rendered and the result is send back with the response.

**Important**: If an action has modified your control in a way that it needs to be updated on the client, the control needs to set the `requiredRedraw` flag. The easiest way to do this is to simply call 'requireRedraw()':

    public void doSomeAction() {
        this.color = color.blur();
        requireRedraw();
    }

