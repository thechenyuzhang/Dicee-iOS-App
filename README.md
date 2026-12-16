# Dicee • Two independent dice

The app picks two die faces on launch and whenever the user taps Roll or shakes the device. Each face has its own random draw, so doubles are possible.

## How it works

Open [the Xcode project](Dicee.xcodeproj). Trace the button and image outlets in [Main.storyboard](Dicee/Base.lproj/Main.storyboard) to [updateDiceImages](Dicee/ViewController.swift). The asset catalog uses one-based face names.

Launch on a compatible simulator. Confirm two faces appear, tap Roll and then simulate a shake. Only a completed shake should trigger the motion path. Identical consecutive rolls are valid.

## Offline check

```sh
swiftc -frontend -parse Dicee/*.swift
```

## Results and limits

The Swift sources parse and the six numbered die image sets are present. Rolling behavior on a device and statistical fairness were not measured.
