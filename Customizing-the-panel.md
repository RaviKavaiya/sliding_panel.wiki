## Change the look and feel of the panel by using parameters

#### To see how these parameters actually work, check out the [example](https://github.com/RaviKavaiya/sliding_panel/tree/master/example)

#### For basic parameters, please see the [API Reference](https://github.com/RaviKavaiya/sliding_panel/wiki/API-Reference#slidingpanel-parameters)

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

#### `PanelContent`

The content to be displayed in the panel.

Property | Description
-------- | -----------
`Widget panelContent` | The widget that is shown as the panel content. When `collapsed`, content till `collapsedWidget` is shown. If `collapsedWidget` is provided, that will be shown over this and will crossfade when sliding.
`Widget bodyContent` | The widget that will be shown underneath the panel. Fitted to screen. This is not mandatory to provide. e.g., if you are `nesting` the SlidingPanel.
`PanelCollapsedWidget collapsedWidget` | The widget that is displayed over `panelContent` when collapsed. Crossfades when sliding.

<br>

#### `PanelSize`

Provide different height of the panel according to panel's current state. None of these should be `null`.

Property | Description
-------- | -----------
`double closedHeight` | Initial height of the panel. Panel is shown upto this when opened. *Default : 0.0*
`double collapsedHeight` | Minimum height of the panel. Panel is shown upto this when collapsed. *Default : 100.0*
`double expandedHeight` | Maximum height of the panel. Panel is shown upto this when expanded. *Default : 300.0*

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
