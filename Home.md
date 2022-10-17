# Tutorial

![Tutorial1](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/113b6767197d366ce44ef29031c397a5.png)

Create a WidgetNavigation with the target PanelWidget.

![Tutorial2](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/2c9059b6c87ed17b11494f4064e40666.png)

Navigation with Tick.

That's all! So easy!

## Installation
![ProjectSettings](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/e05050ad62c88de1e50c6929f3651d92.png)

Open ProjectSettings and add some settings.

![PlayerInputClass](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/2422e2f482e8c4ce88f52dedfbe63e0b.png)

Change DefaultPlayerInputClass/DefaultInputComponentClass to use EnhancedInput. PlayerInput requires an implementation of IEWN_Interface_PlayerInputExtension. If your project has its own class, implement interface.

![LocalPlayerClass](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/b66d56a9a20bc8dec16a6d7fe00ce96c.png)

LocalPlayer also requires an implementation of IEWN_Interface_LocalPlayerExtension.

![WidgetInputConfig](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/834c61a12311753d877323508c8d64b5.png)

Specify the key mappings and event triggers for input, which can be overridden for each WidgetNavigation, but the defaults are used here. We also assume that you will be using a different DataAsset in your project. For example, disabling WASD for cursor movement.

## Details of Features
- [WidgetNavigation](WidgetNavigation)
- [WidgetNavigationConnector](WidgetNavigationConnector)
- [WidgetInputConfig](WidgetInputConfig)

## Example Project
[EnhancedWidgetNavigationProject](https://github.com/koorinonaka/EnhancedWidgetNavigationProject)