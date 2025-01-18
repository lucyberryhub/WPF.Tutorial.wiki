### **2. Layouts and Panels**

**Title:** 📐 WPF Layouts: Building Your Berry Farm 🍒

**Content:**

Hey cupcake! Let’s learn how to design your app’s layout as sweet as a berry tart! 🧁  

#### **Layout Types for Berry Lovers**
1. **Grid**: The queen of layouts! Divide your window into rows and columns like a waffle. 🧇  
    ```xml
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
        </Grid.RowDefinitions>
        <TextBlock Text="Top Row 🍓" Grid.Row="0"/>
        <Button Content="Bottom Row 🍒" Grid.Row="1"/>
    </Grid>
    ```

2. **StackPanel**: Stack elements vertically or horizontally like pancakes! 🥞  
    ```xml
    <StackPanel Orientation="Vertical">
        <TextBlock Text="Stack those berries! 🍓"/>
        <Button Content="Another berry! 🍒"/>
    </StackPanel>
    ```

3. **DockPanel**: Dock items to the edges like berry baskets! 🧺  
4. **Canvas**: Absolute positioning for wild berry fun! 🍓✨  

Experiment and create your berry dream layout! 🌟
