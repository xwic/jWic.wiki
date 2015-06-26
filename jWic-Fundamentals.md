A jWic application is a collection of controls that provide a (web-)interface for a user. An application is started when a user requests a resource from the web-server that is linked to the application they wish to start. The application is then loaded into the server’s memory until the user exits the application or their session times out.

Each user session has it’s own instance of the application and a user may have multiple instances of an application on the server within the same session. This could be the case when you are using generic applications, like an object editor app. A user may reference (link) from one editor instance to another which works with a different object. They are then able to return to their previous instance, which is still in the same state as when they left it.


# What is a Control?

A Control is a JavaBean that represents one or more elements on a web-page. It maintains its own state, which can be changed by the user or the application code. These changes are reflected to the user the next time the application (or parts of it) is rendered into a HTML page. 

Controls are rendered to HTML using a ControlRenderer. While the control specifies the type of renderer required, the framework chooses the implementation. Read more about renderers in Chapter 3 (Renderers).

Controls must extend the abstract `de.jwic.base.Control` class.

## Control Lifecycle
Controls are created using their constructor, just like any other java object. Earlier versions of jWic have used the factory pattern to create controls, but this has been removed for simplicity. 

A control lives in a hierarchy of controls and containers. Therefore, the control must be added to a container, which results in the initialisation of the control. Since version 3.0 of jWic, the container must be provided in the constructor of the control. This way it is impossible to create control instances that are not fully initialised.

Sample:

    Button button = new Button(container, "abortButton");
    button.setTitle("Abort");

A control must implement a constructor with the arguments for the container the control should be added to and the name of the control. After the super(..) constructor has been invoked, the control may then initialise itself.

Sample:

    public MyControl(IControlContainer container, String name) {
    	super(container, name);
       	// setup the control
    }

Controls are destroyed when they are removed from their container. This happens if the control is removed by the application code or when the application is destroyed (i.e. because the user exited the application).

Each control implements the Serializable interface and should adhere to the rules for serialization. This enables the JWicRuntime to serialize a running application to disk to avoid excessive memory usage. It is also a must for clustering.

### Convenience Constructors – Just Say No

> “Some programmers demand convenience constructors using arguments such as, "Every time a button is  created, I always set the text so there should be a button constructor that takes a string". Although it is tempting to add convenience constructors, there is just no end to them. Buttons can have images. They can be checked, disabled and hidden. It is tempting to provide convenience constructors for these properties as well. When a new API is defined, even more convenience constructors are needed.” 
Quote: SWT: The Standard Widget Toolkit chapter 1.1

This design principle used is to minimize the size of the control library and to provide consistency, and therefore jWic does not normally provide convenience constructors.

## Control Container

Containment (sometimes called nesting) is a valuable technique that allows one control to be placed inside another. ControlContainer support nesting of controls, allowing you to build complex containment hierarchies.

ControlContainer in jWic are controls themselves, except the SessionContext which acts as the root element in the application hierarchy. You can navigate from a control to it’s parent using the getContainer() method, which returns either a ControlContainer or the SessionContext. Both of these classes implement the IControlContainer interface.

## Control Name and Id

Each control must have a name to be identified within its container. The name must be unique within the container the control lives in. If the name is null or omitted , the container will generate a unique name for the control. 

To identify a control within your application, a unique control id is composed when a control is added to a container. The control id represents the path to the control, using the name of each control in the hierarchy separated with a dot.

The name and id of a control cannot be changed once it is set.

Sample Hierachy

    Control             Parent          Name        Id
    MyApp               SessionContext	app         app
    + InputBox          MyApp	        txt1        app.txt1
    + Button            MyApp	        btOk        app.btOk
    + ToolBar           MyApp	        abar        app.abar
       + Button         ToolBar         save        app.abar.save

# Events and Listeners

An event is simply an indication that something interesting has happened. Events, such as "element selected" are issued when the user interacts with controls. Event classes, used to represent the event, contain detailed information about what has happened. For example, when the user selects an item in a dropdown list, an event is created, capturing the fact that a "selection" occurred. The event is delivered to the application via a listener.

A listener is an instance of a class that implements one or more agreed-upon methods whose signatures are captured by an interface. Listener methods always take an instance of an event class as an argument. When something interesting occurs in a control, the listener method is invoked with an appropriate event.

The event model in jWic follows the JavaBeans listener pattern. Common events and their corresponding listeners are found in the de.jwic.events package.
Events in jWic are usually defined by controls. The controls are notified by the framework that the user has triggered an action that is related to the control. The control examines the user action and fires an event, when appropriate, that an application programmer can register for and react to.

The following code fragment demonstrates how a to add a listener to a listbox to get notified when the selection has changed:

    listbox.addElementSelectedListener( new ElementSelectedListener() {
        public void elementSelected(ElementSelectedEvent event) {
            // element selected
        }
    });

# The SessionContext

The SessionContext represents one instance of your application. It acts as the container for your root control(s) and provides methods to control your application, such as exit().

A SessionContext object is created by the JWicRuntime when a user starts a new application. As the session context is not present in the UI, a control must be added to the SessionContext which is the root-control. According to the IControlContainer interface, the SessionContext may have more than one child-control, but the framework will render only one root control and its childs at a time. 

## Control Stack

The SessionContext maintains a stack of controls that are rendered as top-control. A top-control is the only object being rendered, including its child. Any control may be pushed on top of this stack, hiding all other controls in the stack. When the control is done, it may pop the control, returning to the previous one.

This mechanism is used to bring up dialog or wizard pages that should hide the previous controls. Imagine a mail-client application with a textfield to input the receiver mail address. When the user hits the "Lookup" button, you want to display an address lookup page and hide the mail form. This is done using the control stack.

The following code opens a dialog:

    public void lookupNamesAction() {
        dialog = new AddrDialog(parent, "addr");
        dialog.addElementSelectedListener(this);
        getSessionContext().pushTopControl(dialog);
    }

And this closes the dialog:

    public void elementSelected(ElementSelectedEvent event) {
        fieldTo.setText(dialog.getSelectedAdress().getMail());
        getSessionContext().popTopControl();
        dialog.destroy();	// remove the control
        dialog = null;
    }


### Control Stack vs. Control Visibility

Another way of handling this issue is to place all possible controls into one page (container) and "hiding" all controls using the visible property, except the one on top. We discourage using this pattern as the complexity rises with the number of top-controls to handle. In this case, the controller must know all possible controls on top and manage them.
One more advantage of the control stack is that any control can push a control on top, without their parent control knowing it.

# The Application

An Application object is used to manage the lifecycle of your application. The application class is responsible to create the root controls. It receives events from the framework when the application gets initialised and when it is destroyed.

Every jWic application you create should start with a subclass of  Application. If you extend the abstract Application class, you will only have to implement the createRootControl(..) method where you create your application controls. 

Sample:

    public class MyApplication extends Application {
        public Control createRootControl(IControlContainer container) {
            // create a page
            Page page = new Page(container);
            page.setTitle("My-Application");
        
            Calculator calc = new Calculator(page);
            //You must return the control that is the root of the application!
            return page; 
        } 
    }

# The Page

The abstract class Page is extending the ControlContainer, adding a few special properties relevant for top-controls. Controls that act as a top- (or sometimes called root-) control are supposed to extend Page instead of the standard ControlContainer.

The Page control can specify the title of the html-page and receives client specific information about the visible width and height of the frame the application runs in as well as the top and left scrolling position of the page. The width and height of the frame enables controls to adjust their layout. The scrolling position is used to reposition the html page to the place it was before the submit.

If the top control is not the Page class or a subclass of it, this information is lost and after each submit, the html page is positioned at the top left position. Therefore, it is highly recommend that your top-controls inherit from the Page class. Imagine how annoying it is for the user when digging down a big tree, scrolling down over and over again.

Continue reading about [The Web Interface](/xwic/jWic/wiki/The-Web-Interface)