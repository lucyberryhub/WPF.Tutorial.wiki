### **8. Login and Authentication**

**Title:** 🔒 Berry Safe Login 🍓

**Content:**

Secure your berry farm with login/logout! 🍓  

#### **Login UI**
```xml
<TextBox x:Name="Username" />
<PasswordBox x:Name="Password" />
<Button Content="Login" Click="Login_Click"/>
```

#### **Login Logic**
```csharp
private void Login_Click(object sender, RoutedEventArgs e)
{
    if (Username.Text == "admin" && Password.Password == "1234")
    {
        MessageBox.Show("Welcome to the Berry Farm! 🍓");
    }
    else
    {
        MessageBox.Show("Invalid login! 🍒");
    }
}
```