# Dicee · A roll can look exactly like the last one

I used this small UIKit app to practice keeping two images in sync across launch, button taps and shakes. The interesting case is a perfectly legal roll of two threes followed by two threes again. How can I tell whether both dice rolled?

## Follow both draws

[`updateDiceImages`](Dicee/ViewController.swift) makes two separate draws from 0 through 5 and adds one for each [asset name](Dicee/Assets.xcassets). A single shared function keeps the three entry points consistent. A screenshot alone loses the order of the calls.

| Proposed input pair | What it would catch |
|---|---|
| (1, 6) then (6, 1) | Reversed outlets or one stale image |
| (3, 3) | A rule accidentally excluding doubles |
| (3, 3) once more | A breakpoint distinguishes a fresh roll from a missed event |

These are proposed deterministic test inputs. The Swift sources parse and all six die image sets are present. Device behavior and statistical fairness remain unmeasured.

Related exercises explore touch in [Xylophone](https://github.com/thechenyuzhang/Xylophone-iOS-App) and a single random response in [Magic 8 Ball](https://github.com/thechenyuzhang/Magic-8-Ball-iOS-App-).

<details>
<summary>Inspect the outlets and parse the source</summary>

Open [the Xcode project](Dicee.xcodeproj) and inspect the two image outlets in [Main.storyboard](Dicee/Base.lproj/Main.storyboard). Launch on a compatible simulator, tap Roll and simulate a shake. The motion handler checks for a completed shake before rolling.

```sh
swiftc -frontend -parse Dicee/*.swift
```

</details>
