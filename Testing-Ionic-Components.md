## Firing events
Always strive to use the methods provided by the `userEvent` package. Only trigger the element directly e.g. `element.click ()` or `element.change(...)` as a last resort when other methods don't work.
### IonButton
You can fire a click event on an `IonButton` in the following ways
```jsx
loginButton.click();

fireEvent.click(loginButton);

userEvent.click(loginButton);

loginButton.dispatchEvent(
  new MouseEvent("click", {
    bubbles: true,
    cancelable: true,
    button: 0,
  })
);
```