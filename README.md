# Abhishek Mitra - Personal Portfolio (Static Site)

A portfolio static website highlighting key brands, achievements, research publications, and career milestones for **Abhishek Mitra** (Founder, AI Research Engineer).

Built for **1-click GitHub Pages deployment** with **zero build step** (pure modern HTML5, Tailwind CSS via CDN, Lucide Icons, and vanilla JavaScript).

---

## 🚀 How to Deploy on GitHub Pages (Step-by-Step)

### Option A: Using Git CLI

1. **Initialize Git in this folder**:
   ```bash
   cd c:\Users\Dell\Downloads\personalsite
   git init
   git add .
   git commit -m "feat: initial portfolio release"
   ```

2. **Create a new repository on GitHub**:
   - Go to [github.com/new](https://github.com/new)
   - Repository name: `personalsite` (or `yourusername.github.io` for a root user domain)
   - Choose **Public**
   - Leave "Initialize with README" unchecked

3. **Link and push**:
   ```bash
   git branch -M main
   git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/personalsite.git
   git push -u origin main
   ```

4. **Enable GitHub Pages**:
   - Go to your repo on GitHub: **Settings** &rarr; **Pages** (under Code and automation)
   - Under **Build and deployment**:
     - **Source**: `Deploy from a branch`
     - **Branch**: `main` &bull; `/ (root)`
   - Click **Save**.
   - Your site will be live at `https://<YOUR-GITHUB-USERNAME>.github.io/personalsite/` in ~60 seconds!

---

### Option B: Drag-and-Drop via GitHub Web Interface

1. Go to [github.com/new](https://github.com/new) and create a public repository.
2. Click **"uploading an existing file"**.
3. Drag and drop `index.html`, `style.css`, and `script.js` from this folder.
4. Commit changes.
5. Go to **Settings** &rarr; **Pages** &rarr; choose `main` branch &rarr; click **Save**.

---

## 🛠 Customizing Your Details

- **Email Address**: Open `index.html` and replace `mitra.abhishek@example.com` with your preferred contact email.
- **LinkedIn Link**: Open `index.html` and replace `https://linkedin.com` with your exact LinkedIn profile URL (e.g. `https://linkedin.com/in/abhishek-mitra-...`).
- **Gaming Venture**: Once your stealth venture is ready for public announcement, update the "Stealth Startup" title and links in `index.html`.

---

## 🌟 Highlights Featured

- **Prominent Brands**: Bain & Company, Pegasystems, IIT Jammu, Manipal, The Thiel Foundation, Intel ISEF, DeepLearning.AI.
- **Top Honors**:
  - Thiel Fellowship R2 Semi-finalist & Summit Invitee (2015)
  - Intel ISEF Finalist (Team India, Los Angeles 2014)
  - AngelHack Winner (Manipal 2017)
- **Research & Certifications**:
  - Peer-reviewed publication in *Jangjeon Mathematical Society* (Plateaued Boolean functions & Hadamard matrices)
  - DeepLearning.AI Post-training of LLMs & Pretraining LLMs credentials
