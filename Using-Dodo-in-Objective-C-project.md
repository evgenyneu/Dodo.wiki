This is how to show Dodo messages in Objective-C apps.

1. Add [DodoObjCBridge.swift](https://github.com/marketplacer/Dodo/blob/master/Demo/DodoObjCBridge.swift) to your project and extend it to suit your needs.
1. Import swift code in your Objective-C file: `#import "YOUR_PRODUCT_MODULE_NAME-Swift.h"`
1. Use Dodo from Objective-C code:

```ObjC
- (void)viewDidLoad {
   [super viewDidLoad];
     
   [DodoObjCBridge style: self.view];
   [DodoObjCBridge topLayoutGuide:self.topLayoutGuide inView:self.view];
   [DodoObjCBridge success: @"Hello from ObjC" inView: self.view];
}
```