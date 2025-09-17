# Final Project: Portfolio Website (Data-Driven)

## What You Will Build

You will create **your own portfolio website**.  
The portfolio must look like a real CV/resume webpage.  
It will show your **profile, work experience, education, skills, projects, hobbies, and more**.  

⚠️ **Important rule**:  

All the information (your name, jobs, education, etc.) must come from a **JSON file** (`/data/profile.json`).  
This means: you cannot hard-code text directly in your HTML. You will use JavaScript later to load the JSON and display it.  



## Sections Your Page Must Contain
Your website must display all of these sections (in any design you like):

1. **Header / Hero**  
   - Profile photo  
   - Full name  
   - Role (e.g., "Full-Stack Designer")  
   - Short summary (1–2 sentences)

2. **Personal Details**  
   - Email  
   - Website  
   - Phone  
   - Address  

3. **Socials**  
   - Instagram, Twitter, LinkedIn, etc. (with clickable links)

4. **Languages**  
   - Each language + proficiency level

5. **Hobbies**  
   - A simple list of hobbies

6. **Experience**  
   - Each job must show: company, role, location, start and end dates, short summary, and highlights (bullet points)

7. **Education**  
   - Institution, degree, location, and dates

8. **Projects**  
   - At least one project with image, title, short description, tags, and links

9. **Skills**  
   - Displayed as tags or badges

10. **Courses**  
   - Course title, provider, start and end dates, and optional certificate link


## Folder Structure
Set up your project like this:

```cmd

/ (project root)
│ index.html
│ styles.css
│ app.js
│ README.md
└─ data/
└─ profile.json
└─ assets/
├─ profile.jpg
├─ logos/…
├─ icons/…
└─ projects/…

```

- `index.html` → your main webpage  
- `styles.css` → your CSS styling  
- `app.js` → your JavaScript (to load JSON and build the sections)  
- `profile.json` → provided data file (do not edit keys or values)  
- `assets/` → your images and icons  



## Basic HTML Template
Here is the **HTML starter file** you must use.  
Do not write your text inside these sections.  
Instead, only keep the `<section>` containers with IDs.  

Later, JavaScript will fill each section with the correct data from JSON.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>My Portfolio</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <!-- Hero Section -->
  <header id="hero"></header>

  <main id="content">
    <!-- Sidebar (Personal info, socials, languages, hobbies) -->
    <aside id="sidebar">
      <section id="personal"></section>
      <section id="socials"></section>
      <section id="languages"></section>
      <section id="hobbies"></section>
    </aside>

    <!-- Main Sections -->
    <section id="experience"></section>
    <section id="education"></section>
    <section id="projects"></section>
    <section id="skills"></section>
    <section id="courses"></section>
  </main>

  <!-- Footer -->
  <footer id="site-footer"></footer>

  <!-- JavaScript file -->
  <script src="app.js" defer></script>
</body>
</html>
```




## Rules You Must Follow
1. No hard-coding text in HTML
 - All content comes from profile.json via JavaScript.
2. Do not change the JSON keys
 - You will receive profile.json.
 - You must use it exactly as given.
3. Responsive layout
 - Your website must look good on mobile (phone), tablet, and desktop.
4. Semantic HTML
 - Use correct elements `(<header>, <main>, <section>, <footer>)`.
 - Do not put everything in `<div>` tags only.
5. Accessibility
 - All images must have alt text from the JSON file.
 - Links must have clear text.
6. Deployment
 - Publish your site on GitHub Pages, Netlify, or another free static host.
 - Share the live link in your README.


## What You Will Learn

 - By completing this project you will practice:
 - How to use a JSON file as a data source
 - How to load and display content with JavaScript
 - How to structure a webpage with semantic HTML
 - How to style a page with CSS
 - How to make a site responsive and accessible
 - How to deploy a site to the web



Extra Ideas (Optional)
Add a light/dark theme toggle
Smooth scrolling navigation
A print-friendly “CV mode”



👉 That’s it. Follow these instructions, use the JSON provided, and focus on making your design unique.