# 🎂 Birthday Tribute — Cinematic Scroll Website

A scroll-driven, cinematic birthday tribute website. One HTML file. No framework. No build step. Just drop in your media and deploy.

---

## ✨ What's Inside

| Section | Description |
|---|---|
| **Login Gate** | Glassmorphism card over two portrait photos. Wrong answer = shake. Correct = fade into the site. |
| **Hero** | Full-screen video. Name fades out as you scroll. Video scales down cinematically. |
| **Bridge** | Full-screen photo with a centred italic quote and a pink line that draws in. |
| **Moods Journey** | Horizontal scroll through 5 chapters — each with its own layout, colour, and animation. |
| **Precious Moments** | Full-screen video with floating title and caption. |
| **Closing Letter** | Personalised message. Text animates word-by-word. Photo reveals from bottom. |
| **Final Frame** | Full-screen photo with name in large pink text. Floating particles. |

---

## 📁 File Structure

Put everything in one flat folder:

```
your-project/
├── index.html              ← The template (rename to this)
│
├── Login1.jpg              ← Left side of login background (portrait)
├── Login2.jpg              ← Right side of login background (portrait)
│
├── LandingVideo.mp4        ← Hero section video (landscape)
├── LandingPhoto.jpg        ← Final frame background photo
├── Multitudes.jpg          ← Bridge section background photo
│
├── Mood1.mp4               ← Chapter 1 video (landscape)
├── Mood2.mp4               ← Chapter 2 video (full bleed, any ratio)
├── Mood3.mp4               ← Chapter 3 video (landscape)
├── Mood4.mp4               ← Chapter 4 video (portrait / vertical)
├── Mood5.mp4               ← Chapter 5 video (full bleed, any ratio)
│
├── StoryVideo.mp4          ← Precious Moments full-screen video
└── ClosingImage.jpg        ← Photo at the bottom of the letter
```

> ⚠️ File names are **case-sensitive** on Netlify. `Mood1.mp4` ≠ `mood1.mp4`.

---

## 🔧 Customisation Guide

All customisable values are marked with comments in the HTML.  
Search for these tags to find them quickly:

- `✏️ REPLACE` — text content to update
- `🎬 REPLACE` — video file to swap
- `📸 REPLACE` — image file to swap
- `🔧 CUSTOMISE` — section-level settings block

### Step-by-step

**1. Login answers**  
Find this block in the `LOGIN JAVASCRIPT` section:
```js
const correctName = 'hername';   // lowercase, no spaces
const correctDay  = 'Monday';    // must match an <option value>
```
Change both to match your person.

**2. Name & dates**  
Search for `HERO_NAME`, `LETTER_NAME`, `FINAL_NAME`, `FINAL_DATE` and update all four.

**3. Mood chapter titles**  
Each chapter has a `MOOD_TITLE` comment. Update the text inside the `<h3>` tag.

**4. Letter content**  
Find `LETTER_PARA_1`, `LETTER_PARA_2`, `SIGN_OFF`, `SIGN_NAME` and write your message.

**5. Colour palette**  
At the very top of `<style>`, update the CSS variables:
```css
:root {
  --pink:     #f2a7bb;
  --lavender: #c8b8e8;
  --sage:     #9eb89a;
  --dark:     #1a1520;
  --white:    #fdfcfa;
}
```
Changing these five values updates the palette across the entire site instantly.

**6. Chapter layouts**  
Each chapter has a fixed layout style. Match your video orientation:

| Chapter | Expected video | Layout |
|---|---|---|
| Ch1 | Landscape | Text left, video right |
| Ch2 | Any | Full bleed + text bottom-left |
| Ch3 | Landscape | Video left, text right |
| Ch4 | Portrait (vertical) | Text left, video tall-right |
| Ch5 | Any | Full bleed + shimmer text centre-bottom |

---

## 🎬 Video Tips

- **Compress before uploading** — use [HandBrake](https://handbrake.fr) (free) or [clideo.com/compress-video](https://clideo.com/compress-video)
- Target: **under 15 MB per video**, 720p is plenty for web
- All videos autoplay muted. **Click any video to toggle sound.**
- When you scroll away from a video, it auto-mutes.
- Only one video can have sound at a time — clicking a new one mutes the previous.

---

## 🚀 Deploy to Netlify (Free)

### Option A — Drag & Drop (quickest)
1. Go to [netlify.com](https://netlify.com) → sign up free
2. On your dashboard, drag your project folder onto the **"Deploy manually"** zone
3. Done — live in ~30 seconds

### Option B — GitHub (auto-deploy on every save)
1. Push your folder to a **private** GitHub repo
2. On Netlify → **Add new site → Import from GitHub**
3. Select your repo, leave build settings blank, click **Deploy**
4. Every future `git push` auto-redeploys the site

### Clean up your URL
Netlify Dashboard → **Site settings → Change site name** → e.g. `maya-bday`  
Your URL becomes: `maya-bday.netlify.app`

---

## 🔄 Making Changes After Deploy

**With GitHub Desktop (no terminal):**
1. Edit `index.html` or swap a media file in the folder
2. Open GitHub Desktop → write a commit message → click **Commit to main**
3. Click **Push origin**
4. Netlify auto-redeploys in ~30 seconds

**With terminal:**
```bash
git add .
git commit -m "updated letter"
git push
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| HTML / CSS / JS | Everything — single file, no framework |
| [GSAP 3 + ScrollTrigger](https://gsap.com) | All scroll animations |
| [Playfair Display + DM Sans](https://fonts.google.com) | Typography |
| [Netlify](https://netlify.com) | Hosting (free tier) |

---

## 🎨 Colour Palette (default)

| Name | Hex | Used for |
|---|---|---|
| Pink | `#f2a7bb` | Primary accent, names, lines |
| Lavender | `#c8b8e8` | Chapter 1 & 3 & 5 accent |
| Sage | `#9eb89a` | Chapter 4 accent |
| Dark | `#1a1520` | Page background |
| White | `#fdfcfa` | Body text, headings |

---

## 💡 Tips

- The site works on **mobile** — all sections have responsive breakpoints
- The **login is not secure encryption** — it's a fun gate, not a real password system
- If a video doesn't play, check the filename matches exactly (case-sensitive)
- To add more mood chapters, duplicate a chapter block and update the CSS class and JS progress threshold
- To remove a mood chapter, delete the panel div and adjust the JS progress thresholds for the remaining chapters

---

Made with love. One file. Zero dependencies. Just media and heart. 🌸# Birthday-template
