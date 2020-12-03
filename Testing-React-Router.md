Oftentimes you may wish to test that your application is routing appropriately. This section lays out the different scenarios related to testing routing.

## Important Note
Do not use Router components provided by Ionic such as `IonReactRouter` even though it is used in your application code. 
For some reason your components do not show up on JSDOM when you use `IonReactRouter`.
Use the Router components provided by `react-router` instead, e.g. `Router`, `MemoryRouter`, `BrowserRouter`.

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
## Useful Links
https://testing-library.com/docs/example-react-router/
https://github.com/ReactTraining/history/blob/v4/docs/GettingStarted.md