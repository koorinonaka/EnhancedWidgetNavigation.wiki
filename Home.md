# Installation
![ProjectSettings](images/e05050ad62c88de1e50c6929f3651d92.png)

Open ProjectSettings and add some settings.

![PlayerInputClass](images/2422e2f482e8c4ce88f52dedfbe63e0b.png)

Change DefaultPlayerInputClass/DefaultInputComponentClass to use EnhancedInput. PlayerInput requires an implementation of IEWN_Interface_PlayerInputExtension. If your project has its own class, implement interface.

![WidgetInputConfig](images/834c61a12311753d877323508c8d64b5.png)

Specify the key mappings and event triggers for input, which can be overridden for each WidgetNavigation, but the defaults are used here. We also assume that you will be using a different DataAsset in your project. For example, disabling WASD for cursor movement.

# Simple Navigation Tutorial
First, let's create a simple WidgetNavigation.

## NavigationButton Widget

![SampleButton](images/Tutorial/631a717171c37ca8f585bce37f476207.png)

Create ButtonWidget and add WidgetBlueprint.

![SampleButton](images/Tutorial/02b36c00dc5ca1a04c2c671ff2a0bbcb.png)

Select `EWN_NavigationButton` as the class of UserWidget.

![SampleButton](images/Tutorial/e7880f87d4cb76690a3e655501a9baf6.png)

We have created a simple button. You can create them in any layout you like.

> **Note**
> `Button` class of the engine is not supported. Note that click events cannot be obtained in this case.

![SampleWidget](images/Tutorial/4e9be86314bdc73b15fd995f0a58c501.png)

Open the Graph tab and add some events.

- Event On Navigation Focused ... Notified when it is selected by the cursor.
- Event On Navigation Accepted ... Notified when the `Accept` button is pressed.

## Navigation Widget

![SampleWidget](images/Tutorial/16462dd9d1afc64fa3a0c4603197d1c4.png)

Create a WidgetBlueprint that inherits UserWidget (or your custom class), place a PanelWidget (in this case a VerticalBox) that adds Navigation, and place the NavigationButton you just created.

![SampleWidget](images/Tutorial/7c31807c08a132c1dd32c404ee978bc8.png)

Go to the graph and add Navigation to the PanelWidget.

![SampleWidget](images/Tutorial/fa70be9be0613ed57b6b01b6eedeb167.png)

Call the WidgetNavigation.TickNavigation function on the Tick event.
Transitions when a button is pressed should be handled here; it is recommended that only animations/effects be handled in the button widget event graph (OnNavigationFocused/Accepted).

![SampleWidget](images/Tutorial/dd89b14a34b99181c7e314b1eaf9dc92.gif)

Navigation is now working.

# Details of Features
- [WidgetNavigation](WidgetNavigation)
- [WidgetNavigationConnector](WidgetNavigationConnector)
- [WidgetInputConfig](WidgetInputConfig)

# Example Project
[EnhancedWidgetNavigationProject](https://github.com/koorinonaka/EnhancedWidgetNavigationProject)
