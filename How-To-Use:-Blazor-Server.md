## Add required css and javascript files
The library is using fuctionality avialable since .NET 5 to automatically load the required JavaScript when needed. No need to add script tag.

1. Make sure the stylesheet tag for your project is added to ``Pages/_Host.cshtml``
```
<link rel="stylesheet" href="{your-project-name}.styles.css" />

```
Notice: the {your-project-name}.styles.css tag should already be present (with your actual project's name and without curly braces). This is a result of using css isolation. If you write your own *.razor.css files, they will be bundled into this file as well. If the tag is not there, make sure to add it.

2. Optionally, add Microsoft's assets package to your ``Pages/_Host.cshtml`` file.
```
<link rel="stylesheet" href="https://static2.sharepointonline.com/files/fabric/office-ui-fabric-core/11.0.0/css/fabric.min.css" />
```
This file contains all of the icons that might be in use in this library plus many others. There are licensing requirements when using them, especially if you use the branding icons.

**OR**

2. Use the tool here to generate your own MS font package: https://uifabricicons.azurewebsites.net/ \
(Remember that the assets package has a more restrictive license. You are required to use it with/for some type of Microsoft product. However, one of their engineers said that using it hosted on Azure would be enough... but we are not lawyers, so use caution.)

3. If you want to use the (experimental) RichTextEditor component, add the following lines
```
<script src="https://cdn.quilljs.com/1.3.6/quill.js"></script>
<script src="_content/BlazorFluentUI.CoreComponents/richTextEditor.js"></script>
```

## Add BlazorFluentUI to ServiceProvider

1. Add the BlazorFluentUI Service to ``Startup.cs``

```
public void ConfigureServices(IServiceCollection services)
{
	...;
	services.AddBlazorFluentUI();
	...;
}
```

## Add BlazorFluentUI Namespace

1. Add the following namespace to ``_Imports.razor``

```
@using BlazorFluentUI
```

If you are using one of the List components in your pages, also add 
```
@using BlazorFluentUI.Lists
```

The components within BlazorFluentUI don't use a prefix. This makes comparing components to their React sibling easy and transparent. Unfortunately this leads to a naming collisions with the `List` and `NavLink` components. When using (one of) these components, you need to provide the full name (`BlazorFluentUI.Lists.List`, `BlazorFluentUI.Routing.NavLink` ) and add the correct `@using' statements in your .razor and .razor.cs files:
```
@using BlazorFluentUI.Lists
...
<BlazorFluentUI.Lists.List.../>
...
```
**AND/OR**
```
@using BlazorFluentUI.Routing
...
<BlazorFluentUI.Routing.NavLink .../>
...
```

## Add Themes

1. Add following as most outside Component to ``App.razor``
```
<Theme>
	<Router AppAssembly="typeof(Program).Assembly" />
		<...>
	</Router>
</Theme>
```
More about Theming you can find [here](https://github.com/BlazorFluentUI/BlazorFluentUI/wiki/Theming---defaults-and-custom "Wiki Theme").

## Add Layer
1. Add following tag to ``App.razor`` to provide components which requires a `Layer` (i.e. Modal, Callout, Tooltip, etc... anything that pops up over already drawn stuff)
```
    <Router AppAssembly="typeof(Program).Assembly" />
        <...>
    </Router>
    <LayerHost />
```
# Ready for UI creation!
While the components are not exactly equivalent, you can visit the [Fluent UI Website](https://developer.microsoft.com/en-us/fluentui#/controls/web) to see what the component properties do.  

We have a [Blazor Server demo](https://blazorfluentui.azurewebsites.net/) and a [Blazor WebAssembly demo](https://www.blazorfluentui.net/) that demonstrate the look and operation of all components in this library.