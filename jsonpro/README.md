# JSONPro — Developer Tools

Free online JSON tools and developer utilities. Built as static HTML — no framework, no build step, instant Vercel deployment.

## Tools included

| Tool | File | Traffic target |
|------|------|---------------|
| JSON Formatter | `json-formatter.html` | ~300K/mo |
| JSON to CSV | `json-to-csv.html` | ~110K/mo |
| CSV to JSON | `csv-to-json.html` | ~90K/mo |
| JSON to YAML | `json-to-yaml.html` | ~50K/mo |
| YAML to JSON | `yaml-to-json.html` | ~40K/mo |
| Base64 Encode/Decode | `base64-encode.html` | ~130K/mo |
| Unix Timestamp | `unix-timestamp.html` | ~50K/mo |

## Deploy to Vercel via GitHub

### Step 1 — Push to GitHub
```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/YOUR_USERNAME/jsonpro.git
git push -u origin main
```

### Step 2 — Connect to Vercel
1. Go to [vercel.com](https://vercel.com) → New Project
2. Import your GitHub repo
3. Framework preset: **Other** (static)
4. Build command: *(leave empty)*
5. Output directory: *(leave empty or `.`)*
6. Click Deploy

### Step 3 — Add custom domain
1. Vercel dashboard → your project → Settings → Domains
2. Add `jsonpro.com` and `www.jsonpro.com`
3. Update DNS at your registrar to point to Vercel

## Using Claude Code for deployment

```bash
# Install Claude Code if not already
npm install -g @anthropic-ai/claude-code

# In this project directory
claude
```

Then tell Claude Code:
- "Push this project to GitHub and deploy to Vercel"
- "Add AdSense to every page with publisher ID ca-pub-9119957000963306"
- "Add a new tool page for URL encoder/decoder"

## AdSense setup

Replace `<div class="ad-unit">Advertisement</div>` in each page with your actual AdSense unit code. Your publisher ID: `ca-pub-9119957000963306`

## Adding new tool pages

Each tool follows the same template:
1. Copy any existing tool page
2. Update the `<title>`, `<meta name="description">`, and `<link rel="canonical">`
3. Update the H1 and description
4. Replace the JS logic
5. Update the related tools section
6. Update the active nav link

## Project structure

```
jsonpro/
├── index.html          # Homepage
├── shared.css          # All shared styles (Apple design system)
├── json-formatter.html
├── json-to-csv.html
├── csv-to-json.html
├── json-to-yaml.html
├── yaml-to-json.html
├── base64-encode.html
├── unix-timestamp.html
└── vercel.json         # Clean URLs config
```
