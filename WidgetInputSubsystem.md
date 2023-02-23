WidgetInputSubsystem provides input device detection and key mapping changes

![WidgetInputSubsystem](https://raw.githubusercontent.com/wiki/koorinonaka/EnhancedWidgetNavigation/images/WidgetInputSubsystem/832455b849517092a402cdfccda9b959.png)

## BlueprintCallable Functions

### WasJustTriggered
Whether an InputEvent with the specified name was triggered in the current frame.

### SetInputMappingContext
### ClearInputMappingContext
Generate InputMappingContext with the specified UObject as the key. In the case of WidgetNavigation, it generates its own key.
See [WidgetInputConfig](WidgetInputConfig) for parameter details.

### GetCurrentInputMethod
Get the current InputMethod (Gamepad, Mouse, or Keyboard).

## Blueprint Events

### OnInputMethodChangedDelegate
Notified when InputMethod is changed.
