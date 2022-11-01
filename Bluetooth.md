# Bluetooth


# Blocks

## BluetoothEventBlock

BluetoothEventBlock and all blocks within it are called when the currently connected bluetooth device has a property that's updated. Currently, there is no way to retrieve the value and property that was just updated.

## BluetoothConnectEventBlock
BluetoothConnectEventBlock is called when the device is either connected or disconnected from a bluetooth device.

**Connected:**

The blocks contained in this wrapper are called when a bluetooth device is connected. The currently connected bluetooth device can be accessed by calling the **GetDeviceNameBlock** block.

**Disconnected:**

The blocks contained in this wrapper are called when the currently connected bluetooth device is disconnected.

## GetDeviceNameBlock

If a bluetooth device is currently connected, this block returns the name of the device.

If a bluetooth device is not connected, this block returns an empty string.

## ConnectToDeviceBlock

This block connects to a nearby bluetooth device by its device name for use in other bluetooth blocks.

The **Device Name** parameter is text.

## SendDataBlock

This block sends the text value in the **Value** parameter to the specified **Characteristic** of the currently connected bluetooth device.

**Value** is text.

**Characteristic** is text. **Characteristic** is the UUID of the target characteristic. If the UUID of the target characteristic is not know, consult the device's documentation.

## ReadCharacteristicByNameBlock

This block retrieves the last updated value for the target characteristic.

**Name** is the name of the target characteristic. **Name** can be either the characteristic UUID or a common name. Not all characteristics have a UUID.

Supported names can be found here. [https://btprodspecificationrefs.blob.core.windows.net/assigned-values/16-bit%20UUID%20Numbers%20Document.pdf](https://btprodspecificationrefs.blob.core.windows.net/assigned-values/16-bit%20UUID%20Numbers%20Document.pdf)

Where the UUID is under the column _Allocated UUID_ and the associated name is under the column _Allocated for_.

## ReadCharacteristicByUUIDBlock

This block retrieves the last updated value for the target characteristic by its **UUID**. If the target UUID is not known, consult the device's documentation.

## GetCharacteristicUUIDsBlock

This block returns a list of characteristic UUIDs of the target bluetooth device. For a description of what characteristics the UUIDs correspond to, consult the device's documentation.

**Device Name** is the name of the target bluetooth device.