<img src='https://raw.githubusercontent.com/exchangegroup/Dodo/master/Graphics/Paintings/Dodo_VOC_Gelderland_1602.jpg' alt='Compilation of the Gelderland dodo sketches from 1601 of live and recently killed dodos.' width='500'>

*Compilation of the Gelderland dodo sketches, 1601. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dodo_(VOC_Gelderland,_1602).jpg).*


## Usage

Dodo has a built-in `DodoMock` class that will help you verify the messages in unit tests.

1. Create an instance of DodoMock.
1. Set it to the `view.dodo` property of the view.
1. Run the code that you are testing.
1. Finally, verify which messages were shown in the message bar.

## Example

```Swift
// Supply mock to the view
let dodoMock = DodoMock()
view.dodo = dodoMock

// Run the code from the app
runSomeAppCode()

// Verify the message is visible
XCTAssert(dodoMock.results.visible)

// Check total number of messages shown
XCTAssertEqual(1, dodoMock.results.total)

// Verify the text of the success message
XCTAssertEqual("To be prepared is half the victory.", dodoMock.results.success[0])
```