# 📁 SOUMYARANJAN SAHOO — Blog System
## Complete File Structure & Hosting Guide

---

## 📂 Files You Received

```
your-portfolio/
├── index.html              ← Your existing portfolio (unchanged)
├── blog.html               ← Blog listing page (NEW)
├── post.html               ← Single post reader (NEW)
├── posts.json              ← All post metadata (NEW — EDIT THIS)
└── posts/                  ← Folder for article content (NEW)
    ├── melanoma-efficientnet-deep-dive.md
    ├── fpga-cnn-acceleration.md
    ├── fintech-jwt-flask.md
    └── from-btech-to-book-author.md
```

---

## 🚀 Hosting on GitHub Pages (Free)

### Step 1 — Add files to your repository
Drop all files into your GitHub repo root (same folder as index.html).
Create a `posts/` subfolder and put the `.md` files inside.

### Step 2 — Enable GitHub Pages
- Go to: Repo Settings → Pages → Source → main branch → / (root) → Save
- Your blog will be live at: `https://yourusername.github.io/your-repo/blog.html`

### Step 3 — Update the navbar in index.html
Add this line to your navbar in index.html:
```html
<a href="./blog.html" class="nav-link text-gray-300 hover:text-[#00e5ff] transition-colors font-medium">Blog</a>
```

---

## ✍️ How to Write a New Blog Post

### Step 1 — Add metadata to posts.json
Open `posts.json` and add a new entry at the TOP of the array:

```json
{
  "id": "my-new-post-slug",
  "title": "Your Post Title Here",
  "date": "2026-04-15",
  "tags": ["Tag1", "Tag2", "Tag3"],
  "category": "technical",
  "excerpt": "A one-paragraph summary of what this post covers.",
  "readTime": "7 min",
  "featured": false,
  "accentColor": "#00e5ff"
}
```

**Categories:** `technical` | `motivation` | `research` | `fintech`
**accentColor options:** `#00e5ff` (cyan) | `#ff00c1` (pink) | `#ffd700` (gold) | `#a855f7` (purple)
**featured:** Set to `true` for ONE post — it becomes the hero on the blog page

### Step 2 — Write the article in Markdown
Create a new file: `posts/my-new-post-slug.md`

The filename must exactly match the `id` field in posts.json.

Write your post in standard Markdown:
```markdown
# Your Title

> A pull quote or TL;DR blockquote

## Section Heading

Your content here...

### Subsection

Code example:
```python
print("hello world")
```

| Column 1 | Column 2 |
|----------|----------|
| Data     | Data     |
```

### Step 3 — Push to GitHub
```bash
git add .
git commit -m "Add new blog post: your post title"
git push
```
Done. Your post is live in ~30 seconds.

---

## 🎨 Customization Guide

### Change the author photo
Replace `PROFILE.jpg` in your root folder. It's used in:
- blog.html (newsletter section)  
- post.html (author sidebar)

### Add a new category
1. In `posts.json`, add `"category": "newcategory"` to any post
2. In `blog.html`, add a filter button:
   ```html
   <button class="filter-btn" data-filter="newcategory">New Category</button>
   ```
3. In `blog.html` CSS, add a color class:
   ```css
   .cat-newcategory { background: rgba(34,197,94,0.12); color: #22c55e; }
   ```

### Change the newsletter form endpoint
In both `blog.html` and `post.html`, find `formspree.io/f/mblpqowg` and replace with your own Formspree form ID.

---

## 📬 Newsletter (Optional Upgrade)

For a real newsletter with subscriber management, replace Formspree with:
- **Buttondown** (buttondown.email) — free up to 100 subscribers, markdown emails
- **Resend** — developer-friendly, free tier generous

---

## 🔧 Adding More Posts Without .md Files

If you haven't written the full article yet, just add the metadata to `posts.json`.
The post.html template will show a "Coming Soon" placeholder automatically.
This lets you build out your content library gradually.

---

## 📊 Analytics (Optional)

Add this to the `<head>` of both blog.html and post.html:
```html
<!-- Umami (free, privacy-friendly, self-host or cloud) -->
<script async src="https://analytics.umami.is/script.js" data-website-id="YOUR-ID"></script>
```

---

Built with: Tailwind CDN · Space Mono · Syne · Lora · Marked.js · Highlight.js
