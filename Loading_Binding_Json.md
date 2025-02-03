# 🍒 Cherry Berry's Super Sweet Tutorial: Loading & Binding JSON Data in XAML 🍒

Hey, Sweetie! 🌸 Ready to dive into some cutie-patootie coding magic? 💖 In this tutorial, we'll be learning how to load and bind **JSON data** to XAML objects in your Cherry Berry project! 🍒✨ Let’s sprinkle some cute code, step by step, and make it totally adorable!

## Step 1: Set Up Your Model 💅

First, let's create our super cute model that will hold all the important properties of our Cherry Berry items. 💖 We’re going to make sure each property is ready for binding in our XAML. Don’t forget to make those properties reactive with `SetProperty` for a smooth data flow! 🌸

```csharp
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;

namespace Fw.StaticMenu.DynamicMenuItem.Models
{
    public class CherryBerryModel : BaseViewModel, IHasId
    {
        private long _id;
        private string _title;
        private string _spec;
        private string _sangihikae;
        private string _tosshutsusunpou;
        private bool _isChecked;

        // ID (key for our Cherry Berry!)
        [Key]
        public long Id { get => _id; set => SetProperty(ref _id, value); }

        // Title (give it a cute title!)
        public string Title { get => _title; set => SetProperty(ref _title, value); }

        // Spec (what kind of Berry is this?)
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }

        // Other cute properties you want to bind
        public string Sangihikae { get => _sangihikae; set { _sangihikae = value; OnPropertyChanged(nameof(Sangihikae)); } }
        public string Tosshutsusunpou { get => _tosshutsusunpou; set { _tosshutsusunpou = value; OnPropertyChanged(nameof(Tosshutsusunpou)); } }

        // Checkbox properties (yay or nay? 💖)
        public bool IsChecked { get => _isChecked; set { _isChecked = value; OnPropertyChanged(nameof(IsChecked)); } }
    }
}
```

### 📝 What’s Happening Here?
- We’ve created a **CherryBerryModel** that holds all the important properties like **Id**, **Title**, **Spec**, and even **IsChecked** for those cute checkboxes.
- By using `SetProperty`, we ensure that any changes to these properties will be automatically reflected in the UI! How magical! ✨

---

## Step 2: Create a Sweet ViewModel with an Observable Collection 🍓

Now that we have our model, let’s add some adorable **data-binding** magic. We’ll create an `ObservableCollection<T>` in the **ViewModel** so we can easily hold and display our **CherryBerry** data. 🥰

```csharp
// ViewModel: Keeping it sweet and simple! 🍒
public class CherryBerryViewModel : BaseViewModel
{
    private ObservableCollection<CherryBerryModel> _berryDataList;
    public ObservableCollection<CherryBerryModel> BerryDataList
    {
        get => _berryDataList;
        set => SetProperty(ref _berryDataList, value);
    }

    // Loading data from the sweet JSON 🍓
    public async Task LoadBerryDataAsync()
    {
        var berryData = await GetJsonDataAsync<CherryBerryModel>();  // Get the berry data from the JSON
        BerryDataList = new ObservableCollection<CherryBerryModel>(berryData);  // Bind to the BerryDataList
    }
}
```

### 📝 What’s Happening Here?
- We added an **ObservableCollection** to the ViewModel called `BerryDataList`, which holds all of our **CherryBerryModel** items.
- The `LoadBerryDataAsync()` method loads the **JSON data** asynchronously and then binds it to the **BerryDataList**. So when data updates, the UI updates automatically!

---

## Step 3: Loading the Berry Data in Your Code-Behind 🍓✨

Let’s hook everything up to load our **Berry Data** in the code-behind! 🌸 We’ll call our `LoadBerryDataAsync()` method to load the data, and then everything will be ready for binding to the XAML!

```csharp
// Code-behind: Loading the Berry data to the screen 🍒
private async Task LoadBerryData()
{
    try
    {
        // Sweet load function to bring in the Berry Data 🍓
        await viewModel.LoadBerryDataAsync();

        // Ready to bind to the XAML after we load the data! 💖
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Oops! Something went wrong while loading the berries: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

### 📝 What’s Happening Here?
- We’re calling `LoadBerryDataAsync()` to get the data into our ViewModel. If any problems happen, we catch the error and display a cute message, because we always want to keep things sweet and smooth! 🍒

---

## Step 4: Binding the Data to the XAML 🍭💖

Now comes the best part: binding our **Berry Data** to the UI! 😍 We’ll use **Data Binding** to bind the **BerryDataList** to XAML controls like **Labels**, **RadioButtons**, and **TextBoxes**.

```xml
<!-- XAML: Let’s make it cute with Berry-style binding! 🍓 -->
<Grid Height="110" Grid.Row="0" Margin="0,5">
    <Border BorderBrush="#4A4A4A" BorderThickness="1" Margin="5, 10, 5, 0" />
    <Label Content="{StaticResource str_SweetBerryTitle}" Margin="20,-5,0,0" />
    <StackPanel Orientation="Vertical" HorizontalAlignment="Left" Margin="30 35 0 10">
        <StackPanel Orientation="Horizontal">
            <Label Content="{StaticResource str_SweetBerryOption}" />
            <RadioButton x:Name="rdo_sweetBerry"  GroupName="BerryGroup" IsChecked="{Binding BerryDataList[0].IsChecked}" Style="{StaticResource radioStyle}" Checked="RadioButton_Checked"/>
        </StackPanel>
        <TextBox x:Name="BerryTextBox" Height="30" Text="{Binding BerryDataList[0].Sangihikae, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" PreviewMouseLeftButtonDown="BerryTextBox_PreviewMouseLeftButtonDown" />
    </StackPanel>
</Grid>
```

### 📝 What’s Happening Here?
- We're binding the first item in the `BerryDataList` to a **RadioButton** and a **TextBox**!
- The **IsChecked** property of the RadioButton is bound to `BerryDataList[0].IsChecked` to reflect whether the item is checked or not.
- The **TextBox** is bound to `BerryDataList[0].Sangihikae`, allowing users to edit and save the value as they interact! ✨

---

## Step 5: Wrapping It All Up 💖✨

Now, we have a sweet, fully-functional Cherry Berry application that loads data from a JSON file and binds it to cute XAML objects. Here’s a recap of what we’ve done:

1. **Created a Model** to hold the data.
2. **Created a ViewModel** with an `ObservableCollection` to bind the data.
3. **Loaded the data** asynchronously in the code-behind.
4. **Bound the data** to XAML controls like RadioButtons and TextBoxes using **Data Binding**!

Now, you can proudly display your **Cherry Berry** data in the cutest way possible! 🍒✨

---

## Bonus Tips 🥰:
- **Customizing the UI**: Feel free to add more cuteness to your UI! You can add fun **images** or even **animations** to make everything sparkle! ✨
- **Handling Errors**: Always handle errors sweetly so your app doesn't become a sour berry! 🍋

That's it for today, my sweet coder! 💖 Happy coding and keep everything super cute! 🌸