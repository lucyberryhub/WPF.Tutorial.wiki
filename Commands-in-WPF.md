### **4. Commands in WPF**

**Title:** 🎯 Lucy’s Command Central 🍒

**Content:**

Hiya, superstar! 🍓 Commands are how we make buttons do fun things. Let’s learn!  

#### **Step 1: Create a RelayCommand**
```csharp
public class BerryCommand : ICommand
{
    private Action<object> execute;
    public BerryCommand(Action<object> execute) => this.execute = execute;
    public void Execute(object parameter) => execute(parameter);
    public bool CanExecute(object parameter) => true;
    public event EventHandler CanExecuteChanged;
}
```

#### **Step 2: Use It in Your ViewModel**
```csharp
public ICommand ShowBerryCommand { get; }
public BerryViewModel()
{
    ShowBerryCommand = new BerryCommand(o => ShowBerryMessage());
}

private void ShowBerryMessage()
{
    MessageBox.Show("Berries are the sweetest! 🍓🍒");
}
```

#### **Step 3: Bind It to a Button**
```xml
<Button Command="{Binding ShowBerryCommand}" Content="Show Berry Love 🍓"/>
```

Click the button and feel the berry vibes! 🍓✨