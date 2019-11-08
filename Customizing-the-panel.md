## Change the look and feel of the panel by using parameters

#### To see how these parameters actually work, check out the [example](https://github.com/RaviKavaiya/flutter_sliding_panel/tree/master/example)

#### For basic parameters, please see the [[API Reference]]

> Below are the remaining parameters, that you can add to the `SlidingPanel` object to further customize it...

<br>

#### `InitialPanelState`

An enum deciding the initial state of the panel. **NOTE** that this value can't be changed once the panel is created.

Property | Description
-------- | -----------
`closed` | The panel is fully closed, having `closedHeight`. This is the *default*.
`collapsed` | The panel is collapsed, having `collapsedHeight`. Considered as `closed` if this is a Two-state panel.
`expanded` | The panel is fully expanded, having `expandedHeight`.

<br>

#### `PanelCollapsedWidget`

The widget that is displayed over `panelContent` when collapsed. Crossfades when sliding.

Property | Description
-------- | -----------
`Widget collapsedContent` | The content to be shown.
`bool hideInExpandedOnly` | By default, `collapsedContent` is hidden only in `expanded` mode. Set this to false, if you plan to hide `collapsedContent` in `collapsed` mode also. *Default : true*.

<br>

#### `PanelHeaderWidget`

The widget that will be shown above the panel, regardless of `PanelState` (A persistent widget).

Property | Description
-------- | -----------
`Widget headerContent` | The content to be shown.
`PanelDecoration decoration` | The decoration to be applied on the `headerContent`.
`VoidCallback onTap` | A callback that is called whenever user taps the `headerContent`.

<br>

#### `PanelFooterWidget`

The widget that will be shown below the panel, regardless of [PanelState] (A persistent widget).

Property | Description
-------- | -----------
`Widget footerContent` | The content to be shown.
`PanelDecoration decoration` | The decoration to be applied on the `footerContent`.

<br>

#### `PanelContent`

The content to be displayed in the panel.

Property | Description
-------- | -----------
`PanelHeaderWidget headerWidget` | The widget that will be shown above the panel, regardless of `PanelState` (A persistent widget). This can be used to drag the panel. (Ofcourse, other parts of the panel will also do). Generally, a 'pill' or a 'tablet' kind of header can be shown here, that hints user to scroll. If the height of this widget is not calculatable, it will NOT be shown.
`PanelFooterWidget footerWidget` | The widget that will be shown below the panel, regardless of `PanelState` (A persistent widget). This can be used to show a `ButtonBar` like widget. If the height of this widget is not calculatable, it will NOT be shown.
`PanelBodyBuilder panelContent` | The widget that is shown as the panel content. Return a valid `Widget` to be shown. Given `ScrollController` should be attached to your `Scrollable` widgets, in order to handle drag of the panel and scroll of your widget properly.
`Widget bodyContent` | The widget that will be shown underneath the panel. Fitted to screen. This is not mandatory to provide. e.g., if you are `nesting` the SlidingPanel.
`PanelCollapsedWidget collapsedWidget` | The widget that is displayed over `panelContent` when collapsed. Crossfades when sliding.

<br>

#### `PanelMaxWidth`

Specify maximum width of the panel. Used to specify `BoxConstraints` in `Container`. Default : `double.infinity`, which means as wide as allowed by screen.

Give values between 0.0 and 1.0, considered as percentage.

Property | Description
-------- | -----------
`double portrait` | Maximum width occupied by the panel when device is in `Orientation.portrait` mode.
`double landscape` | Maximum width occupied by the panel when device is in `Orientation.landscape` mode.

<br>

#### `PanelSize`

Provide different height of the panel in pixels or percentage according to panel's current state. None of these should be null. Make sure : closedHeight < collapsedHeight < expandedHeight.

Give values between 0.0 and 1.0, considered as percentage.

Property | Description
-------- | -----------
`double closedHeight` | Initial height of the panel in percentage of screen. Panel is shown upto this when closed. *Default : 0.25*
`double collapsedHeight` | Height of the panel in percentage of screen when panel is collapsed. *Default : 0.40*
`double expandedHeight` | Maximum height of the panel in percentage of screen. Panel is shown upto this when expanded. *Default : 0.85*

<br>

#### `PanelDecoration`

The decoration to be applied on the `PanelContent`.

Property | Description
-------- | -----------
`Border border` | The border to render around the panel.
`BorderRadiusGeometry borderRadius` | Provide this to round the corners of the panel.
`List<BoxShadow> boxShadows` | Provide this to show custom shadows behind panel. *Default: A mild box shadow is applied*
`Color backgroundColor` | Background color of the panel. *Default : `Colors.white`*
`EdgeInsetsGeometry padding` | Apply padding to the panel children.
`EdgeInsetsGeometry margin` | Apply margin around the panel.

<br>

#### `BackdropConfig`

Various configurations related to making `SlidingPanel` look and act like a backdrop widget. To use features, first set `enabled` to true. If enabled, a dark shadow is displayed over the `bodyContent` and various options are enabled.

Property | Description
-------- | -----------
`bool enabled` | Whether this is a Backdrop panel. *Default : false*
`bool dragFromBody` | If true, and `isDraggable` is also true, this panel can also be moved by dragging on the `bodyContent`. Otherwise, the panel can be moved by dragging the panel itself only. *Default : true*
`Color shadowColor` | Provide custom shadow color over `bodyContent`. This is applied when panel slides. *Default : `Colors.black`*
`double opacity` | Opacity of panel when panel is expanded. 0.0 : transparent ... 1.0 : opaque. *Default : 0.5*
`bool collapseOnTap` | Whether to collapse the panel by tapping the `bodyContent`, if this is not a Two-state panel. When enabled, if the panel is expanded, tapping the body collapses the panel. *Default : true*
`bool closeOnTap` | Whether to close the panel by tapping the `bodyContent`. When enabled, if the panel is collapsed, tapping the body closes the panel. To enable this `collapseOnTap` must also be enabled. *Default : true*
`bool effectInCollapsedMode` | Whether this panel applies backdrop effects even in `collapsed` mode. It means, the `dragFromBody`, `shadowColor`, `opacity` and `closeOnTap` will work even in collapsed mode. Set this to false, if you plan to have these effects only in `expanded` mode. *Default : true*
`bool draggableInClosed` | When this is set to true, the panel will be draggable, even when panel is closed.

<br>

#### `PanelAutoSizing`

If provided, the panel's height will be automatically calculated based on the content. Note that even by setting this, please don't omit the `PanelSize` parameter. If the height is not calculatable, `PanelSize` parameters will be used.

Any height is maximum to screen size. If this is used, when using a scrollable element, make sure it is shrinked.
(e.g., When using ListView, set its shrinkWrap: true, when using Column, set its mainAxisSize: MainAxisSize.min). 

Property | Description
-------- | -----------
`bool headerSizeIsClosed` | If true and `PanelContent.headerContent` is provided, set panel's `PanelSize.closedHeight` to the header's height. If `PanelSize.closedHeight` is more than header's height, NOTHING will change. *Default : true*
`bool autoSizeCollapsed` | If true, set panel's `PanelSize.collapsedHeight` to the `PanelContent.collapsedWidget`'s height. If `PanelContent.headerContent` is used, its height will also be added to this. Invalid for Two-state panels. *Default : false*
`bool autoSizeExpanded` | If true, set panel's `PanelSize.expandedHeight` to the `PanelContent.panelContent`'s height. If `PanelContent.headerContent` is used, its height will also be added to this. *Default : false*

<br>

#### `BackPressBehavior`

An enum deciding the action to be taken when user presses the back button.

Property | Description
-------- | -----------
`POP` | Just pop the route without considering the panel state. This is the default behavior.
`PERSIST` | Never pop the route no matter what the panel state is. To pop the route you need to change this yourself to another behavior. (e.g., `POP`).
`COLLAPSE_PERSIST` | If the panel's height is more than `collapsedHeight`, the panel will collapse. After collapsed, if the user taps back button again, the behavior would be `PERSIST`.
`COLLAPSE_POP` | If the panel's height is more than `collapsedHeight`, the panel will collapse. After collapsed, if the user taps back button again, the behavior would be `POP`.
`CLOSE_PERSIST` | If the panel's height is more than `closedHeight`, the panel will close. After closed, if the user taps back button again, the behavior would be `PERSIST`.
`CLOSE_POP` | If the panel's height is more than `closedHeight`, the panel will close. After closed, if the user taps back button again, the behavior would be `POP`.
`COLLAPSE_CLOSE_PERSIST` | If the panel's height is more than `collapsedHeight`, the panel will collapse. Again, if the panel's height is more than `closedHeight`, and less than or equal to `collapsedHeight`, the panel will close. After closed, if the user taps back button again, the behavior would be `PERSIST`.
`COLLAPSE_CLOSE_PERSIST` | If the panel's height is more than `collapsedHeight`, the panel will collapse. Again, if the panel's height is more than `closedHeight`, and less than or equal to `collapsedHeight`, the panel will close. After closed, if the user taps back button again, the behavior would be `POP`.

<br>

#### `PanelPoppingBehavior`

With this, you can even control the behavior of the panel, that WHAT will happen AFTER the panel is animated. If you want to pop the panel immediately after animation OR wait for the user to tap again in order to pop the panel.

Property | Description
-------- | -----------
`POP_AFTER_TAP` | When this is given, the route is NOT popped IMMEDIATELY, just the animation completes (If any). This is default.
`POP_IMMEDIATELY` | When this is given, the route is popped IMMEDIATELY, after completing the animation (If any).



