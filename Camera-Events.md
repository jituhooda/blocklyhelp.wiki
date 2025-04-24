# Camera Events


# Blocks

## ARTracking

![ARTracking](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/ARTracking.png?raw=true)

Executes the inner block sequence when an augmented reality (AR) markers or objects using the camera in AR mode.

## QROrBarCodeEvent

![QROrBarCodeEvent](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/QROrBarCodeEvent.png?raw=true)

Executes the inner block sequence when a QR or barcode is detected.

## StartARTracking

![StartARTracking](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/StartARTracking.png?raw=true)

Starts AR marker tracking using the camera feed.

## StopARTracking

![StopARTracking](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/StopARTracking.png?raw=true)

Stops ongoing AR tracking.

## StartQRTracking

![StartQRTracking](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/StartQRTracking.png?raw=true)

Starts scanning for QR codes in the camera view.

## HighlightOCRBlock

![HighlightOCRBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/HighlightOCRBlock.png?raw=true)

Highlights all OCR text blocks with the specified input text.

## HighlightOCRGenericBlock

![HighlightOCRGenericBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/HighlightOCRGenericBlock.png?raw=true)

Highlights all OCR text blocks with the specified category.

Options
* Numbers
  * Highlights text with only numbers in it
* Alpha Numbers
  * Highlights text with both numbers and letters in it
* Phone Numbers
  * Highlights text that is a valid phone number
* Custom
  * Highlights text with the same logic as [HighlightOCRBlock](https://github.com/jituhooda/blocklyhelp/wiki/Camera-Events#highlightocrblock)

## OCRGetListBlock

![OCRGetListBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/OCRGetListBlock.png?raw=true)

Returns a list of OCR text in the specified direction starting from the selected OCR text block.

The selected text block matches the input text in the "OCR Text" field.

There can be multiple text blocks that are found, which is what the "occurrence" field is for. The selected occurrence will be used to select just one text block to base the return list off of.

Text options
* Text
* Numeric Numbers
* Smart Numbers
* Phone Numbers

Direction options
* Left
* Right
* Top
* Bottom
* TopLeft
* TopRight
* BottomLeft
* BottomRight
* All

Occurrence options
* \#
* \# from end
* first
* last
* all

## OCRGetDictionaryBlock

![OCRGetDictionaryBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/OCRGetDictionaryBlock.png?raw=true)

TODO

## OCRScanBlock

![OCRScanBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/OCRScanBlock.png?raw=true)

Executes the inner block sequence when OCR successfully scans for text.

## OCRTextClickBlock

![OCRTextClickBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/OCRTextClickBlock.png?raw=true)

Executes the inner block sequence when the user clicks on an OCR rectangle.

## StartOCRScanBlock

![StartOCRScanBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/StartOCRScanBlock.png?raw=true)

Starts OCR scanning.

## StopOCRScanBlock

![StopOCRScanBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/StopOCRScanBlock.png?raw=true)

Stops OCR scanning.

## qrCodeBlock

![qrCodeBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/qrCodeBlock.png?raw=true)

**NOT IMPLEMENTED**

## OCRTextBlock

![OCRTextBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/OCRTextBlock.png?raw=true)

Returns a text formed by the specified direction from the last clicked OCR word.

Direction options
* All
  * Returns all text detected by OCR, regardless of the last clicked OCR word.
* Current
  * Returns only the last clicked OCR word.
* Left
  * Returns text in a line going left from the last clicked OCR word. The order of the words is in order starting from the word.
* Right
  * Returns text in a line going right from the last clicked OCR word. The order of the words is in order starting from the word.
* Above
  * Returns text in a line going up from the last clicked OCR word. The order of the words is in order starting from the word.
* Below
  * Returns text in a line going down from the last clicked OCR word. The order of the words is in order starting from the word.

## OCRDocumentBlock

![OCRDocumentBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/OCRDocumentBlock.png?raw=true)

Takes as input an image URL, downloads it, then displays the image and scans it for OCR results.

## GenerateQrBarCodeBlock

![GenerateQrBarCodeBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/GenerateQrBarCodeBlock.png?raw=true)

Returns a texture of a QR/Bar code generated from the input text.

Options
* QR code
* Bar code

## GetScannedQrBarCodeBlock

![GetScannedQrBarCodeBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/GetScannedQrBarCodeBlock.png?raw=true)

Returns the text value of the last QR/Bar code scanned.

Options
* QR code
* Bar code

## StartSpinnerBlock

![StartSpinnerBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/StartSpinnerBlock.png?raw=true)

Displays the Spinner.

## StopSpinnerBlock

![StopSpinnerBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/Camera/StopSpinnerBlock.png?raw=true)

Hides the Spinner.