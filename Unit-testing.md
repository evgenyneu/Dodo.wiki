Dodo has a built-in `DodoMock` that will help you verify verifying the messages that were shown in your app in unit test.

## Usage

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