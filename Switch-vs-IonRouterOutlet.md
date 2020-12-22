In brief, `Switch` matches the first matching route, ignoring the rest, whereas the opposite is the case for `IonRouterOutlet`. `IonRouterOutlet` also demonstrates unconventional behavior when it contains `Route` or `Redirect` components that don't specify the `path` or `from` properties.

## Sandboxes
1. [Difference between `Switch` and `IonRouterOutlet`](https://codesandbox.io/s/switch-vs-ionrouteroutlet-forked-osdy7)
2. [IonRouterOutlet with multiple matching routes](https://codesandbox.io/s/ionrouteroutlet-multiple-matching-routes-3bflw)
3. [IonRouterOutlet with Redirect Component that does not specify from](https://codesandbox.io/s/ionrouteroutlet-containing-redirect-component-zced4)
4. [IonRouterOutlet with Route Component that does not specify path](https://codesandbox.io/s/ionrouteroutlet-containing-route-that-does-not-specify-path-yue9e)