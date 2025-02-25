# 🍒🍓 Cherry Berry Blob Data 🍓🍒

We're working on a WPF application where we **click a button** inside a **berry bowl** (a view), open a **popup** and update the berry data, including sweet blob images. Let's get the **Juicy Berries** flowing with our new names! 🍓✨

### 🍒 Cherry Berry Layout 🍒

```xml
<Grid Grid.Column="1" Margin="0,50,120,0">
    <!-- ItemsControl to handle dynamic rows -->
    <ItemsControl ItemsSource="{Binding BerryFields}">
        <ItemsControl.ItemTemplate>
            <DataTemplate>
                <StackPanel Orientation="Horizontal" HorizontalAlignment="Left">
                    <Button Style="{StaticResource BerryButtonStyle}" Click="OnBerryButtonClick">
                        <Image Stretch="Uniform" Margin="2" Source="{Binding BerryImage.Data, Converter={StaticResource BerryToImageSourceConverter}}" />
                    </Button>
                </StackPanel>
            </DataTemplate>
        </ItemsControl.ItemTemplate>
    </ItemsControl>
</Grid>
```

- 🍒 When a **BerryButton** is clicked, it calls the method **OnBerryButtonClick**. 
- 🍓 Each **Button** holds data from the **BerryField** collection and displays a sweet blob image.

---

### 🍒 Step 1: Open the Berry Popup 🍓

```csharp
private async void OnBerryButtonClick(object sender, RoutedEventArgs e)
{
    // Close the BerryPopup if it's already open
    BerryPopup.IsOpen = false;

    // Make sure the sender is the right BerryButton
    if (sender is not Button clickedBerryButton) return;

    // Extract the Berry data from the button's context
    if (clickedBerryButton.DataContext is not BerryModel selectedBerry) return;

    // Pass the Berry data to the BerryPopup for editing
    PopulateBerryPopup(selectedBerry);

    // Load more berry goodness from the database (parallel magic!)
    using (var berryContext = new BerryDbContext())
    {
        var berryFlavorTask = berryContext.GetDbSet<BerryFlavorModel>()
            .Where(f => EF.Property<string>(f, "Id") == "2")
            .Select(f => f.BerryFlavorText)
            .FirstOrDefaultAsync();

        var berrySizeTask = berryContext.GetDbSet<BerrySizeModel>()
            .Where(s => EF.Property<string>(s, "Id") == "1")
            .Select(s => new { s.BerrySizeText, s.BerryColorText })
            .FirstOrDefaultAsync();

        // Wait for all berry tasks to complete!
        await Task.WhenAll(berryFlavorTask, berrySizeTask);

        // Get the berry values after the tasks are done
        var berryFlavor = await berryFlavorTask;
        var berrySize = await berrySizeTask;

        // Update the BerryPopup with the new flavor and size info!
        if (berryFlavor != null && berrySize != null)
        {
            UpdateBerryFields(berryFlavor, berrySize);
        }
    }

    // Open the BerryPopup to reveal the delicious data
    BerryPopup.IsOpen = true;
}
```

#### What's Happening in the Sweetness? 🍒

- 🍓 We **close** the BerryPopup first if it's already open.
- 🍒 Then, we **check** if the sender is a **BerryButton**.
- 🍓 After that, we grab the **BerryModel** from the button's context and pass it to the **BerryPopup** to update it.
- 🍒 We fetch more berry info like **Flavor** and **Size** from the database (parallel berry tasks!).
- 🍓 And finally, we **open** the **BerryPopup** to show the berry's **sweet info**.

---

### 🍒 Step 2: Fill the Berry Popup with Sweetness 🍓

```csharp
private void PopulateBerryPopup(BerryModel selectedBerry)
{
    // Set the sweet berry info from the selectedBerry
    BerryPopup.BerryID.Text = selectedBerry.Id.ToString();
    BerryPopup.BerryFlavor.Text = selectedBerry.BerryFlavorText;
    BerryPopup.BerrySize.Text = selectedBerry.BerrySizeText;
    BerryPopup.BerryColor.Text = selectedBerry.BerryColorText;
    BerryPopup.BerryJuiciness.Text = selectedBerry.BerryJuicinessText;
}
```

#### 🍒 What Happens Here?

- 🍓 We **populate** the **BerryPopup** fields with the values from the **selectedBerry**. It’s like filling up a berry basket with sweet berries 🍓.

---

### 🍒 Step 3: Update the Berry Data and Save It to the **BerryFarmJson** 🍓

```csharp
private void ApplyBerryChangesButton_Click(object sender, RoutedEventArgs e)
{
    // Save the berry updates into the BerryFarmJson
    SaveBerryToFarmJson();

    // Refresh the data to see the berry changes
    RefreshBerryView?.Invoke(this, EventArgs.Empty);
    CloseBerryPopup?.Invoke(this, EventArgs.Empty);
}
```

#### 🍓 What's Happening Here?

- 🍒 **Save the Berry Data**: After clicking **Apply**, we save the updated berry data (including the image) into the **BerryFarmJson**.
- 🍓 **Refresh the View**: We then refresh the data so the updated berries appear.
- 🍒 **Close the BerryPopup**: Finally, we close the **BerryPopup** after the changes.

---

### 🍒 Step 4: Saving the Juicy Berry Image 🍓

```csharp
private void SaveBerryToFarmJson()
{
    // Make sure the berry canvas is not empty
    if (BerryCanvas.ActualWidth == 0 || BerryCanvas.ActualHeight == 0)
    {
        MessageBox.Show("Berry Canvas has no juicy image.");
        return;
    }

    // Get the berry canvas dimensions (width and height)
    int canvasWidth = (int)BerryCanvas.ActualWidth;
    int canvasHeight = (int)BerryCanvas.ActualHeight;

    RenderTargetBitmap berryBitmap = new RenderTargetBitmap(
        canvasWidth, canvasHeight, 96, 96, PixelFormats.Pbgra32);

    DrawingVisual berryVisual = new DrawingVisual();
    using (DrawingContext dc = berryVisual.RenderOpen())
    {
        dc.DrawRectangle(
            new VisualBrush(BerryCanvas)
            {
                Viewbox = new Rect(0, 0, 1, 1),
                ViewboxUnits = BrushMappingMode.RelativeToBoundingBox
            },
            null,
            new Rect(0, 0, canvasWidth, canvasHeight));
    }
    berryBitmap.Render(berryVisual);

    // Convert the berry bitmap to a byte array (yummy, right?)
    byte[] berryImageData = ConvertBerryBitmapToByteArray(berryBitmap);

    // Create a Blob from the byte array to store in our berry garden
    Blob berryBlob = new Blob(berryImageData);

    var updatedBerryInfo = new Dictionary<string, object>
    {
        { "BerryFlavorText", BerryFlavor.Text},
        { "BerrySizeText", BerrySize.Text},
        { "BerryImage", berryBlob }
    };
    var berryConditions = new Dictionary<string, object>
    {
        { "Id", long.Parse(BerryID.Text) }
    };

    // Update the BerryFarmJson with the new berry info
    UpdateBerryFarmJson(updatedBerryInfo, berryConditions);
}
```

#### 🍒 What's Happening Here?

- 🍓 We **capture** the **BerryCanvas** as an image and save it as a byte array.
- 🍒 We then **create a Blob** (a berry jar) and save it in the **BerryFarmJson**.
- 🍓 The data is updated with **BerryFlavor**, **BerrySize**, and **BerryImage** in the **BerryFarmJson** file!

---

### 🍒🍇 Understanding `CherryBerryCollection` (RowData)

This property holds our collection of `CherryBerryModel` objects. The UI updates automatically when data changes.

```csharp
private ObservableCollection<CherryBerryModel> _cherryBerryCollection;
public ObservableCollection<CherryBerryModel> CherryBerryCollection
{
    get => _cherryBerryCollection;
    set
    {
        if (_cherryBerryCollection != value)
        {
            _cherryBerryCollection = value;
            OnPropertyChanged(nameof(CherryBerryCollection));
        }
    }
}
```

### Explanation 🍒
- Uses `ObservableCollection` to enable automatic UI updates.
- Implements `OnPropertyChanged` to notify the view of changes.

---

## 🍓 Handling `BerryBlob` (Image)

This property manages image updates dynamically.

```csharp
private BerryBlob _berryBlob;
public BerryBlob BerryBlob
{
    get => _berryBlob;
    set
    {
        if (_berryBlob != value)
        {
            _berryBlob = value;
            OnPropertyChanged(nameof(BerryBlob));
        }
    }
}
```

### Explanation 🍓
- `BerryBlob` (previously `Image`) updates dynamically when changed.
- UI is notified via `OnPropertyChanged`.

---

## 🍉 Full Implementation of `BerryButtonClick` (OnImageButtonClick)

When a button is clicked, we fetch database values and update the UI.

```csharp
private async void BerryButtonClick(object sender, RoutedEventArgs e)
{
    BerryPopup.IsOpen = false;

    if (sender is not Button clickedButton) return;
    if (clickedButton.DataContext is not CherryBerryModel selectedBerry) return;

    PopulateBerryImageView(selectedBerry);

    using (var dbContext = new BerryDbContext())
    {
        var berrySizeTask = dbContext.GetDbSet<BerrySizeModel>()
            .Where(b => EF.Property<string>(b, "Id") == "2")
            .Select(b => b.BerryHeight)
            .FirstOrDefaultAsync();

        var berryInfoTask = dbContext.GetDbSet<BerrySizeModel>()
            .Where(b => EF.Property<string>(b, "Id") == "1")
            .Select(b => new { b.ShortBerryText, b.LongBerryText })
            .FirstOrDefaultAsync();

        await Task.WhenAll(berrySizeTask, berryInfoTask);

        var berrySize = await berrySizeTask;
        var berryInfo = await berryInfoTask;

        if (berrySize != null && berryInfo != null)
        {
            UpdateBerryFields(berrySize, berryInfo);
        }
    }

    BerryPopup.IsOpen = true;
}
```

### Explanation 🍉
- Fetches **berry size** and **berry info** from the database.
- Populates **BerryImageView** with values.
- Uses `Task.WhenAll` for parallel database queries.
- Updates the popup UI.

---

## 🍇 Populating the `BerryImageView`

```csharp
private void PopulateBerryImageView(CherryBerryModel selectedBerry)
{
    BerryImageView.BerryID.Text = selectedBerry.Id.ToString();
    BerryImageView.TallBerryDim1.Text = selectedBerry.TallBerryDim1Text;
    BerryImageView.TallBerryDim2.Text = selectedBerry.TallBerryDim2Text;
    BerryImageView.TallBerrySpacing.Text = selectedBerry.TallBerrySpacingText;
    BerryImageView.TallBerryPlacement.Text = selectedBerry.TallBerryPlacementText;
    
    BerryImageView.WideBerryDim1.Text = selectedBerry.WideBerryDim1Text;
    BerryImageView.WideBerryDim2.Text = selectedBerry.WideBerryDim2Text;
    BerryImageView.WideBerrySpacing.Text = selectedBerry.WideBerrySpacingText;
    BerryImageView.WideBerryPlacement.Text = selectedBerry.WideBerryPlacementText;
}
```

### Explanation 🍇
- Maps values from `CherryBerryModel` to the UI fields in `BerryImageView`.

---

## 🍓 Updating Cherry Fields Dynamically

```csharp
private void UpdateBerryFields(string berrySize, dynamic berryInfo)
{
    ObjectsHelper.SetTextIfEmptyOrZero(BerryImageView.BerryHeight, berrySize);
    ObjectsHelper.SetTextIfEmptyOrZero(BerryImageView.TallBerryPlacement, berrySize);
    ObjectsHelper.SetTextIfEmptyOrZero(BerryImageView.WideBerrySpacing,
        (double.Parse(berryInfo.LongBerryText) + double.Parse(berrySize)).ToString());
    ObjectsHelper.SetTextIfEmptyOrZero(BerryImageView.TallBerryDim1, berryInfo.ShortBerryText);
    ObjectsHelper.SetTextIfEmptyOrZero(BerryImageView.TallBerryDim2, berryInfo.LongBerryText);
    ObjectsHelper.SetTextIfEmptyOrZero(BerryImageView.WideBerryDim1, berryInfo.ShortBerryText);
    ObjectsHelper.SetTextIfEmptyOrZero(BerryImageView.WideBerryDim2, berryInfo.LongBerryText);
}
```

### Explanation 🍓
- **Ensures no empty or zero values** in the UI.
- Updates the berry dimensions dynamically.

