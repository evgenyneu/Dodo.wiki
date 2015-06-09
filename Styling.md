## Bar

One can use `style.bar` property for styling the notification bar.

```
view.style.bar.locationTop = true
```

Here is the list of available styles:

* **animationHide**: Specify a function for animating the bar when it is hidden. You can also use of the predefined animation functions, for example: `DodoAnimations.Fade.hide`.
* **animationHideDuration**: Duration of hide animation. When nil it uses default duration for selected animation function.
* **animationShow**: Specify a function for animating the bar when it is shown. You can also use of the predefined animation functions, for example: `DodoAnimations.Fade.show`.
* **animationShowDuration**: Duration of show animation. When nil it uses default duration for selected animation function.
* **backgroundColor**: Background color of the bar.
* **borderColor**: Color of bar's border.
* **borderWidth**: Border width of the bar.
* **cornerRadius**: Corner radius of the bar view.
* **debugMode**: When true it highlights the view background for spotting layout issues.
* **hideAfterDelaySeconds**: Hides the bar automatically after the specified number of seconds. The bar is kept on screen indefinitely if the value is zero. Default value: 0.
* **hideOnTap**: When true the bar is hidden when user taps on it. Default value: false.
* **locationTop**: Position of the bar. When true the bar is shown on top of the screen. Default value: true.
* **marginToSuperview**: Margin between the bar edge and its superview.