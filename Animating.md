<img src='https://raw.githubusercontent.com/marketplacer/Dodo/master/Graphics/Paintings/dodo_reunion-Rothschild_original.jpg' alt='Drawing of White Dodo byFrederick William Frohawk' width='314'>

*Drawing of White Dodo by Frederick William Frohawk, 1907. Source: [Wikipedia](http://en.m.wikipedia.org/wiki/File:Dodo_reunion-Rothschild_original.jpg).*

One can customize both hide and show animation for the notification bar before it is shown.
You can either use one of the animation presets or provide your own animation closure.

## Using animation presets

There are animation presets defined in `DodoAnimations` enum.

```Swift
// Use existing animations
view.dodo.style.bar.animationShow = DodoAnimations.rotate.show
view.dodo.style.bar.animationHide = DodoAnimations.slideRight.hide
```

```Swift
// Turn off animation
view.dodo.style.bar.animationShow = DodoAnimations.noAnimation.show
view.dodo.style.bar.animationHide = DodoAnimations.noAnimation.hide
```

```Swift
// Customize duration of the animation
view.dodo.style.bar.animationShowDuration = 0.5
view.dodo.style.bar.animationHideDuration = 1
```

## Provide a custom animation closure

You can use your own code for animating the bar view. If you do so make sure you call the `onCompleted` parameter.

```Swift
view.dodo.style.bar.animationShow = { view, duration, locationTop, onCompleted in
  let actualDuration = duration ?? 0.5
  view.alpha = 0

  UIView.animate(withDuration: actualDuration,
    animations: {
      view.alpha = 1
    },
    completion: { finished in
      onCompleted()
    }
  )
}
```