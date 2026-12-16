# Dicee · Two independent dice

The app picks two die faces on launch and whenever the user taps Roll or shakes the device. Each face has its own random draw, so doubles are possible.

## What does a repeat mean?

Imagine rolling a three and a three. A second roll could legally return the same pair. A visual comparison alone cannot tell whether a new roll took place. The relevant observation is whether both draws occurred and each image view received the corresponding face.

For a deterministic UI test, supply the pairs (1, 6), (6, 1) and (3, 3). Swapping the first two makes an outlet mix-up visible. The final pair checks that equal faces are allowed. These are proposed test inputs.

## Implementation

Open [the Xcode project](Dicee.xcodeproj). Trace the button and image outlets in [Main.storyboard](Dicee/Base.lproj/Main.storyboard) to [updateDiceImages](Dicee/ViewController.swift). The asset catalog uses one-based face names.

Launch on a compatible simulator. Confirm two faces appear, tap Roll and then simulate a shake. Only a completed shake should trigger the motion path. Identical consecutive rolls are valid.

## Local check

```sh
swiftc -frontend -parse Dicee/*.swift
```

## Verification and limits

The Swift sources parse and the six numbered die image sets are present. Rolling behavior on a device and statistical fairness were not measured.
