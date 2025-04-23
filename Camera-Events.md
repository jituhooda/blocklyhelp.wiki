# Camera Events


# Blocks

## ARTracking

Executes the inner block sequence when an augmented reality (AR) markers or objects using the camera in AR mode.

## QROrBarCodeEvent

Executes the inner block sequence when a QR or barcode is detected.

## StartARTracking

Starts AR marker tracking using the camera feed.

## StopARTracking

Stops ongoing AR tracking.

## StartQRTracking

Starts scanning for QR codes in the camera view.

## HighlightOCRBlock

Highlights a specific block of recognized text (via OCR) on the camera feed.

## HighlightOCRGenericBlock

TODO

## OCRGetListBlock

TODO

## OCRGetDictionaryBlock

TODO

## OCRScanBlock

Executes the inner block sequence when OCR successfully scans for text.

## OCRTextClickBlock

Executes the inner block sequence when the user clicks on an OCR rectangle.

## StartOCRScanBlock

Starts OCR scanning.

## StopOCRScanBlock

Stops OCR scanning.

## qrCodeBlock

**NOT IMPLEMENTED**

## OCRTextBlock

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

Takes as input an image URL, downloads it, then displays the image and scans it for OCR results.

## GenerateQrBarCodeBlock

Returns a texture of a QR/Bar code generated from the input text.

Options
* QR code
* Bar code

## GetScannedQrBarCodeBlock

Returns the text value of the last QR/Bar code scanned.

Options
* QR code
* Bar code

## StartSpinnerBlock

Displays the Spinner.

## StopSpinnerBlock

Hides the Spinner.