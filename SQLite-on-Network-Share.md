# 🍓✨ Sweet and Juicy Guide to Using SQLite on a Network Share 🍒💖

Hi, cutie! 🌸 Storing your SQLite database on a **network share** can be tricky, but don’t worry—Lucy Berry has your back! 🍓 We’ll sprinkle some berry magic 🍒 to make it work like a charm while keeping your data safe and sound. 💕 Follow this berrylicious tutorial to learn how! 🌟

---

## 🍒 1. Sprinkle Some Shared Cache Magic ✨

SQLite’s **shared cache mode** makes everything super smooth on network shares, just like a fresh strawberry smoothie! 🍓 Add a pinch of **shared cache** to your connection string for extra sweetness. 🍭

```csharp
"Data Source=\\\\networkshare\\mydatabase.db;Mode=ReadWriteCreate;Cache=Shared;"
```

---

## 🍓 2. Say Nope to WAL 🍒🚫

WAL mode is like an overripe cherry—messy and not cute for network shares! 🍒 Instead, switch to the **DELETE journal mode** for smooth operations. 🍰

🍒 **How to Do It:**
We’ll set `PRAGMA journal_mode = DELETE` inside the **berry core** of our `MyDbContext` class. 🌟

```csharp
public class MyDbContext : DbContext
{
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        var connectionString = "Data Source=\\\\networkshare\\mydatabase.db;";
        optionsBuilder.UseSqlite(connectionString);

        // Add a cherry on top: Set PRAGMA journal_mode to DELETE 🍒
        var connection = new Microsoft.Data.Sqlite.SqliteConnection(connectionString);
        connection.Open();
        using (var command = connection.CreateCommand())
        {
            command.CommandText = "PRAGMA journal_mode = DELETE;";
            command.ExecuteNonQuery();
        }
    }
}
```

Isn’t that as sweet as a berry pie? 🥧✨ Now your database is network-ready and adorbs! 🍓💕

---

## 🍒 3. Handle Busy Bees 🐝🍓 (Concurrent Writes)

SQLite locks the whole database when writing (yikes!), but Lucy Berry knows how to keep things cutie and calm. 🌸💖 Let’s use some retry magic! ✨

### 🐝 Add a Berry-licious Retry Policy 🌟

Use this juicy retry code to handle those pesky `SQLITE_BUSY` errors 🍓:

```csharp
var retryPolicy = Policy
    .Handle<SqliteException>(ex => ex.SqliteErrorCode == 5) // SQLITE_BUSY 🐝
    .WaitAndRetryAsync(3, retryAttempt => TimeSpan.FromMilliseconds(200));

await retryPolicy.ExecuteAsync(async () =>
{
    using (var dbContext = new MyDbContext())
    {
        dbContext.MyEntities.Add(newEntity);
        await dbContext.SaveChangesAsync();
    }
});
```

---

## 🍓 4. Sweeten Your Network Settings ✨

🍒 **Tips for a Smooth Network Share:**
- Use the **SMB Protocol** (it’s berry cute and reliable). 🌸
- Reduce latency with gigabit Ethernet for extra speed! ⚡🍓
- Make sure file locking is enabled—no more berry bad surprises! 🍒

---

## 🍒 5. Permissions are Key! 🔑✨

Every berry deserves access to the patch! 🍓💖 Make sure all users have read and write permissions to the database file and its folder. 🍒 This ensures locking works like magic! ✨

---

## 🍓 6. Always Test Your Sweet Setup 💖

Test your SQLite database like you’re baking a berry tart—don’t skip this step! 🍓👩‍🍳 Run diagnostics with these yummy PRAGMA statements:

```sql
PRAGMA integrity_check;
PRAGMA locking_mode;
```

---

## 🍒 7. Consider a Bigger Pie 🥧

If your berry patch is super busy with lots of users 🍓🍓🍓, consider switching to a **server-based database** like PostgreSQL or MySQL for ultimate sweetness! 🍰

---

## 🍓 8. Final Berry-tastic Code Example 🍒✨

Here’s the full, juicy, and adorable setup for your SQLite database initialization: 💕🌟

```csharp
public class MyDbContext : DbContext
{
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        var connectionString = "Data Source=\\\\networkshare\\mydatabase.db;";

        optionsBuilder.UseSqlite(connectionString);

        // Add some cherry magic: PRAGMA journal_mode = DELETE 🍒
        var connection = new Microsoft.Data.Sqlite.SqliteConnection(connectionString);
        connection.Open();
        using (var command = connection.CreateCommand())
        {
            command.CommandText = "PRAGMA journal_mode = DELETE;";
            command.ExecuteNonQuery();

            // Optional: Add extra sugar with synchronous mode 🍭
            command.CommandText = "PRAGMA synchronous = FULL;";
            command.ExecuteNonQuery();
        }
    }
}
```

---

## 🌸 Summary of Berry Recommendations 🍓

1. Use **DELETE journal mode** for smooth and juicy operations. 🍒
2. Sprinkle in **shared cache mode** for extra sweetness. 🌸
3. Add retry magic to handle busy bees! 🐝
4. Keep your network share optimized and permissions perfect. 💖
5. Test and taste your berry setup regularly! 🍓
