### Prerequisites

We assume that you:

1. Have already integrated the Application Insights SDK into your iOS application. 
2. Know how to upload the symbols of your application to Application Insights.
3. Posess very basic knowledge about how to modify/add Objective-C code.

### The -generateTestCrash Method

The Application Insights SDK provides a method `-generateTestCrash` that will, you guessed it, make your app crash.

In the following, we will add a button to your app that, when pressed, will call that method and therefore make the app crash.

Determine where you want that button to show up in your application. We'll use a simple iOS example application that does nothing but show the button. In your application, you might want the button to show up elsewhere. In that case, locate the `.xib` or `.storyboard` file you'd like to add the button to. You can also generate the button programatically, but we're going to assume you're using Interface Builder.

### Add Button

Drag a button from the object library into your view (if you don't see the object library, first show the utilities pane on the right in Interface Builder, then click the small cube icon at the bottom).

![TestCrash1.png](http://support.hockeyapp.net/help/assets/05147537b7ab7e8ca292724fba2653d381e30353/TestCrash1_normal.png)

### Add Button Action

Select the button by left-clicking it. Then right-click the button, which brings up a dark sheet. 

 * On iOS, locate the row that says `Touch Up Inside`.
 * On Mac OS X, you want the `selector` row.
 
Click-and-hold the small circle on the right of the row that you located, and drag a connection into the implementation (`.m`) file of the class that is the owner of the view (if you don't see a split-window with code on the right, press `⌘⌥↩` and make sure the split view shows the right file).

![TestCrash2.png](http://support.hockeyapp.net/help/assets/354f5bec4f251247f91fc768f85c6164bd7a5d09/TestCrash2_normal.png)

### Name Method

Once dragging ends, Xcode will show a small window asking you to name the method you'd like to add. Give this method a name such as `handleCrashButtonTap` and press the `Connect` button.

![TestCrash3.png](http://support.hockeyapp.net/help/assets/d117d37b813256c79a8f90e23851240d26fe114d/TestCrash3_normal.png)

### Use -generateTestCrash Method

Make the method that Xcode just created for you call the `-generateTestCrash` method from the Application Insights SDK. Make sure that the file that makes the method call imports the Application Insights SDK by adding the necessary `#import` statement to the top of the file:

```
#import <ApplicationInsights/ApplicationInsights.h>
```

The method you added should look something like this:

```
- (IBAction)handleCrashButtonTap:(id)sender {
    [[[MSAIApplicationInsights sharedInstance] crashManager] generateTestCrash];
}
```

### Run and Crash Application

Save your files and run the application. Click or tap the button that you just added. Your application should crash, and it should look something like in the screenshot.

![TestCrash4.png](http://support.hockeyapp.net/help/assets/bd5ab3719fee4ad6d2d37d7de40953b453de1699/TestCrash4_normal.png)

### Examine Crash on Application Insights

Note that you will not see this crash in the HockeyApp website yet. For that to happen, you must:

1. Create a build of your application (that includes the 'Crash' button) and upload the symbols to Application Insights
2. Run the application on a device or in the simulator, but **not** from within Xcode. If you run it from within Xcode, the debugger will be attached, which will inhibit sending of crash reports (otherwise you'd get a crash report every time you case a crash during development).
3. Run the application again to give it the opportunity to send the crash report.

Once you did that, go to Application Insights and you should see the crash for your application.

### Important Notes

* If you're working with an iOS application, make sure it's not run in an App Store environment, or the method will **not** cause the application to crash as a fail-safe mode in case you leave it in by accident.

* Make sure not to let the app crash in `applicationDidFinishLaunching` or any other startup method! If you do, the app will crash before the SDK can process it. Note that our SDK **does** provide support for handling crashes that happen early on during startup.