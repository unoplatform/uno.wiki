### Title
*A short description of the bug that becomes the issue title*  
e.g. The Grid control does not measure its children properly when Grid.Row does not exist

### Functional impact
*Does the bug result in any actual functional issue, if so, what?*  
e.g. If a child of a Grid does not have a Grid.Row set, it does not appear at all, even though it has an explicit size.

### Minimal repro steps
*What is the smallest, simplest set of steps to reproduce the issue. If needed, provide a project that demonstrates the issue.*  

1. Create a Uno Quick Stack app
2. Open MainPage.xaml
3. Add a Grid control with a Border with a fixed size
4. Run the application under WebAssembly

### Expected result
*What would you expect to happen if there wasn't a bug*  
e.g. The Border appears inside the grid

### Actual result
*What is actually happening*  
e.g. The Border does not appear, even though other controls do.

### Further technical details
*Optional, details of the root cause if known*  
e.g. The [UWP documentation](https://docs.microsoft.com/en-us/uwp/api/Windows.UI.Xaml.Controls.Grid) states that the Grid control should show its child with a Grid.Row is set.