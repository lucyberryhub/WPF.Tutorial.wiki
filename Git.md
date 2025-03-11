## 🍓 **Git Tutorial!** 🍓

🌟 Today, we’re going to learn how to do rebasing, amending commits, cleaning up your repository, and force pushing changes — all with a little cherry magic! 🍒✨

---

### **1. Setting Your Safe Directory in Git**

Before we start, let’s make sure Git knows that you’re working in a safe directory! 😇 This step is important to avoid warnings in your terminal. 🧸

- Run this command to allow Git to safely work anywhere:

```bash
git config --global --add safe.directory "*"
```

Now, Git will know that you’re working in a safe environment! 🌸

---

### **2. Rebasing with Git: Editing Commits**

Want to go back in time and change something you wrote in your Git history? 🌟 You can **rebase** to edit your commits! Let’s do it together step by step! 💖

1. **Start the rebase**:
   Type this command to open up your commit history:

   ```bash
   git rebase -i --root
   ```

2. **Enter Insert Mode**:
   Now, Git will open the commit history. To edit, press `i` to enter *INSERT mode*! 🎀

3. **Change `pick` to `reword`**:
   Find the commit you want to edit and change the word `pick` to `reword`. Like this:

   ```bash
   reword <commit-hash> <commit-message>
   ```

   This will allow you to change the message of that commit! 🌸✨

4. **Exit Insert Mode**:
   After editing, press the `ESC` key to exit *INSERT mode*. 💕

5. **Save and Quit**:
   Now, to save your changes and close the editor, type `:wq` and press `Enter`. 📝

6. **Continue the rebase**:
   After saving, Git will pause and ask if you’re ready to finish the rebase. To continue, type this:

   ```bash
   git rebase --continue
   ```

7. **Force Push the Changes**:
   Once the rebase is finished, we need to push the changes! But since we edited history, we need to **force push** to update the remote branch:

   ```bash
   git push origin <branch-name> --force
   ```

   (Replace `<branch-name>` with your actual branch name, like `main` or `feature-branch`.)

---

### **3. Resetting and Amending Your Commit**

Sometimes, you need to reset your commits or change a commit message. 🍒 Let’s do that now! 💖

1. **Soft Reset**:
   This command will allow you to move to a previous commit and keep your changes:

   ```bash
   git reset --soft <commit-hash>
   ```

   (Replace `<commit-hash>` with the ID of the commit you want to go back to.)

2. **Amend the Commit**:
   Now, let’s edit your commit message:

   ```bash
   git commit --amend -m "New commit message"
   ```

3. **Force Push**:
   After amending the commit, don’t forget to force push:

   ```bash
   git push origin <branch-name> --force
   ```

---

### **4. Fixing Missing Objects in Git**

If you ever run into missing objects in your repository, don’t worry! We can fix that with some **cherry berry magic**! 🍒✨

1. **Run Git fsck**:
   This command will check the integrity of your repository and make sure there are no missing objects:

   ```bash
   git fsck --full
   ```

2. **Run Git GC (Garbage Collection)**:
   To clean up unnecessary files and optimize your repository:

   ```bash
   git gc --prune=now
   ```

---

### **5. Packing and Cleaning Up Your Git Repository**

Keep your repository nice and tidy! Here’s how to **pack** and **clean** up the files:

1. **Expire Old Reflog Entries**:
   To remove old references:

   ```bash
   git reflog expire --expire=now --all
   ```

2. **Run Git GC Again**:
   Clean up all the unnecessary files and optimize your repo again:

   ```bash
   git gc --prune=now
   ```

3. **Repack the Repository**:
   Pack up all the objects in the repository to make it more efficient:

   ```bash
   git repack -A -d
   ```

4. **Check for Errors Again**:
   Finally, make sure everything is working fine:

   ```bash
   git fsck --full
   ```

---

### **6. Handling Unrelated Histories (Git Pull)**

Sometimes, when you're trying to pull changes, you might get an error about unrelated histories. 🍓 Don’t worry! You can fix it like a pro! 💕

- To pull changes from the main branch while allowing unrelated histories:

```bash
git pull origin main --allow-unrelated-histories
```

---

### 🌸 **Cherry Berry Recap!** 🌸

Here’s a super quick recap of all the steps! 🍒

1. **Setting the Safe Directory**:

   ```bash
   git config --global --add safe.directory "*"
   ```

2. **Rebase Your Commits**:
   ```bash
   git rebase -i --root
   ```

   - Change `pick` to `reword` and edit your commit message! 💖
   - Save and quit with `:wq` 🎀
   - Continue with `git rebase --continue`
   - Force push with `git push origin <branch-name> --force`

3. **Reset and Amend Your Commit**:

   ```bash
   git reset --soft <commit-hash>
   git commit --amend -m "New commit message"
   git push origin <branch-name> --force
   ```

4. **Fix Missing Objects**:

   ```bash
   git fsck --full
   git gc --prune=now
   ```

5. **Clean Up Your Repository**:

   ```bash
   git reflog expire --expire=now --all
   git gc --prune=now
   git repack -A -d
   git fsck --full
   ```

6. **Pull Unrelated Histories**:

   ```bash
   git pull origin main --allow-unrelated-histories
   ```
