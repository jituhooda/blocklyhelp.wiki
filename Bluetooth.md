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



## ConnectToDeviceBlock
## SendDataBlock
## ReadCharacteristicByNameBlock
## ReadCharacteristicByUUIDBlock
## GetCharacteristicUUIDsBlock