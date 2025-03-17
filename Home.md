# Method Tracker Setup and Usage

This document explains how to integrate **MethodTracker** into your tests and use it together with the [Method Tracker Visualizer extension](https://marketplace.visualstudio.com/items?itemName=MirkoSangrigoli.MethodTrackerVisualizer).

---

## 1. Enabling Logging in Your Tests

At the beginning of your test, call `MethodLogger.EnableLogging` with two parameters:

- **Action Delegate**: A method to log the output (e.g. `ITestOutputHelper.WriteLine`).
- **Types or Assemblies**: One or more types (or assemblies) that determine the scope of instrumentation.

### Usage Examples

#### Using a Single Type

```csharp
// Logs output using testOutputHelper.WriteLine for methods in the assembly of OrderService.
MethodLogger.EnableLogging(testOutputHelper.WriteLine, typeof(OrderService));

// Logs output for methods in the assemblies of both OrderService and OrderRepository.
MethodLogger.EnableLogging(testOutputHelper.WriteLine, typeof(OrderService), typeof(OrderRepository));

// Logs output for all methods in the assembly of OrderService.
MethodLogger.EnableLogging(testOutputHelper.WriteLine, typeof(OrderService).Assembly);

// Logs output for methods in the assemblies of OrderService and OrderRepository.
MethodLogger.EnableLogging(testOutputHelper.WriteLine, typeof(OrderService).Assembly, typeof(OrderRepository).Assembly);
```

Note:
If you pass types, MethodTracker automatically resolves the corresponding assemblies and calls the appropriate overload.

## 2. Running Your Test
After logging is enabled, run your tests as usual. If you're using an action such as `ITestOutputHelper.WriteLine`, you will see detailed log data in the test output. This includes information on method calls, performance metrics, and exceptions.

## 3. Exporting Log Data for the Visualizer Extension
To use the Method Tracker Visualizer extension, call `MethodLogger.PrintJson()` at the end of your test. This outputs a JSON file that the extension reads to provide interactive visualization and navigation of your log data.

Example
```csharp
// At the beginning of your test:
MethodLogger.EnableLogging(testOutputHelper.WriteLine, typeof(OrderService));

// ... your test code that calls methods ...

// At the end of your test, output JSON data for the visualizer:
MethodLogger.PrintJson();
```
You can download the VSIX extension from the [Method Tracker Visualizer extension](https://marketplace.visualstudio.com/items?itemName=MirkoSangrigoli.MethodTrackerVisualizer).

## 4. Summary
Integration:
Use `MethodLogger.EnableLogging(Action<string>, params Type[])` at the start of your test to capture method calls, performance data, and exceptions.

Logging:
Utilize an action (e.g. `ITestOutputHelper.WriteLine`) to view the output from your tests.

Visualizer Support:
Call `MethodLogger.PrintJson()` at the end of your test to generate a JSON file that the VSIX extension uses for interactive analysis.
