Oftentimes you may wish to test that your application is routing appropriately. This section lays out the different scenarios related to testing routing.

## Testing URL navigation
You need access to the `history` object so `Router` would be the best choice as it takes it as a props. To create the history object you can use `createMemoryHistory` provided by the `history` package.
```javascript
it("should take user to the appropriate URL", () => {
  const history = createMemoryHistory({ initialEntries: ["/home"] });
  render(
    <Router history={history}>
      <MainRouter />
    </Router>
  );

  expect(history.location.pathname).toEqual("/home");
});
```

## Testing that the correct UI is loaded
In this case you may not need access to the history object so `MemoryRouter` would be adequate.
```javascript
it("should show user the contents of Home", () => {
  render(
    <MemoryRouter initialEntries={["/home"]}>
      <MainRouter />
    </MemoryRouter>
  );

  expect(screen.getByTestId(/home/i));
});
```

## What about window.history?
Why not just test our components as follows:
```jsx
window.history.pushState({}, "", '/');
return render(
  <AuthProvider initialAuthState={false}>
    <IonReactRouter>
      <MainRouter />
    </IonReactRouter>
  </AuthProvider>
);
...
expect(window.location.pathname).toBe('/login')
```
This works, however, you need to find a way to ensure test isolation because the same window object is used in subsequent tests. This means when you print out `window.history.length` you would see an increasing value for every test in which window.history.pushState was called.
Mocking it out the window object might be a viable strategy.

## Useful Links
https://testing-library.com/docs/example-react-router/
https://github.com/ReactTraining/history/blob/v4/docs/GettingStarted.md