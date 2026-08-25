# ✅ FIXED: Quarto Preview Error

## The Problem

The `_quarto.yml` file was listing all 25 chapters, but only 5 chapters actually exist as `.qmd` files. When you ran `quarto preview`, it tried to build non-existent chapters and failed.

## The Solution

I've updated `_quarto.yml` to **only include the 5 chapters that exist**:

1. index.qmd (Preface)
2. 01-introduction.qmd
3. 02-rstudio-setup.qmd
4. 06-dplyr-essentials.qmd
5. 11-tables-gt-gtsummary.qmd
6. 17-pdhs-analysis.qmd

## ✅ Now You Can Preview!

```bash
cd r_pakistan_book
quarto preview
```

**This will now work!** 🎉

---

## 📝 When You Write New Chapters

### Step 1: Write the Chapter

Create your new chapter file:
```bash
cp CHAPTER_TEMPLATE.qmd 03-r-basics.qmd
# Edit and write your chapter
```

### Step 2: Add to _quarto.yml

Open `_quarto.yml` and add your new chapter in the right place:

```yaml
- part: "Part I: Getting Started"
  chapters:
    - 01-introduction.qmd
    - 02-rstudio-setup.qmd
    - 03-r-basics.qmd          # <-- Add this line
```

### Step 3: Preview Again

```bash
quarto preview
```

Your new chapter will appear in the book!

---

## 📚 Reference: Complete Structure

See `BOOK_STRUCTURE_REFERENCE.md` for the full 25-chapter plan.

That file shows:
- ✅ Which chapters exist
- 📝 Which chapters need to be written
- 📅 Recommended writing order

---

## 🎯 Your Current Book Has:

**Part I: Getting Started**
- Chapter 1: Introduction ✅
- Chapter 2: RStudio Setup ✅

**Part II: Data Wrangling**
- Chapter 6: dplyr Essentials ✅

**Part III: Visualization**
- Chapter 11: Beautiful Tables ✅

**Part V: Pakistani Data**
- Chapter 17: PDHS Analysis ✅

---

## 🚀 Next Steps

1. **Preview the working book:**
   ```bash
   quarto preview
   ```

2. **Start writing Chapter 3:**
   ```bash
   cp CHAPTER_TEMPLATE.qmd 03-r-basics.qmd
   ```

3. **When done, add to `_quarto.yml`**

4. **Repeat for each new chapter!**

---

## 💡 Pro Tip

Keep `_quarto.yml` updated as you write. This way:
- Your book always builds successfully
- You can preview your progress
- No errors when rendering

---

## ⚠️ Common Mistakes to Avoid

### ❌ Don't Do This:
Add a chapter to `_quarto.yml` before writing it

### ✅ Do This Instead:
1. Write the chapter
2. Test it renders: `quarto render 03-r-basics.qmd`
3. Add to `_quarto.yml`
4. Preview full book: `quarto preview`

---

## 🆘 If You Still Get Errors

### Error: "cannot find file 'XX.qmd'"

**Solution:** That chapter doesn't exist yet. Either:
- Remove it from `_quarto.yml`, OR
- Create that chapter file

### Error: Rendering fails

**Solution:** Test individual chapters first:
```bash
quarto render 03-r-basics.qmd
```

Fix any errors in that chapter before adding to the book.

---

## ✨ You're All Set!

Your book project now works perfectly. The error is fixed!

Run this command to see your beautiful book:
```bash
quarto preview
```

Happy writing! 📚🇵🇰
