jWic is using jQuery in the backend as well as selected jQuery UI widgets in the frontend. This means that the basic layout is defined by jQuery UI css themes. On top of those, jWic adds custom styles where needed, to align controls to the general UI look & feel.

# The Files

By principle, everything in the jWic folder in your web app path should not be modified. When you install a newer jWic version, you usually override the entire jWic folder. So try to not touch those files.

If you want to start building a custom theme, you should start looking into the `themes` folder. The theme is loaded with the page, as it is defined in the `include.header.vtl` file. The theme folder that is picked is defined by the `themeName` property in the `SessionContext`. Changing this property causes the page to reload with the different theme specified. So to start your custom theme, it makes sense to copy one of the existing themes into a new folder and start modifying it.

The themes folder contains one folder with the name of the theme selected. Within this folder, you need to have at least the theme for jQuery and jWic. On top of this, you can add a folder for your own custom styles.

Technically, there are three layers of CSS customization:

* Core style definition in the jwic folder, that defines a basic, default layout
* Theme styles loaded from the themes folder, that defines the jQuery UI styles and adjustments to the basic styles defined in the core
* Custom styles loaded by an application

As mentioned, you should not touch the core styles unless necessary, but work with themes and custom styles. To get started with a complete new theme, you might want to consider the jQuery UI Themeroller (http://jqueryui.com/themeroller/).

## Custom Styles

In the folder you run the application(s) from, you have the file `jwic.page` which specifies your application specific JavaScript and CSS files. In this file, you can add your files like this:

    #parse("jwic/include.header.vtl")
    ## add your custom META, SCRIPT or LINK tags here
    <link rel="stylesheet" type="text/css" href="demo.css">
    <link rel="stylesheet" type="text/css" href="themes/${context.themeName}/theme.css">
    <SCRIPT LANGUAGE="JavaScript" SRC="demo.js"></SCRIPT>
    	
    #parse("jwic/include.body.vtl")
    
    <!-- content -->
    $content.render()
    <!-- /content -->
    #parse("jwic/include.footer.vtl")

Since the file is a velocity template itself, you can inject the themeName property into the path or filename of your references, like it is done for the second css file.

