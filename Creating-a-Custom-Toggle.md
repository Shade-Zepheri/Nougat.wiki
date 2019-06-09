Nougat loads its toggles from bundles store in `/Library/Nougat/Toggles/`. Creating your own custom toggle is a simple and straightforward process.
***
# Overview
1. Clone the repo to wherever. 
2. Go into `NougatServices` and run `make` and then go into `NougatUI` and run `make` as well. This builds the required frameworks for custom toggles and automatically places them in `$THEOS/lib` 
3. Create a Theos bundle that is similar to this example.
***
Makefile
```
BUNDLE_NAME = BatterySaverToggle
BatterySaverToggle_BUNDLE_NAME = com.shade.nougat.BatterySaverToggle
BatterySaverToggle_BUNDLE_EXTENSION = bundle
BatterySaverToggle_FILES = $(wildcard *.m)
BatterySaverToggle_FRAMEWORKS = Foundation UIKit CoreGraphics CoreImage QuartzCore
BatterySaverToggle_EXTRA_FRAMEWORKS = NougatUI
BatterySaverToggle_INSTALL_PATH = /Library/Nougat/Toggles/
```
Toggle.h
```
#import <NougatUI/NougatUI.h>

@interface NUABatterySaverToggle : NUAFlipswitchToggle

@end
```
Toggle.m
```
#import "NUABatterySaverToggle.h"
#import <UIKit/UIImage+Private.h>

@implementation NUABatterySaverToggle

#pragma mark - Init

- (instancetype)init {
    return [super initWithSwitchIdentifier:@"com.a3tweaks.switch.low-power"];
}

#pragma mark - Toggle

- (NSString *)displayName {
    return @"Battery Saver";
}

- (NSURL *)settingsURL {
    return [NSURL URLWithString:@"prefs:root=BATTERY_USAGE"];
}

- (UIImage *)icon {
    NSBundle *bundle = [NSBundle bundleForClass:[self class]];
    return [UIImage imageNamed:@"Off" inBundle:bundle];
}

- (UIImage *)selectedIcon {
    NSBundle *bundle = [NSBundle bundleForClass:[self class]];
    NSString *imageName = [NSString stringWithFormat:@"On-%@", self.usingDark ? @"Dark" : @"Light"];
    return [UIImage imageNamed:imageName inBundle:bundle];
}

@end
```
Info.plist
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>CFBundleDevelopmentRegion</key>
	<string>English</string>
	<key>CFBundleExecutable</key>
	<string>BatterySaverToggle</string>
	<key>CFBundleIdentifier</key>
	<string>com.shade.nougat.BatterySaverToggle</string>
	<key>CFBundleDisplayName</key>
	<string>Battery Saver</string>
	<key>CFBundleInfoDictionaryVersion</key>
	<string>6.0</string>
	<key>CFBundlePackageType</key>
	<string>BNDL</string>
	<key>CFBundleShortVersionString</key>
	<string>1.0</string>
	<key>CFBundleSignature</key>
	<string>????</string>
	<key>CFBundleVersion</key>
	<string>1</string>
	<key>MinimumOSVersion</key>
	<string>9.0</string>
	<key>UIDeviceFamily</key>
	<array>
		<integer>1</integer>
		<integer>2</integer>
	</array>
	<key>NSPrincipalClass</key>
	<string>NUABatterySaverToggle</string>
	<key>CFBundleSupportedPlatforms</key>
	<array>
		<string>iPhoneOS</string>
	</array>
</dict>
</plist>
```

***
## Toggle class

If you noticed, all toggles are subclasses of the `NUAFlipswitchToggle` superclass, which uses Flipswitch to manage toggling system features.
A few of the customizations are showcased, and here is the full list of customizations you can provide to your toggle:
* `- (instancetype)initWithSwitchIdentifier:(NSString *)identifier;`
The initialize allows you to provide the Flipswitch identifier for which to toggle. When creating your switch, 
please call `[super initWithSwitchIdentifier:IDENTIFIER]` to properly create your toggle.

Initialization: You must initialize your toggle view via the `init` initializer as that is the only one called on load. As stated above, if your tweak doesn't require any special accommodations, you can simply just return the `super` call.

* `@property (strong, readonly, nonatomic) NSURL *settingsURL;`
If provided a URL, long pressing the toggle will launch said URL, useful for linking to more extensive options. Override this.
* `@property (copy, readonly, nonatomic) NSString *displayName;`
This is the text that the toggle will display when fully laid out. To maintain consistency amongst all toggles, please start each word off with a capital letter. Override this.
* `@property (strong, readonly, nonatomic) UIImage *icon;`
This is the icon the toggle displays when it is in the "Off" state. To remain consistent with Material UI guidelines and built in toggles, have the icon color be of hex color `#9E9E9E`. The toggle should be `56x56` for **@2x** and `84x84` for **@3x**. Override this.
* `@property (strong, readonly, nonatomic) UIImage *selectedIcon;`
This is the icon the toggle displays when it is in the "On" state. Since Nougat has a dark and light mode, please provide pure black and pure white icons and return the proper one based on the dark mode state. How to get whether Nougat is in dark or light mode will be presented later. The toggle should be `56x56` for **@2x** and `84x84` for **@3x**. Override this.

Nougat also provides a few helper methods and extra customization to complete your toggle:
* `@property (strong, readonly, nonatomic) UILabel *toggleLabel;`
This provides you a reference to the toggle label incase your toggle changes state that should be reflected in the label. **Do not override**.
* `@property (getter=isUsingDark, readonly, nonatomic) BOOL usingDark;`
This provides whether Nougat is in dark mode. As mentioned above, use this method to return the proper icon and to tailor your toggle further if needed. **Also do not override**

***
## Info.plist
The `Info.plist` provides Nougat additional information about your toggle, such as a unique identifier and they display name used in the Nougat settings panel. An example plist is given above, here are the keys you must override:
* `<key>CFBundleExecutable</key><string>YOUREPLACE</string>`
A semi-unique name for your binary. Please be consistent with your naming.
* `<key>CFBundleIdentifier</key><string>com.WHATEVER.nougat.YOURTOGGLENAME</string>`
The unique identifier for your toggle. Please use reverse domain name notation.
* `<key>CFBundleDisplayName</key><string>Battery Saver</string>`
The display name for your toggle in the Nougat settings panel.
* `<key>NSPrincipalClass</key><string>NUABatterySaverToggle</string>`
The name of your toggle class. Important to provide because Nougat uses this to fetch the toggle class to initialize.

***
## Final Notes
Once you have done the above, you can build your project and if you followed the Makefile provided, it should automatically placed in `/Library/Nougat/Toggles/` and you can go into the preference panel to enable.

### File Tree
The Toggle layout project should look like the following:
```
TOGGLE
|-- Resources
    |-- Info.plist
    |-- Off.png
    |-- On-Dark.png
    |-- On-Light.png
    |-- SettingsIcon@2x.png
    |-- SettingsIcon@3x.png
|-- Makefile
|-- TOGGLECLASSNAME.h
|-- TOGGLECLASSNAME.m
```
One final thing to include is the icon to be shown for the toggle in settings. It should be `58x58` for **@2x** and `87x87` for **@3x**.