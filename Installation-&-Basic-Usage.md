# Installation
Install NuGet package for the control you want. All packages begin with `BlazorFabric.` and end with the component name. 

The Blazor team has been inconsistent with how static files from component libraries are added to projects in the past. Going forward, you'll need to add all javascript and CSS assets from the component packages manually. You can just copy/paste the section from the test app's index.html. You can also use my helper VSIX extension (may have major bugs! Be sure to compile once for assets to show up.): https://marketplace.visualstudio.com/items?itemName=LeeMcPherson.BlazorLibraryAssetHelper&ssr=false#overview
Optionally, add Microsoft's assets package to your index.html or _Hosts.cshtml file.
<link rel="stylesheet" href="https://static2.sharepointonline.com/files/fabric/office-ui-fabric-core/11.0.0/css/fabric.min.css" />

OR

Use the tool here to generate your own MS font package: https://uifabricicons.azurewebsites.net/

(Remember that the assets package has a more restrictive license. You are required to use it with/for some type of Microsoft product. However, one of their engineers said that using it hosted on Azure would be enough... but I'm not a lawyer, so use caution.)

If you're using any component that requires a Layer as part of its inner-workings (i.e. Modal, Callout, etc... anything that pops up over already drawn stuff), you need to wrap the Router with a LayerHost.
<BlazorFabric.Layer.LayerHost Style="display:flex; flex-direction: row;width:100vw">
    <Router AppAssembly="typeof(Startup).Assembly" />
</BlazorFabric.Layer.LayerHost>
Add "AddBlazorFabric" to Startup.cs in Service-Configuration-Method
	services.AddBlazorFabric();