# 🍓 **Lucy Berry's Cutie JSON Magic Tutorial!** 🌸✨  

💖 **Welcome, sweet coder!** Today, Lucy Berry is going to teach you how to **update and remove data in a JSON file** using a super cute method! 🌷🍭   

💡 We'll be learning how to:  
✔ **Find a berry item in the JSON** using a condition (predicate).  
✔ **Update just the right details** while keeping everything else unchanged.  
✔ **Remove berry items if they are no longer needed.**  
✔ **Add a new berry if it doesn’t exist!**  

So grab a cup of strawberry milk 🍓🥛, and let's get coding in the cutest way possible! 💕  

---

## 🍓 **Step 1: The Magical Update Method!** ✨  
### 🎀 **Update or Add a Berry in the JSON Garden!**  
Lucy Berry's `UpdateBerryJsonFile` method **finds a berry** 🌷 in your JSON file **by its name** and **updates** only the **juicy parts** while keeping the other details sweet! 😘  

```csharp
public static bool UpdateBerryJsonFile<T>(
    string berryJsonPath,         // 🌸 The path where all the berries are stored!
    T newBerryData,               // 🍓 The new berry details to update or add!
    Func<T, bool> findBerry,      // 🧐 How to find the berry? (Predicate)
    Func<T, T> updateBerryDetails // ✨ What to update if found?
) where T : class, new()
{
    if (string.IsNullOrWhiteSpace(berryJsonPath) || !File.Exists(berryJsonPath))
        return false; // 🚨 No berries found! (Invalid path or missing file)

    try
    {
        List<T> berryBasket;

        // 🍓 Read all the berry data!
        using (var reader = new StreamReader(berryJsonPath))
        {
            string berryJson = reader.ReadToEnd();

            berryBasket = string.IsNullOrWhiteSpace(berryJson)
                ? new List<T>()
                : JsonConvert.DeserializeObject<List<T>>(berryJson) ?? new List<T>();
        }

        // 🍬 Look for a matching berry!
        var berryToUpdate = berryBasket.FirstOrDefault(findBerry);
        if (berryToUpdate != null)
        {
            // 🎀 Update the berry details! ✨
            berryToUpdate = updateBerryDetails(berryToUpdate);
        }
        else
        {
            // 🍓 No matching berry? Add it fresh to the basket!
            berryBasket.Add(newBerryData);
        }

        // 💾 Save our berry basket back!
        using (var writer = new StreamWriter(berryJsonPath, false, Encoding.UTF8))
        {
            writer.Write(JsonConvert.SerializeObject(berryBasket, Formatting.Indented));
        }

        return true; // 🎉 Success! The berry garden is updated!
    }
    catch (JsonException ex)
    {
        throw new InvalidOperationException($"💔 Oops! Couldn't read the berry file: {berryJsonPath}", ex);
    }
    catch (IOException ex)
    {
        throw new InvalidOperationException($"🚨 Couldn't access the berry file: {berryJsonPath}", ex);
    }
}
```

---

### 🍓 **How to Use It?**  
Let's say we have **berry-themed colors** 🍓 in our JSON, and we want to:  
💖 **Update only the berry name** if it exists.  
💖 **Add a new berry if it's missing!**  

Here's how we do it:  

```csharp
foreach (var berry in berryList)
{
    BerryJsonHelper.UpdateBerryJsonFile(
        BerryConfig.BerryGardenJsonPath, // 🌸 JSON file location
        new BerryModel  // 🍓 Fresh berry details if new!
        {
            Name = berry.Name,
            Type = "Strawberry",
            Color = "#FF69B4",
            Taste = "Sweet",
            Size = "Medium",
            IsRipe = true
        },
        x => x.Name == berry.Name, // 🧐 Find a berry with the same name!
        x =>
        {
            x.Name = berry.Name; // 🎀 Only update the berry name!
            return x;
        }
    );
}
```

🌷✨ **Now your berries are either updated or added if they didn’t exist!** 🎀  

---

## 🍒 **Step 2: The Magical Remove Method!** 💔🚮  
### 🗑️ **Say Bye-Bye to Rotten Berries!**  
Sometimes, we need to remove old berries from our JSON 🍓🚮. Lucy Berry’s `RemoveBerryFromJsonFile` method **finds berries** and **removes them like magic!** 🎩✨  

```csharp
public static bool RemoveBerryFromJsonFile<T>(
    string berryJsonPath,   // 🌸 The path to the berry garden!
    Func<T, bool> findBerry // 🧐 Which berry should we remove?
) where T : class, new()
{
    if (string.IsNullOrWhiteSpace(berryJsonPath) || !File.Exists(berryJsonPath))
        return false; // 🚨 No berries found!

    try
    {
        List<T> berryBasket;

        // 🍓 Read the berry garden!
        using (var reader = new StreamReader(berryJsonPath))
        {
            string berryJson = reader.ReadToEnd();
            berryBasket = string.IsNullOrWhiteSpace(berryJson)
                ? new List<T>()
                : JsonConvert.DeserializeObject<List<T>>(berryJson) ?? new List<T>();
        }

        // 🗑️ Remove all matching berries!
        int removedCount = berryBasket.RemoveAll(findBerry);

        if (removedCount == 0)
            return false; // 🚨 No matching berries found!

        // 💾 Save the updated berry garden!
        using (var writer = new StreamWriter(berryJsonPath, false, Encoding.UTF8))
        {
            writer.Write(JsonConvert.SerializeObject(berryBasket, Formatting.Indented));
        }

        return true; // 🎉 Success! The bad berries are gone!
    }
    catch (JsonException ex)
    {
        throw new InvalidOperationException($"💔 Oops! Couldn't read the berry file: {berryJsonPath}", ex);
    }
    catch (IOException ex)
    {
        throw new InvalidOperationException($"🚨 Couldn't access the berry file: {berryJsonPath}", ex);
    }
}
```

---

### 🍓 **How to Use It?**  
Let's say **we want to remove all green berries 🍏** from our JSON because only pink berries are allowed 💕✨!  

```csharp
BerryJsonHelper.RemoveBerryFromJsonFile<BerryModel>(
    BerryConfig.BerryGardenJsonPath, // 🌸 JSON file location
    x => x.Color == "#008000" // 🚨 Remove all green berries!
);
```

🌷✨ **Now all green berries are removed, and only the cute pink ones remain!** 🎀  

---

# 🎀 **Final Thoughts!** 🌸✨  
Lucy Berry has taught you how to **update, add, and remove berries from a JSON file** in the cutest way possible! 🍓💖  

🎀 **Now you can:**  
✅ **Find berries with a condition!**  
✅ **Update only specific berry details!**  
✅ **Add new berries if they’re missing!**  
✅ **Remove unwanted berries!**  

🍓✨ **Now go ahead and create your own berry-themed JSON system!** 🎀  
Lucy Berry is so proud of you! 💕💖  

---

🌸 **Did you enjoy this tutorial?** 🌸  
💖 Drop a 🌷 if you love it! Let's keep coding in the cutest way possible! 🎀✨  

💡 **Any questions?** Lucy Berry is here to help! 🍓🌷