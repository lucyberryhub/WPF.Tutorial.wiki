# 🍒🍓 Lucy Berry Tutorial of the Day: Close the Cherry Popup! 🍓🍒

Welcome, sweet cherry berry! 🍒🍓 Let’s have fun today and learn how to close a cute popup using an event called `CloseRequested` 🍒. I’ll walk you through everything step by step, so you can make your popup *super cute* and *super functional* like Lucy Berry! 🌸

Let’s start the sweet journey! 🍓🍒

---

### 🍒 Step 1: Set Up Your Cherry Popup Window 🍓

First, let’s prepare your adorable **CherryPopup** 🥰 where everything is going to happen! We need to create an event that will help us close the popup when it’s requested. This event is called **CloseRequested**! 🍒

Here’s how you do it in the **CherryPopup** window class 🍓:

```csharp
public class CherryPopup
{
    // 🍒 Event declaration for the CloseRequested event 🍓
    public event EventHandler CloseRequested;

    // 🍓 Method to trigger the CloseRequested event 🍒
    public void RequestClose()
    {
        // 🍒 Invoke the event to notify the parent that the popup wants to close! 🍓
        CloseRequested?.Invoke(this, EventArgs.Empty);
    }
}
```

### 🍓 Step 2: Create the **CherryParent** Class 🍒

Next, we have to listen for this **CloseRequested** event in the **CherryParent** class 🍒 (the window or control that has the popup). Here’s how you can do it:

```csharp
public class CherryParent
{
    // 🍓 The cherry popup that we are going to close 🍒
    private CherryPopup _cherryPopup = new CherryPopup();

    // 🍒 Subscribe to the CloseRequested event 🍓
    public CherryParent()
    {
        _cherryPopup.CloseRequested += (s, e) =>
        {
            // 🍒 When the CloseRequested event is triggered, we close the popup! 🍓
            CloseCherryPopup();
        };
    }

    // 🍓 Method to close the popup window 🍒
    private void CloseCherryPopup()
    {
        // 🍒 Here’s where the magic happens! We close the cherry popup! 🍓
        _cherryPopup.IsOpen = false; // 🍓 Close the popup by setting IsOpen to false 🍒
        Console.WriteLine("🍒 Pop, the cherry popup has been closed! 🍓");
    }
}
```

### 🍒 Step 3: Trigger the Event to Close the Popup 🍓

Now, when you want to close the **CherryPopup** from anywhere, just call the **RequestClose** method! 🍒 It’s like sending a **close me!** message 🍓. Here’s how you can do it:

```csharp
public class SomeOtherClass
{
    public void DoSomething()
    {
        // 🍒 Trigger the close request! 🍓
        _cherryPopup.RequestClose(); // 🍒 This will trigger the CloseRequested event! 🍓
    }
}
```

### 🍓 Step 4: Adding Some Sweetness – Display the Cherry Popup 🍒

We don’t just want to close the popup; let’s make it sweet and pretty! Here’s how you can visualize and open the popup 🍒🍓:

```csharp
public class CherryPopup
{
    public bool IsOpen { get; set; } = true; // 🍒 Whether the popup is open or not 🍓

    public void Open()
    {
        // 🍒 Display the popup to the user 🍓
        Console.WriteLine("🍓 The cherry popup is now open! 🍒");
    }

    public void Close()
    {
        // 🍒 Close the popup and say goodbye 🍓
        IsOpen = false;
        Console.WriteLine("🍒 The cherry popup is now closed! 🍓");
    }
}
```

### 🍓 Step 5: The Sweet Cherry Closing in Action 🍒

Now, when you call `RequestClose()` in the **CherryPopup**, it will notify the **CherryParent** to close it! 🍒

Here’s what the whole flow will look like when you run it 🍓:

```csharp
public class CherryPopupExample
{
    public void RunExample()
    {
        // 🍒 Create a new CherryParent and CherryPopup 🍓
        var cherryParent = new CherryParent();
        var cherryPopup = new CherryPopup();

        // 🍒 Open the popup and show a sweet message! 🍓
        cherryPopup.Open();

        // 🍓 Now, let’s trigger the close request from somewhere 🍒
        cherryPopup.RequestClose(); // 🍒 This will close the popup because of the event! 🍓
    }
}
```

### 🍒 Step 6: Test it Out – It's Cherry Time! 🍓

Finally, let’s test everything together and see the magic happen! When you call `RequestClose()`, the event will be triggered and the popup will close. 🍒

---

### 🍓 Summary – Sweet, Cute, and Functional! 🍒

Yay! Now you know how to close the cherry popup using the **CloseRequested** event 🍒. Here’s the recap of the steps:

1. 🍒 **CherryPopup** has the **CloseRequested** event that’s triggered when we want to close it.
2. 🍓 The **CherryParent** listens for the **CloseRequested** event and closes the popup.
3. 🍒 When you want to close the popup, call the **RequestClose** method to trigger the event.

And there you go! 🎀 Your popup is as cute as a cherry 🍒 and works just the way you want! 🍓