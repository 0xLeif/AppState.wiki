In this example, we'll create a simple ToDo list application using AppState.

First, we'll initialize AppState and define the state of our ToDo list. We'll hold an array of `Task` objects, each having a `name` and `isCompleted` property.

```swift
struct Task {
    var name: String
    var isCompleted: Bool
}

extension Application {
    var tasks: State<[Task]> {
        state(initial: [])
    }
}

```

Next, we'll create a view to display the tasks. We'll use the `AppState` property wrapper to access the tasks from AppState. We'll also create functions to handle adding tasks to the list, marking tasks as complete, and selecting a task.

```swift
struct TaskListView: View {
    @AppState(\.tasks) var tasks
    @State private var newTaskName: String = ""

    var body: some View {
        List {
            ForEach(tasks.indices, id: \\.self) { index in
                TaskRowView(task: $tasks[index])
            }

            TextField("New task", text: $newTaskName, onCommit: addTask)
        }
    }

    private func addTask() {
        tasks.append(Task(name: newTaskName, isCompleted: false))
        newTaskName = ""
    }
}

```

The `TaskRowView` represents a single task. It displays the task name and a checkbox to mark the task as complete.

```swift
struct TaskRowView: View {
    @Binding var task: Task

    var body: some View {
        HStack {
            TextField("Task name", text: $task.name)
            CheckBox(isChecked: $task.isCompleted)
        }
    }
}

```

Finally, we'll create a `CheckBox` view to represent the task's completed status. When the checkbox is tapped, it toggles the `isChecked` binding.

```swift
struct CheckBox: View {
    @Binding var isChecked: Bool

    var body: some View {
        Button(action: toggle) {
            Image(systemName: isChecked ? "checkmark.square" : "square")
        }
    }

    private func toggle() {
        isChecked.toggle()
    }
}

```

And that's it! This simple ToDo list application demonstrates how AppState can be used to manage the state of a SwiftUI application. It handles adding tasks to the list, marking tasks as complete, and updating task names.