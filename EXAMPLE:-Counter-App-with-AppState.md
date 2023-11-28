In this example, we'll create a simple counter application using AppState.

Firstly, we'll initialize AppState and define the state of our counter. We'll hold a simple integer value.

```swift
extension Application {
    var counter: State<Int> {
        state(initial: 0)
    }
}

```

Next, we'll create a view to display the counter. We'll use the `AppState` property wrapper to access the counter from AppState. We'll also create buttons to handle incrementing, decrementing, and resetting the counter based on user interaction.

```swift
struct CounterView: View {
    @AppState(\.counter) var counter

    var body: some View {
        VStack {
            Text("Counter: \(counter)")
            HStack {
                Button(action: increment) {
                    Text("Increment")
                }
                Button(action: decrement) {
                    Text("Decrement")
                }
                Button(action: reset) {
                    Text("Reset")
                }
            }
        }
    }

    private func increment() {
        counter += 1
    }

    private func decrement() {
        counter -= 1
    }

    private func reset() {
        counter = 0
    }
}

```

And that's it! This simple counter application demonstrates how AppState can be used to manage the state of a SwiftUI application. It handles incrementing, decrementing, and resetting the counter based on user input.