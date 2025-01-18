**Title:** 🛢️ Berry Database Magic 🍓

**Content:**

Store your berry data with SQLite! 🍓  

#### **Connecting**
```csharp
using (var conn = new SQLiteConnection("Data Source=berries.db"))
{
    conn.Open();
    var cmd = new SQLiteCommand("SELECT * FROM Berries", conn);
}
```