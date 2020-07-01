# How To Use: ClientSide Blazor

## Add required javascript file
1. Add the following script-tag to ``wwwroot/index.html``
```
<script src="_content/BlazorFluentUI.BFUBaseComponent/blazorFluentUi.min.js"></script>
```
2. Optionally, add Microsoft's assets package to your ``wwwroot/index.html`` file.
```
<link rel="stylesheet" href="https://static2.sharepointonline.com/files/fabric/office-ui-fabric-core/11.0.0/css/fabric.min.css" />
```

**OR**

2. Use the tool here to generate your own MS font package: https://uifabricicons.azurewebsites.net/ \
(Remember that the assets package has a more restrictive license. You are required to use it with/for some type of Microsoft product. However, one of their engineers said that using it hosted on Azure would be enough... but I'm not a lawyer, so use caution.)

## Add BlazorFluentUI to ServiceProvider

### Up on Blazor WebAssembly 3.2.0

1. Add the BlazorFluentUI Service to ``Program.cs``

```
public static async Task Main(string[] args)
{
	...;
	builder.Services.AddBlazorFluentUI();
	...;
}
```

### Before Blazor WebAssembly 3.2.0

1. Add the BlazorFluentUI Service to ``Startup.cs``

```
public static async Task Main(string[] args)
{
	...;
	services.AddBlazorFluentUI();
	...;
}
```

## Add CSS-class tag

1. Add the following style-tag to ``wwwroot/index.html``
```
<head>
	...;
	<style id="staticcs"></style>
	...;
</head>
```

## Add CSS-class tag to RootComponents

### Up on Blazor WebAssembly 3.2.0
1. Add the CSS-class tag to RootComponents in ``Program.cs``

```
public static async Task Main(string[] args)
{
	...;
	builder.RootComponents.Add<BFUGlobalRules>("#staticcs");
	...;
}
```
### Before Blazor WebAssembly 3.2.0
1. Add the CSS-class tag to RootComponents in ``Startup.cs``

```
public void Configure(IApplicationBuilder app)
{
	...;
	app.AddComponent<BFUGlobalRules>("#staticcs");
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

## Add StylePreLoader
1. Add following tag to ``App.razor`` direct after `BFUTheme`-tag to automaticaly preload styles from all components that implements `IHasPreloadableGlobalStyles`
```
<BFUTheme>
	<BFUStylePreloader AppAssembly="typeof(MainLayout).Assembly" LoadAllComponents=true /> 
	...
```

# Ready for UI creation!
While the components are not exactly equivalent, you can visit the [Fluent UI Website](https://developer.microsoft.com/en-us/fluentui#/controls/web) to see what the component properties do.  

We have a [Server-side Demo](https://blazorfluentui.azurewebsites.net/) and a [Client-side Demo](https://www.blazorfluentui.net/) that demonstrate the look and operation of all components in this library.