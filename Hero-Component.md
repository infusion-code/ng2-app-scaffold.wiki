## Purpose

The Hero Component provides a badge in the top level navigation from which user-centric actions can be performed. The image below illustrates the Hero Component in its badge state and in its expanded state.  

[[https://github.com/infusion-code/ng2-app-scaffold/blob/master/assets/HeroComponentBadge.png|alt=Hero Component Badge]]
[[https://github.com/infusion-code/ng2-app-scaffold/blob/master/assets/HeroComponentExpanded.png|alt=Hero Component Expanded]]

## Usage
The Hero Component is natively included in the [[Top Nav]] component, but can also be used independently if so desired. 

```
<topnavhero></topnavhero>
```

## Inputs and Injectables
The Hero Component has no inputs. 

The Hero Component requires two injectables:
* an instance of [[Hero Service]], and 
* an instance of the ng2 Router.
