the actual rendering logic of the router can be in a 'free' or a 'mapped' mode. both modes allow infinite nesting of routes and they both use a json based query for serializing the routing state. the router uses `core.components` to select components to render. `core.components` holds all the components that were created using `core.Component`.

#### Free mode
In free mode every component created with `core.Component` can be rendered by using it's name. this mode may be handy during development as it lets you structure your app dynamically before hard-coding it's actual structure.
```jsx
core.Component('Main', props => <div>Main page</div>);

location.hash = 'Main';
```

#### Mapped mode
In mapped mode a map object is provided to the router and only components permitted by this map may be rendered to screen.  a default value may be assigned to each level in case of missing or invalid paths.

```jsx
core.tree.set(['core', 'router', 'map'], [{ name: 'welcome', type: 'Main' }])

core.Component('Main', props => <div>Main page</div>);

location.hash = 'welcome';
```

### Query and route
The core's routing system is designed to enable very complex states to be expressed in your app's address. this allows your app to have links pointing to a very specific application state. to achieve this flexability a JSON object is being serialized to and from the address bar. this object is called a 'query' because it replaces a query string. 

a common, simple route with a query might look like this:
```
#/store/product/{"id":"xyz"}
```
the router will parse this address, and split it into two parts. the 'slashed' part of the hash will produce a `route` object, and the 'json' part of the hash will produce a `query` object. both of these objects are set to the state tree at  `/core/router/route` and `/core/router/query` respectively.

for example the address above would produce a `query` object that looks like this:
```json
{"id":"xyz"}
```
and a `route` that looks loke this:
```json
[
  {
    "name": "store",
    "type": "Store",
    "children": [
          {
        "name": "product",
        "type": "Product",
        "children": []
      }
    ]
  }
]
```
the `core.router.render()` method will transform this object to a tree of react elements ready to be rendered. every level in this object will have a 'type' property which is a name of a component in `core.components`.

it is worth mentioning that in more complex situations the query object will obey immutability rules during state transition, so that you can tell what actualy changed in the query and what didn't.
