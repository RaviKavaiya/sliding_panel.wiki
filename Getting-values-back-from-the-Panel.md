### SlidingPanelResult

`SlidingPanelResult` is a class, that extends `Notification`.

This class can be used in `NotificationListener` in order to receive notifications (values) sent from the panel.

This class contains only one property : `dynamic result`, that contains the value sent from panel by calling `PanelController.sendValue` or `PanelController.popWithResult` methods.

> Below is the sample code that shows how this can be achieved. (an example is already included in [example](https://github.com/RaviKavaiya/sliding_panel/tree/master/example) directory.)

```dart
NotificationListener<SlidingPanelResult>(
  onNotification: (x) {
    // do something with 'x'
    return false;
  },
  child: SlidingPanel(
    // your panel here...
  ),
),
```

As the `result` is `dynamic` (available in `sendValue` and `popWithResult`) you can pass *`any`* valid dart object. This allows you to send your own Class objects back from the panel, too!

***

### `throwResult()` and `popWithThrowResult()`

You can also pass a callback called `onReceiveResult` to the panel.
`throwResult()` behaves same as `sendResult()`. But, instead of calling `Notification`, it notifies the thrown value through `onReceiveResult` callback.

***

### `showModalSlidingPanel()`

Now, you can use `SlidingPanel` like `showModalBottomSheet()`. Just call this function, then wait for `Navigator.of(context).pop(<something>);` !!!

