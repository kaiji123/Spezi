# Integrating a Module

Register a module in an iOS app and use the same instance from two SwiftUI views.

<!--
This source file is part of the Stanford Spezi open-source project

SPDX-FileCopyrightText: 2026 Stanford University and the project authors (see CONTRIBUTORS.md)

SPDX-License-Identifier: MIT
-->

## Overview

This example adds a counter to a SwiftUI app. A button changes the count and a separate view displays it.
Both views use the module that Spezi creates for your app. The count lasts for the lifetime of that instance.

### Add the package to the app target

In Xcode, choose **File > Add Package Dependencies** and enter
`https://github.com/StanfordSpezi/Spezi.git`. Choose a release compatible with your app,
then add the `Spezi` library product to the app target. Skip this step if the target already imports Spezi.

For a module distributed in another package, repeat this process with that package's URL and library product.
Follow its setup guide for any capabilities, permissions or requirements on your app's ``Standard``.

### Define a module that SwiftUI can observe

Create `CounterModule.swift` in the app target. Conformance to ``EnvironmentAccessible`` lets Spezi
place the module in the SwiftUI environment. The `@Observable` macro lets SwiftUI track changes to the count.

```swift
import Observation
import Spezi

@Observable
final class CounterModule: Module, EnvironmentAccessible {
    private(set) var count = 0

    func increment() {
        count += 1
    }
}
```

### Register the module once

If you already followed <doc:Initial-Setup>, add `CounterModule()` to your existing ``Configuration``
and use `CounterView()` inside the view hierarchy that receives the Spezi modifier.
Otherwise, replace the app's entry point with the following code. Keep only one `@main` type.

```swift
import Spezi
import SwiftUI

final class CounterAppDelegate: SpeziAppDelegate {
    override var configuration: Configuration {
        Configuration {
            CounterModule()
        }
    }
}

@main
struct CounterApp: App {
    @ApplicationDelegateAdaptor(CounterAppDelegate.self) var appDelegate

    var body: some Scene {
        WindowGroup {
            CounterView()
                .spezi(appDelegate)
        }
    }
}
```

### Read the shared instance

Add the following views in `CounterView.swift`. Each view requests the module by type.
Creating a new `CounterModule()` inside either view would give that view a separate count.

```swift
import SwiftUI

struct CounterView: View {
    @Environment(CounterModule.self) private var counter

    var body: some View {
        VStack {
            CountLabel()
            Button("Increment") {
                counter.increment()
            }
        }
    }
}

private struct CountLabel: View {
    @Environment(CounterModule.self) private var counter

    var body: some View {
        Text("Count: \(counter.count)")
    }
}
```

Run the app and tap **Increment** twice. The label should change from **Count: 0** to **Count: 2**.
If SwiftUI reports a missing environment value, check that the module is in the active configuration
and that the view is below the root where you apply `.spezi(appDelegate)`.

For other ways to expose state to views, see <doc:Interactions-with-SwiftUI>.
