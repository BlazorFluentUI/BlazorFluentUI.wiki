# Installation
Install NuGet package for the components you want. All packages begin with `BlazorFabric.` and end with the component name. 

# Setup Requirements
## In wwwroot/index.html or Pages/_Host.cshtml
You'll need to add some css and javascript files:
```
<link rel="stylesheet" href="https://static2.sharepointonline.com/files/fabric/office-ui-fabric-core/11.0.0/css/fabric.min.css" />
<script src="_content/BlazorFabric.BaseComponent/blazorFabric.min.js"></script>
```
Previous versions of `BlazorFabric` required css and js files for nearly every component.  Those have since been eliminated by using `ComponentStyles` to replace css files and by combining and minifying all of the javascript into one file.

The only exception is if you want to use `RichTextEditor`.  This component is functional, but it was mostly intended as a demonstration of how to wire up BlazorFabric components into a basic RichTextEditor using quilljs.  This requires additional files:
```
<script src="https://cdn.quilljs.com/1.3.6/quill.js"></script>
<script src="_content/BlazorFabric.RichTextEditor/richTextEditor.js"></script>
```

### Additional step for Server-side Blazor
Add the `GlobalRules` component to your head tag inside _Host.cshtml:
```
<component type="typeof(GlobalRules)" render-mode="ServerPrerendered" />
```

## Startup.cs
Add a `using BlazorFabric` statement, then in your `ConfigureServices` method, add the following:
```
services.AddBlazorFabric();
```
### Additional steps for Client-side Blazor
Add the `GlobalRules` component to the `Configure` method to inject css into your index.html's head:
```
app.AddComponent<App>("app");  // This line is created in the standard client-side template.
app.AddComponent<GlobalRules>("#staticcs");
```

If you plan on using the `Calendar` component, there is currently a mono bug that prevents timezones from working properly.  The following package is a perfect workaround until the mono team fixes the bug.  Install the NuGet package `Toolbelt.Blazor.TimeZoneKit`, then add the following along with the previous components:
```
app.UseLocalTimeZone();
```
## 


If you're using any component that requires a Layer as part of its inner-workings (i.e. Modal, Callout, etc... anything that pops up over already drawn stuff), you need to wrap the Router with a LayerHost.
<BlazorFabric.Layer.LayerHost Style="display:flex; flex-direction: row;width:100vw">
    <Router AppAssembly="typeof(Startup).Assembly" />
</BlazorFabric.Layer.LayerHost>
Add "AddBlazorFabric" to Startup.cs in Service-Configuration-Method
	services.AddBlazorFabric();