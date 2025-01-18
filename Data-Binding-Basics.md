### **3. Data Binding Basics**

**Title:** 🔗 Sweet Data Binding 🍓

**Content:**

Hello, sugar! Let’s connect your app’s UI to its heart—the data—using WPF magic! 💖  

#### **Binding One-Way:**
Connect a UI element to your berry data!  
```xml
<TextBlock Text="{Binding BerryMessage}" />
```
In **MainWindow.xaml.cs**, set the data:  
```csharp
public string BerryMessage { get; set; } = "Welcome to the Berry World!";
this.DataContext = this;
```

#### **Two-Way Binding for Juicy Inputs:**
Let users type in their favorite berries!  
```xml
<TextBox Text="{Binding FavoriteBerry, Mode=TwoWay}" />
```
```csharp
public string FavoriteBerry { get; set; }
```

Now type and see the berry love flow! 🍒✨
