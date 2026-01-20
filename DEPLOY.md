# Skill Creator Web v2 Deployment

## Deployment Checklist

### 1. Verify Files
- [ ] `index.html` exists and opens locally
- [ ] `css/style.css` is linked correctly
- [ ] `netlify.toml` or `vercel.json` is present

### 2. Deployment Options

#### Option A: Netlify Drop (Manual)
1. Visit [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `skill-creator-web-v2` folder into the browser window.
3. Wait for the random URL (e.g., `https://agitated-darwin-12345.netlify.app`).

#### Option B: Surge (Command Line)
Surge is a free CLI hosting provider.
1. Open Terminal.
2. Run: `cd /Users/chris/skill-creator-web-v2`
3. Run: `npx surge ./`
4. Enter your email and a password (first time only).
5. Press Enter to accept the domain.

#### Option C: Vercel CLI
1. Run: `npx vercel`
2. Follow prompts:
   - Set up and deploy? [Y]
   - Which scope? [Select your account]
   - Link to existing project? [N]
   - Project name? [Enter]
   - In which directory? [./]
   - Want to modify settings? [N]

## Project Structure
.
├── css/
│   └── style.css
├── index.html
├── netlify.toml
├── vercel.json
└── DEPLOY.md
