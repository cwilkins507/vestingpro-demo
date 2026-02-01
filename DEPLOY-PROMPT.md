# Claude Code Deployment Prompt

Copy and paste this into Claude Code after opening the project folder:

---

## PROMPT:

```
Deploy this static site to Vercel for free. The site has two HTML files:
- index.html (main workflow app)
- landing.html (marketing page)

Steps:
1. Install Vercel CLI if needed: npm i -g vercel
2. Run: vercel --prod
3. Follow the prompts (link to new project, use default settings)
4. Give me the live URL when done

No server or database needed - it's all static HTML/CSS/JS.
```

---

## Alternative: Deploy to Netlify

```
Deploy this to Netlify for free:
1. Install Netlify CLI: npm i -g netlify-cli  
2. Run: netlify deploy --prod --dir=.
3. Follow prompts to create new site
4. Give me the live URL
```

---

## Alternative: Deploy to GitHub Pages

```
Help me deploy this to GitHub Pages:
1. Create a new GitHub repo called "vestingpro-demo"
2. Push these files to main branch
3. Enable GitHub Pages in repo settings (source: main branch)
4. The site will be live at https://[username].github.io/vestingpro-demo/
```

---

## What You Need

**Required**: 
- The two HTML files (index.html, landing.html)

**NOT Required**:
- No server (Flask/Node)
- No database
- No build step
- No dependencies

The sample data is hardcoded in the JavaScript. Everything runs in the browser.
