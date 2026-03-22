# EduNest — Static E-Learning Website

A fully static, responsive e-learning website built with HTML5, CSS3, JavaScript, XML, and XSD. Deployed via GitHub Pages.

## 📁 Project Structure

```
edunest/
├── index.html          ← Home page (hero, features, courses, testimonials)
├── courses.html        ← Courses listing with filter + search
├── course-details.html ← Detailed single course page with curriculum
├── register.html       ← Register & Login with full JS validation
├── contact.html        ← Contact info + inquiry form with validation
├── styles.css          ← External stylesheet (all pages)
├── courses.xml         ← XML data store for all 9 courses
├── courses.xsd         ← XSD schema to validate courses.xml
└── README.md           ← This file
```

## ✨ Features

### Part 1 — HTML Pages
| Page | Contents |
|---|---|
| **Home** (`index.html`) | Hero banner, navigation, stats, features grid, course cards, testimonials, CTA |
| **Courses** (`courses.html`) | 9 course cards (title, instructor, price, ratings), category filter chips, live search |
| **Course Details** (`course-details.html`) | Description, instructor bio, curriculum accordion, enroll card with price |
| **Register/Login** (`register.html`) | Dual-tab auth form with full JS validation, password strength meter |
| **Contact** (`contact.html`) | Address, email, phone, inquiry form with validation, FAQ accordion |

### Part 2 — CSS (styles.css)
- External stylesheet with CSS custom properties (variables)
- Playfair Display + DM Sans typography
- Dark navy + gold colour scheme
- Hover effects on all buttons, cards, and links
- CSS Grid layout system throughout
- Responsive design — mobile nav, single-column stacking
- Animations: `fadeUp`, `float`, `pulse` keyframes

### Part 3 — XML / XSD
- `courses.xml` — 9 structured course entries with pricing, ratings, instructor, duration, tags
- `courses.xsd` — Full schema with:
  - Controlled vocabulary enumerations (category, level, currency)
  - Custom pattern restrictions (CourseID: `C\d{3}`, email regex)
  - Decimal range validation for rating scores (0.0–5.0)
  - Required attributes and optional elements

## 🚀 Deploying to GitHub Pages

### Step 1 — Create GitHub account
1. Go to [github.com](https://github.com) and sign up (or log in)

### Step 2 — Create a new repository
1. Click **+** → **New repository**
2. Name it `edunest` (or any name you like)
3. Set visibility to **Public**
4. Click **Create repository**

### Step 3 — Upload project files
**Option A — via GitHub web UI (easiest)**
1. On your new repo page, click **Add file** → **Upload files**
2. Drag and drop all project files:
   - `index.html`, `courses.html`, `course-details.html`, `register.html`, `contact.html`
   - `styles.css`
   - `courses.xml`, `courses.xsd`
   - `README.md`
3. Write a commit message, click **Commit changes**

**Option B — via Git CLI**
```bash
git clone https://github.com/YOUR_USERNAME/edunest.git
cd edunest
# Copy all project files into this folder
git add .
git commit -m "Initial commit: EduNest static website"
git push origin main
```

### Step 4 — Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Select branch: **main** | folder: **/ (root)**
4. Click **Save**
5. Wait ~1 minute, then your site is live at:
   ```
   https://YOUR_USERNAME.github.io/edunest/
   ```

### Step 5 — Validate XML (optional but recommended)
```bash
# Install xmllint (Linux / macOS)
sudo apt-get install libxml2-utils   # Ubuntu/Debian
brew install libxml2                 # macOS

# Validate
xmllint --noout --schema courses.xsd courses.xml
# Output: courses.xml validates
```

## 🎨 Design Choices
- **Color palette**: Deep navy (`#0b0f1a`) + gold (`#e8b44a`) + blue accent (`#4f8ef7`)
- **Typography**: Playfair Display (serif, headings) + DM Sans (sans-serif, body)
- **Cards**: Glassmorphism-inspired with backdrop blur and border highlights on hover
- **Animations**: Subtle keyframe animations for hero entrance, floating cards, and pulse effects

## 📋 Validation Checklist
- [x] HTML5 semantic markup (`<nav>`, `<section>`, `<footer>`, `<details>`)
- [x] External CSS only — no inline styles (except SVG colours)
- [x] JavaScript form validation (Register, Login, Contact)
- [x] XML well-formed + XSD schema defined
- [x] Responsive design (mobile-first breakpoints)
- [x] Hover effects on all interactive elements
- [x] CSS Grid used for layout (courses grid, footer, form rows)

---
*Built as part of Web Technologies coursework (CO1, CO2 | BL6)*
