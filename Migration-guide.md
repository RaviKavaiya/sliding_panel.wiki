#### This page only contains breaking changes, that you need to consider when coming from older versions. For newly introduced features, checkout the [**Changelog**](https://github.com/RaviKavaiya/sliding_panel/blob/master/CHANGELOG.md)

#### `[1.0.1]` Migration guide for users of `v0.5.0` and `v0.7.0`.

:point_right: To provide more stability and a bunch of cool features, there needed to have some refactoring. And guess what, it demanded some breaking changes!!!

### Changed the way how to provide the `panelContent`:

Previously, we had a `typedef`, in which, we got `BuildContext` and a `ScrollController`. Now, for `panelContent`, we JUST have to return a `List<Widget>`. To get the reference of `ScrollController`, we can always get that by using `scrollData.scrollController` from `PanelController`.

#### Example: 

##### From

```dart
SlidingPanel(
  content: PanelContent(
    panelContent: (context, scrollController) {
      return ListView(
        controller: scrollController,
        children: [
          //
        ],
      );
    },
  ),
);
```

##### To

```dart
SlidingPanel(
  content: PanelContent(
    panelContent: <Widget>[
    // your widgets here...
    ],
  ),
);
```

***

### `PanelDecoration` changes:

In `PanelDecoration` , the `backgroundColor` defaults to the app's canvas color (i.e., `Theme.of(context).canvasColor`).
Moreover, `boxShadows` is now ignored in `PanelHeaderWidget`.

***

### `snapPanel` changes:

Now, the parameter `snapPanel` is REMOVED. Instead, a new `enum` called `PanelSnapping` is introduced.

#### Example: 

##### From

```dart
SlidingPanel(
  snapPanel: true,
);
```

##### To

```dart
SlidingPanel(
  snapping: PanelSnapping.disabled,
  // OR snapping: PanelSnapping.enabled,
  // OR snapping: PanelSnapping.forced,
);
```

***
***

#### `[0.5.0]` Migration guide for users of `v0.1.0` or `v0.2.0`.

#### What happened? :thinking: 

:point_right: The package just got massive changes in version 0.5.0. But that introduced a lot of breaking changes. Apologies. Actually, in this version, the whole underlying mechanism has been changed. 

I just checked `DraggableScrollableSheet()` recently, it is a good choice, so migrated to that mechanism. It is easily manageable. The most important is, that it allowed me to put scrollable widget inside the panel content, so the panel can be dragged and scrolled simultaneously.

So, here we go...

***

### Changed the way how to provide the `panelContent`:

Previously, we provided our `Widget` directly to `panelContent` parameter. That is changed now. We now have a `typedef`, which gives you `BuildContext` and `ScrollController`, we just have to return a `Scrollable Widget` that uses the given `ScrollController`.

#### Example: 

##### From

```dart
SlidingPanel(
  content: PanelContent(
    panelContent: Container(
      //
    ),
  ),
);
```

##### To

```dart
SlidingPanel(
  content: PanelContent(
    panelContent: (context, scrollController) {
      return ListView(
        controller: scrollController,
        children: [
          //
        ],
      );
    },
  ),
);
```
***

### Changed the way how to provide the `Header`:

Previously, we provided our `Widget` directly to `headerContent` parameter. That is changed now. We now have a separate class called `PanelHeaderWidget`, because, it allows to give us `onTap` callback and `decoration` also...

#### Example: 

##### From

```dart
SlidingPanel(
  content: PanelContent(
    headerContent: Container(
      //
    ),
  ),
); 
```

##### To

```dart
SlidingPanel(
  content: PanelContent(
    headerWidget: PanelHeaderWidget(
      headerContent: Container(
        //
      ),
      onTap: () {
        //
      },
      decoration: PanelDecoration(
        //
      ),
    ),
  ),
);
```

***

### Changed the callbacks and `PanelState`:

In previous versions, we had callbacks like `onPanelExpanded`, `onPanelCollapsed` and `onPanelClosed`. But now, I have merged all of them in a single one: `onPanelStateChanged`. Why? Because `PanelState` contains total 5 states and to manage 5 callbacks, would be headache. Note that `onPanelSlide` is not affected.

The new `onPanelStateChanged` callback returns a valid `PanelState` as a parameter, so you can take some specific actions when a specific panel state is occured.

Moreover, a new `PanelState` is also introduced now, called `intermediate`. `animating` is the state when the panel is actually animating. But, the new one, `intermediate` will be the state when user is dragging the panel.

***

### `PanelSize` now accepts values in percentage only:

Previously, we could give height in pixels or percentage. But, now, the `PanelSize` accepts values `between 0.0 and 1.0` only (Percentage of screen height). Because, to make SlidingPanel responsive across different device sizes, values should be given in percentage.

***

### `PanelController` changes:

* The `setPanelPosition` and `setAnimatedPanelPosition` functions now accept value between `PanelSize.closedHeight` and `PanelSize.expandedHeight` only.

* The `getCurrentPanelPosition()` function is now renamed to `currentPosition` getter. Because, some new position related functions are also released. 

* The `getCurrentPanelState()` function is now renamed to `currentState` getter.

***
