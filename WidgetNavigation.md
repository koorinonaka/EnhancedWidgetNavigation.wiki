WidgetNavigation provides navigation for a single PanelWidget.

## Using with PanelWidget
![NewObject](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetNavigation/64ccc56d16a0f73a0ec8a649d76f42a2.png)

For NewObject of WidgetNavigation, it is necessary to specify a PanelWidget for Outer.

GridPanel/UniformGridPanel/HorizontalBox/VerticalBox navigation is now supported.

### Reset Navigation
![ResetNavigation](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetNavigation/10984268d60b3fb96ea65db7fdf4192c.png)

Initializes the focus state of PanelWidget's child widgets.

Note that the widget state will not be initialized without calling this.

## Navigation Options
![NavigationOptions](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetNavigation/90a99711e2be1ec7c55c1b4d61104a12.png)

Several options can be added to WidgetNavigation.

### Loop Navigation
Navigation that loops horizontally and vertically.

### Distance-Based Navigation
Navigation by distance based on each cell. The configuration is simple.

Used for navigation in a GridPanel that is not uniformly sized and lined up.

### Wrap Lines
Whether to wrap navigation on line breaks such as grid panels.

For example, if you move from the right edge further to the right, instead of moving to the left edge, move one line down to the left edge.

### Mouse Enabled
Stops navigation by mouse hover events.

### Independent Navigation
In WidgetNavigationConnector, whether to disable navigation when attempting to move key focus at the edge.

Use when you want to have a single cursor for two or more navigations, but do not want it to move to the next navigation.

## Navigation Events
![NavigationEvents](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetNavigation/733bfd2f200387ab41cba3ee66119fa6.png)

|EventName||
|----|----|
|FocusUpdatedDelegate|Event when the cursor is moved.<br>Navigation ... WidgetNavigation object.<br>Old/NewIndex ... widget index in PanelWidget.<br>bFromOperation ... whether navigation by input.|
|FocusAcceptedDelegate|Event at AcceptKey input.<br>Navigation ... WidgetNavigation object.<br>Index ... widget index in PanelWidget.|

## Interaction with NavigationButton
NavigationButton receives events performed by navigation.

Focus and Accept events (e.g., animation playback) can be implemented by overriding the functions of IEWN_Interface_WidgetNavigationChild.

### Is/SetNavigationFocusable
Whether focus can be received or not; if false, it is ignored.

### Is/SetNavigationAcceptable
Whether it is possible to trigger the Accept event when the focus is on itself.

|EventName||
|----|----|
|On Navigation Focused|Triggered when the cursor moves over itself.|
|On Navigation Accepted|Triggered when the focus is on itself and an accept occurs.|

## InputMappingContext Customization
![InputMappingContext](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetNavigation/f5fae727e203fe0726268e087ccd7095.png)

You can override the [WidgetInputConfig](WidgetInputConfig) setting in ProjectSettings.

## Other BlueprintCallable Functions

### GetChildAt
Get the widget at the specified index from PanelWidget.

### GetFocusIndex/SetFocusIndex
Get/Update the focus index.
