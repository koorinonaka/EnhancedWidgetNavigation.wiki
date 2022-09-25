# WidgetNavigationConnector

WidgetInputConnector provides a connection between multiple WidgetNavigation.

## Usage
![NavigationConnector](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetNavigationConnector/dd4e944ff97b43594a9ec779006b213f.png)

Create a WidgetNavigationConnector.

![RegisterNavigation](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetNavigationConnector/61c375fa8ad0034d9cc4f5122cd0ebb7.png)

Then, register WidgetNavigation with WidgetNavigationConnector. Works the same as distance-based navigation! Connectors can also be nested.

## BlueprintCallable Functions

### GetActiveIndex
Get the index of the currently active WidgetNavigation.

### IsActive
Gets whether or not the specified WidgetNavigation is active.

### GetNavigationAt
Gets WidgetNavigation of the specified Index.

### GetAllNavigations
Get all WidgetNavigation.

### Register/Unregister
Register/Unregister WidgetNaviagtion.

### SetLoopNavigation
Whether to loop on the navigation edge.
