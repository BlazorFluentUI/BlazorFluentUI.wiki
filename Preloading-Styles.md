ComponentStyles is a project that was created for two reasons:
1. Avoid having to include css files after the user installs a new component.
2. Allow components to change css within code.

One of the drawbacks is that the css doesn't normally load until the component is loaded.  You may perceive a small delay in loading a page full of components.  Components that "popup" use a special component internally called `StylePreloader`.  This will preload the styles of these popup components so there is no delay in showing the component after a click.  `StylePreloader` will only preload styles for components that have implemented `IHasPreloadableGlobalStyles`.  Not all BlazorFabric components implement this interface yet.  (Not all need it.)

Another usage of `StylePreloader` is by setting the property `LoadAllComponents` to true.  
```
<StylePreloader LoadAllComponents="true" />
```
This would work best near the root of your app so that this happens before other components are loaded.  It works by using reflection to search all loaded assemblies for classes that implement `IHasPreloadableGlobalStyles`.  
