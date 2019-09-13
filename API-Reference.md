## PanelState

PanelState is an `enum` denoting the current state of the panel. One of the following:

Value | Meaning
----- | -------
`closed` | The panel is fully closed.
`collapsed` | The panel is collapsed, if this is not a Two-state panel.
`expanded` | The panel is fully expanded.
`animating` | The panel is currently animating in some position. After this, panel would either be closed, collapsed or expanded.

<br>

## PanelController

A `class` that can be used to manage the panel's states by one of these methods:

Method | Use
------ | ---
`close()` | Close the panel. (Animates to closedHeight).
`collapse()` | Bring panel to the Collapsed state, if this is not a Two-state panel. (Animates to collapsedHeight).
`expand()` | Bring panel to the Expanded state. (Animates to expandedHeight).
`setPanelPosition(double value)` | Set panel position WITHOUT animation. `value` must be between 0.0 and 2.0
`setAnimatedPanelPosition(double value)` | Set panel position WITH animation. `value` must be between 0.0 and 2.0
`getCurrentPanelPosition()` | Get current position of the panel. Returns between 0.0 to 2.0 and 0.0 to 1.0 for Two-state panel.
`getCurrentPanelState()` | Returns the current state of the panel.
`sendResult({dynamic result})` | Triggers a `Notification` with given result, without changing panel state. `result` must be non-null.
`popWithResult({dynamic result})` | Closes this panel and triggers a `Notification` with given result. `result` must be non-null.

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
`PanelDecoration` | The decoration to be applied on the PanelContent.
`BackdropConfig` | Various configurations related to making panel look and act like a backdrop widget.
`PanelController` | Control this panel using a controller.
`PanelAutoSizing` | If provided, the panel's height will be automatically calculated based on the content.

#### Description of all these Objects can be found in [Customizing the panel](https://github.com/RaviKavaiya/sliding_panel/wiki/Customizing-the-panel)
