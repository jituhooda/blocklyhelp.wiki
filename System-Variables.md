# System Vars


# Blocks

## CurrentUserBlock

![CurrentUserBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/CurrentUserBlock.png?raw=true)

**DEPRECATED, use [CurrentUserOptionsBlock](https://github.com/jituhooda/blocklyhelp/wiki/System-Variables#currentuseroptionsblock) instead.**

Returns the current user's name, or username if no name is given.

## projectIdBlock

![projectIdBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/projectIdBlock.png?raw=true)

Returns the selected project ID.

## SwitchApplicationBlock

![SwitchApplicationBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/SwitchApplicationBlock.png?raw=true)

Shows a confirmation menu with the message in the input field.

If the user clicks accept, switches the current application to the selected application.

## CurrentUserOptionsBlock

![CurrentUserOptionsBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/CurrentUserOptionsBlock.png?raw=true)

Returns the value of the selected user option.

Options
* FirstName
* LastName
* FullName
* AuthToken
* UserName
* Address
* Email
* Phone
* Company
* Role
* Groups
* GroupUsers
* UserID
* AF fields (additional values that don't necessarily correspond to any of the other options)
  * AF1
  * AF2
  * AF3
  * AF4
  * AF5
  * AF6

## EnvironmentBlock

![EnvironmentBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/EnvironmentBlock.png?raw=true)

Returns true if the selected environment matches the device.

Environment options
* Web
* IOS
* Android
* IOS/Android
* Developer
  * For Emachine developers
* Portrait
  * Returns true if the screen height is greater than the width (portrait mode)
* Landscape
  * Returns true if the screen width is greater than the height (landscape mode)

## CurrentUserMemberOfBlock

![CurrentUserMemberOfBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/CurrentUserMemberOfBlock.png?raw=true)

Returns true if the user is a member of the input group

## RedirectURLParamBlock

![RedirectURLParamBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/RedirectURLParamBlock.png?raw=true)

If the Emachine app was opened through a redirect URL, get the value of the selected parameter if it is present in the URL, otherwise returns an empty string.

## ApplicationStateSetBlock

![ApplicationStateSetBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/ApplicationStateSetBlock.png?raw=true)

Sets the value of a variable that persists on the device, even after the application is closed.

## ApplicationStateGetBlock

Gets the value of a variable that was set through the [ApplicationStateGetBlock](https://github.com/jituhooda/blocklyhelp/wiki/System-Variables#applicationstategetblock).

![ApplicationStateGetBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/ApplicationStateGetBlock.png?raw=true)

## AppVariableGetBlock

![AppVariableGetBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/AppVariableGetBlock.png?raw=true)

Returns the value of an AppVariable.

## AppVariableSetBlock

![AppVariableSetBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/AppVariableSetBlock.png?raw=true)

Sets the value of an AppVariable. AppVariable properties will update all visual UI elements that are set to use that AppVariable.

## GetGroupNameBlock

![GetGroupNameBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/GetGroupNameBlock.png?raw=true)

Returns the name of the selected group.

## GetGroupUsersBlock

![GetGroupUsersBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/GetGroupUsersBlock.png?raw=true)

Returns a list of strings. Each string is the name of a user in the selected group.

## qrCodeBlock

![qrCodeBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/qrCodeBlock.png?raw=true)

Returns the text value of the selected QR code.

## OCRTextBlock

![OCR Text Block](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/OCRTextBlock.png?raw=true)

Returns the text of an OCR box. The other options will return the text of nearby OCR boxes based on the selected direction relative to the last selected OCR box.

## CurrentUserMemberOfBlock

![CurrentUserMemberOfBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/SystemVarsBlocks/CurrentUserMemberOfBlock.png?raw=true)

Returns true if the user is part of the given Instant AR group, returns false otherwise.