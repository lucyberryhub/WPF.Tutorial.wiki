### **5. MVVM Architecture**

**Title:** 🏛️ Berry-ful MVVM 🍒

**Content:**

Darling, let’s structure your app like a berry parfait:  
1. **Model**: Your data (berries).  
2. **ViewModel**: The middle layer to link everything.  
3. **View**: The delicious top layer (UI).  

#### **Berry Model**
```csharp
public class Berry
{
    public string Name { get; set; }
}
```

#### **Berry ViewModel**
```csharp
public class BerryViewModel
{
    public Berry CurrentBerry { get; set; } = new Berry { Name = "Strawberry" };
}
```

#### **Berry View**
```xml
<TextBlock Text="{Binding CurrentBerry.Name}" />
```

Enjoy a clean, structured berry app! 🍓✨