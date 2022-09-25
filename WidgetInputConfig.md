# WidgetInputConfig

Set up key mappings and event triggers for input.

![WidgetInputConfig](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetInputConfig/56659ac9ee81df76a7a5e7ba1b382c16.png)

## Key Events

WidgetInput gets the key event of EEWN_WidgetInputType.

|EventName||
|----|----|
|Up/Down/Left/Right|vertical and horizontal movement.|
|Prev/Next|forward and backward movement.|
|Accept|accept/yes/OK|
|Back|back/no/cancel|

## Key Mappings And Triggers

WidgetInput can register multiple keys. It is also possible to specify a triggers implemented in EnhancedInput or your own triggers extended in your project.

### Pressed And Pulse
![CreateDataAsset](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetInputConfig/2022-09-26_01-21-34_AdobeExpress.gif)

EWN has created its own trigger. This trigger moves the cursor at high speed while a key is pressed.
1. Triggered when a key is pressed.
2. Triggered after the first delay.
3. It then continues to be triggered by another delay.

### IA_KeyboardShift
Shift+Tab/Tab is used for general Prev/Next operations. Added AI_KeyboardShift for this Shift+Tab. ChordedAction trigger can be used to determine simultaneous presses.

## WidgetInputConfig Extension
![CreateDataAsset](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetInputConfig/21d28b44c4d29a26a60cd61b9a127b3d.png)

Create a DataAsset that inherits from EWN_WidgetInputConfig and set it to WidgetInputConfigName in ProjectSettings.
