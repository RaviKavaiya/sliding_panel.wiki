## PanelState

PanelState is an `enum` denoting the current state of the panel. One of the following:

Value | Meaning
----- | -------
`closed` | The panel is fully closed.
`collapsed` | The panel is collapsed, if this is not a Two-state panel.
`expanded` | The panel is fully expanded.
`animating` | The panel is currently animating in some position. After this, panel would either be closed, collapsed or expanded.
`indefinite` | This is the case when panel is being manually swiped (moved) by the user.

<br>

## PanelController

A `class` that can be used to manage the panel's states by one of these methods:

Method | Use
------ | ---
`controlling` | A flag that indicates whether this controller is actively controlling a `SlidingPanel`.
`close()` | Close the panel. (Animates to closedHeight).
`collapse()` | Bring panel to the Collapsed state, if this is not a Two-state panel. (Animates to collapsedHeight).
`expand()` | Bring panel to the Expanded state. (Animates to expandedHeight).
`setPanelPosition(double value)` | Set panel position WITHOUT animation. `value` must be between 0.0 and 2.0
`setAnimatedPanelPosition(double value)` | Set panel position WITH animation. `value` must be between 0.0 and 2.0
`currentPosition` | Get current position of the panel. Returns between `closedHeight` and `expandedHeight`. This is equivalent to previous version's `getCurrentPanelPosition()`
`percentPosition(min, max)` | Get Panel's current position as percentage between 0.0 and 1.0, given minimum and maximum positions.
`getPercentToPanelPosition(percent)` | Get Panel's height between `closedHeight` and `expandedHeight`, given specific `percent` between 0.0 and 1.0.
`currentState` | Returns the current state of the panel. This is equivalent to previous version's `getCurrentPanelState()`
`sendResult({dynamic result})` | Triggers a `Notification` with given result, without changing panel state. `result` must be non-null.
`popWithResult({dynamic result})` | Closes this panel and triggers a `Notification` with given result. `result` must be non-null.
`sizeData` | Get the `PanelSize` parameters of the current panel. The values you get from this object are always up-to-date.
`scrollData` | Contains `ScrollController` used by the panel and also contains some useful properties to use that controller.

<br>

## PanelSizeData

This class gives you the `PanelSize` parameters of the current panel. This may seem to be unusual, since these parameters are to be provided by the user, but these parameters also get changed while applying `PanelAutoSizing`...

You may have some specific task to do, which relies upon the updated `PanelSize` data, due to auto resizing applied, so this class comes handy. The values you get from this object are always up-to-date.

Parameter | Description
--------- | -----------
`closedHeight` | Get the latest `closedHeight` of this panel.
`collapsedHeight` | Get the latest `collapsedHeight` of this panel.
`expandedHeight` | Get the latest `expandedHeight` of this panel.
`totalHeight` | Get total height (in pixels), the panel is allowed to take in the screen. It is allocated whenever panel is updated. (i.e., build method called.).

<br>

## PanelScrollData

Contains `ScrollController` used by the panel and also contains some useful properties to use that controller.

NOTE: A beta feature. Although simple, this is tested roughly. Some features may not work in all cases. Feedback needed.

Parameter | Description
--------- | -----------
`scrollController` | Get the `ScrollController` used by the `SlidingPanel`. This is exactly the same controller used in the `PanelContent` (You also get its reference when you build the panel).
`atStart` | Whether the scrollable content is at its starting position.
`atEnd` | Whether the scrollable content is at its starting position (i.e., scrolled to end).
`inBetween` | Whether the scrollable content's position is between starting and ending position.

<br>

## SlidingPanel parameters

This `class` accepts different kinds of parameters:

Common parameters:

Parameter | Description
--------- | -----------
`bool renderPanelBackground` | To render default background behind the panel.
`bool snapPanel` | Apply snapping effect to panel while opening / closing.
`bool isDraggable` | Whether this panel is draggable by user.
`double parallaxSlideAmount` | Specify the amount of `bodyContent` to slide up when panel slides.
`Duration duration` | Provide duration for the overall sliding time.
`Curve curve` | The curve to be used in animations.
`bool isTwoStatePanel` | Whether this panel will work as modal bottom sheet (i.e., just close and expand, no collapsing).

Below are the `callbacks` that are called automatically when state of the panel is mutated:

Callback | Description
-------- | -----------
`onPanelSlide` | Called whenever the panel is slided.
`onPanelExpanded` | Called whenever the panel is fully expanded.
`onPanelCollapsed` | Called whenever the panel is collapsed.
`onPanelClosed` | Called whenever the panel is closed.

These are some custom `class` objects, which again accept some parameters. This adds easiness in customizing the panel, having many options kept in categories:

Object | Description
------ | -----------
`InitialPanelState` | This decides the initial state of the panel (when created).
`PanelContent` | The content to be displayed in the panel.
`PanelSize` | Provide different height of the panel according to panel's current state.
`PanelMaxWidth` | Specify maximum width of the panel. Used to specify `BoxConstraints` in `Container`.
`PanelDecoration` | The decoration to be applied on the PanelContent.
`BackdropConfig` | Various configurations related to making panel look and act like a backdrop widget.
`PanelController` | Control this panel using a controller.
`PanelAutoSizing` | If provided, the panel's height will be automatically calculated based on the content.

#### Description of all these Objects can be found in [[Customizing the panel]]
