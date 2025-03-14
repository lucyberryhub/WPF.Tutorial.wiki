# 🍒 **Handling Data with Cherry Berry Flair!** 🌸🍓

Welcome to the **Cherry Berry Tutorial of the Day!** Today, we’re going to work on a super fun project that’s all about handling student records, making updates, and saving them to a **cherry-sweet** JSON file! 💖✨

We’ll load data, update it, and save it back. All the **method names** and **class names** are going to be transformed into **cherry-berry-tastic** names. So, buckle up for the sweetest tutorial ever! 🍒🌈

---

## 🍒 **Step 1: Let's Make Our Adorable Student Data Model** 🍒  
This is where we define our **Student** data. It's like creating a **cute profile card** for each student! 😻

```csharp
public class SweetStudentRecord
{
    public string FullName { get; set; }  // Full name of our sweetie pie
    public string Course { get; set; }  // The course they are taking, like "Mathematics" or "Science" 💡
    public int FinalExamScore { get; set; }  // The score they got on the final exam 🎓
    public int MidtermScore { get; set; }  // Their midterm score 📚
    public int QuizScore { get; set; }  // How they did on quizzes! 💫
}
```

**Explanation:**
- **SweetStudentRecord** is our cute little data model for holding **student scores** for different subjects. It’s all about those **cherry-berry-perfect details!** 🍒✨

### **Example JSON Data Before Update**  
Here's what the student data might look like before we add those extra **cherry-sweet updates**! 🍓

```json
[
    { "FullName": "Alice Johnson", "Course": "Mathematics", "FinalExamScore": 80, "MidtermScore": 75, "QuizScore": 70 }
]
```

---

## 🍓 **Step 2: Let's Create the **SweetStorageHandler** Class for Cherry Berry Magic** 🍓  
This class will be in charge of **loading** and **saving** all of our cute student data! We’re making sure everything is organized and safe in the **sweetest JSON file** ever! 🍒

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text.Json;
using System.Threading.Tasks;

public class SweetStorageHandler<T>
{
    private const string jsonFilePath = "SweetStudentData.json";  // Oh so sweet file path! 💖

    public async Task<List<T>> RetrieveSweetDataAsync(Func<T, bool> filter)
    {
        if (!File.Exists(jsonFilePath))
            return new List<T>();  // No worries, just an empty list of sweeties 🍬

        string json = await File.ReadAllTextAsync(jsonFilePath);  // Reading the sweet file 💖
        var data = JsonSerializer.Deserialize<List<T>>(json) ?? new List<T>();  // Deserializing all our cute data!

        return data.Where(filter).ToList();  // Filtering based on our cutie-pie condition 🍒
    }

    public async Task SaveSweetUpdatedDataAsync(IEnumerable<T> newData, Func<T, bool> matchCondition)
    {
        try
        {
            List<T> existingSweeties = new List<T>();

            if (File.Exists(jsonFilePath))
            {
                string existingJson = await File.ReadAllTextAsync(jsonFilePath);  // Oh look, an old JSON file to update! 🌸
                existingSweeties = JsonSerializer.Deserialize<List<T>>(existingJson) ?? new List<T>();
            }

            // Add or update data based on sweet condition 🧸
            foreach (var newEntry in newData)
            {
                var oldEntry = existingSweeties.FirstOrDefault(matchCondition);
                if (oldEntry != null)
                {
                    int index = existingSweeties.IndexOf(oldEntry);
                    if (index >= 0)
                    {
                        existingSweeties[index] = newEntry;  // Update the record!
                    }
                }
                else
                {
                    existingSweeties.Add(newEntry);  // Adding a new sweetie 💖
                }
            }

            string updatedJson = JsonSerializer.Serialize(existingSweeties, new JsonSerializerOptions { WriteIndented = true });
            await File.WriteAllTextAsync(jsonFilePath, updatedJson);  // Saving the updated data 💕
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Oops, something went wrong while saving the sweet file: {ex.Message}");
        }
    }
}
```

**Explanation:**
- **SweetStorageHandler** handles loading and saving all our **sweet student data**. It's like our **adorable helper** that keeps everything safe and sound in the **cherry-berry storage**. 🍒

---

## 🍓 **Step 3: Let's Load Our Sweet Student Data with a Filter!** 🍓  
We need to **fetch records** based on certain **sweet conditions**, like finding **Mathematics students**! How fun! 🎉

```csharp
public class SweetStudentManager
{
    private readonly SweetStorageHandler<SweetStudentRecord> sweetStorageHandler = new SweetStorageHandler<SweetStudentRecord>();

    public async Task<IEnumerable<SweetStudentRecord>> LoadSweetStudentRecordsAsync(Func<SweetStudentRecord, bool> filter)
    {
        try
        {
            var sweetStudents = await sweetStorageHandler.RetrieveSweetDataAsync(filter);
            return sweetStudents;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Oops, couldn’t find your sweet students: {ex.Message}");
            return Enumerable.Empty<SweetStudentRecord>();  // Just in case we don’t find anyone 💔
        }
    }
}
```

**Explanation:**
- **LoadSweetStudentRecordsAsync** is all about loading student records **based on a cute filter**. For example, we could filter students who are in **Mathematics**! 🍓📚

---

## 🍒 **Step 4: Sweetly Update Those Scores, Cherry Style!** 🍒  
When a **teacher makes a change**, we need to **update** the student's record in the cutest way possible! 🍒✨

```csharp
public class SweetScoreUpdater
{
    private readonly SweetStorageHandler<SweetStudentRecord> sweetStorageHandler = new SweetStorageHandler<SweetStudentRecord>();

    public async Task UpdateSweetStudentScoreAsync(object selectedRow)
    {
        if (selectedRow is SweetStudentRecord sweetStudent)  // Check if we have a sweet student selected
        {
            var matchingSweetRecords = await sweetStorageHandler.RetrieveSweetDataAsync(record => record.FullName == sweetStudent.FullName && record.Course == sweetStudent.Course);

            var foundRecord = matchingSweetRecords.FirstOrDefault();  // Find our cherry-berry sweetie!

            if (foundRecord is SweetStudentRecord sweetData)
            {
                sweetData.FinalExamScore = sweetStudent.FinalExamScore;  // Update those scores! 🎓
                sweetData.MidtermScore = sweetStudent.MidtermScore;  // Midterm update 🍒
                sweetData.QuizScore = sweetStudent.QuizScore;  // Quiz score update 💖

                // Save the updated sweet data! 🍒
                await sweetStorageHandler.SaveSweetUpdatedDataAsync(matchingSweetRecords, record => record.FullName == sweetStudent.FullName && record.Course == sweetStudent.Course);
            }
        }
    }
}
```

**Explanation:**
- **UpdateSweetStudentScoreAsync** is **super sweet** because it lets us **update a student’s scores**. When a teacher clicks on a student, their scores are **updated and saved back**. 🍒✨

---

## 🎀 **Final Sweet Summary** 🎀  
In this **cherry-berry sweet tutorial**, we:  
🍒 **Loaded student data** from a JSON file!  
🍒 **Found specific students** by their name and course!  
🍒 **Updated their scores** when a teacher made a change!  
🍒 **Saved the updated data** back to the JSON file!  

---

## 🍒 **Before the Update (Sweet JSON Data)** 🍒  
Here’s how the **student data** looked before the update! 🍓✨

```json
[
    { "FullName": "Alice Johnson", "Course": "Mathematics", "FinalExamScore": 80, "MidtermScore": 75, "QuizScore": 70 }
]
```

## 🍒 **After the Update (Sweet JSON Data)** 🍒  
And after the teacher made changes, here’s the **updated data** in our cherry-tastic JSON! 🍒✨

```json
[
    { "FullName": "Alice Johnson", "Course": "Mathematics", "FinalExamScore": 95, "MidtermScore": 90, "QuizScore": 85 }
]
```

---