## Add required javascript and css files
1. Add the following link-tag and script-tags to ``wwwroot/index.html``
```
<link rel="stylesheet" href="{your-project-name}.styles.css" />
<script src="_content/BlazorFluentUI.BFUBaseComponent/blazorFluentUi.min.js"></script>
```
Notice that you need to replace `{your-project-name}` with your actual project's name. (No curly braces.)  This is a result of using css isolation.  If you write your own `*.razor.css` files, they will show up under this file as well.

2. Optionally, add Microsoft's assets package to your ``wwwroot/index.html`` file.
```
<link rel="stylesheet" href="https://static2.sharepointonline.com/files/fabric/office-ui-fabric-core/11.0.0/css/fabric.min.css" />
```
This file contains all of the icons that might be in use in this library plus many others.  There are licensing requirements when using them, especially if you use the branding icons.

**OR**

2. Use the tool here to generate your own MS font package: https://uifabricicons.azurewebsites.net/ \
(Remember that the assets package has a more restrictive license. You are required to use it with/for some type of Microsoft product. However, one of their engineers said that using it hosted on Azure would be enough... but I'm not a lawyer, so use caution.)

## Add BlazorFluentUI to ServiceProvider

1. Add the BlazorFluentUI Service to ``Program.cs``

```
public static async Task Main(string[] args)
{
	...;
	builder.Services.AddBlazorFluentUI();
	...;
}
```



## Add BlazorFluentUI Namespace

1. Add the following namespace to ``_Imports.razor``

```
@using BlazorFluentUI
```
All Components within BlazorFluentUI use BFU* prefix so you won't find many name collisions.

## Add Themes

1. Add following as most outside Component to ``App.razor``
```
<BFUTheme>
	<...>
		<Router AppAssembly="typeof(Startup).Assembly" />
	</...>
</BFUTheme>
```
More about Theming you can find [here](https://github.com/BlazorFluentUI/BlazorFluentUI/wiki/Theming---defaults-and-custom "Wiki Theme").

## Add Layer
1. Add following tag to ``App.razor`` to provide components which requires a `BFULayer` (i.e. BFUModal, BFUCallout, BFUTooltip, etc... anything that pops up over already drawn stuff)
```
<BFULayerHost Style="display:flex; flex-direction: row;width:100vw">
    <Router AppAssembly="typeof(Startup).Assembly" />
</BFULayerHost>
```



# Ready for UI creation!
While the components are not exactly equivalent, you can visit the [Fluent UI Website](https://developer.microsoft.com/en-us/fluentui#/controls/web) to see what the component properties do.  

We have a [ServerSide Demo](https://blazorfluentui.azurewebsites.net/) and a [ClientSide Demo](https://www.blazorfluentui.net/) that demonstrate the look and operation of all components in this library.