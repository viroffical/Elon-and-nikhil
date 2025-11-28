# Ask Elon (via Nikhil) - Complete Website Specification

> **Last Updated:** November 28, 2025
> **Status:** Ready for Development
> **Version:** 1.0

---

## 📋 Table of Contents

1. [Concept & Positioning](#1-concept--positioning)
2. [Overall Page Layout](#2-overall-page-layout)
3. [Design Language](#3-design-language)
4. [Header / Navigation](#4-header--navigation)
5. [Hero Section](#5-hero-section)
6. [Question Builder Module](#6-question-builder-module)
7. [Generating State](#7-generating-state)
8. [Video Result State](#8-video-result-state)
9. [Trending / Example Gallery](#9-trending--example-gallery)
10. [How It Works Section](#10-how-it-works-section)
11. [FAQ & Disclaimer](#11-faq--disclaimer)
12. [Footer](#12-footer)
13. [Microcopy & Interactions](#13-microcopy--interactions)
14. [Technical Implementation Guide](#14-technical-implementation-guide)

---

## 1. Concept & Positioning

### Working Name
**"Ask Elon (via Nikhil)"**

### Tagline
**"You ask. He asks. Elon answers – in AI."**

### One-Liner Explanation
A playful AI experience where anyone can type a question and generate a short video where **Nikhil Kamath asks Elon Musk your question** (or the reverse), and Elon replies — all under 60 seconds, ready to share on X, Instagram, and more.

### Core User Actions

1. **Choose who asks whom**
   - Option A: *"Nikhil asks Elon"*
   - Option B: *"Elon asks Nikhil"*

2. **Type your question**

3. **Pick tone** (serious / curious / funny / sassy)

4. **Generate video**

5. **Share to socials**

### Target Experience
- **Duration:** Under 60 seconds per video
- **Platform:** Single-page web application
- **Mobile-first:** Fully responsive design
- **Sharing:** X (Twitter), Instagram, direct download, link copying

---

## 2. Overall Page Layout

### Page Structure (Single-Page App)

**Top-to-Bottom Flow:**

1. **Sticky Header / Nav**
2. **Hero Section** (big hook + "Start asking" CTA)
3. **Question Builder Module** (the main tool)
4. **Video Result Area** (appears after generation)
5. **Trending Questions / Example Gallery**
6. **"How It Works" Section**
7. **FAQ + Safety / Disclaimer**
8. **Footer**

### Responsive Behavior
- **Mobile-first** design approach
- **Desktop:** Two-column layouts where applicable
- **Mobile:** Stacked, vertical layouts
- **Tablet:** Adaptive middle ground

### Design Philosophy
- Clean, cinematic aesthetic
- Mix of "crypto × Tesla × Zerodha" vibes
- **Dark mode** base with **neon accents**
- Minimal clutter, high focus on core tool

---

## 3. Design Language

### Color Palette

```
Background (Dark Base):
- Primary: #050509 to #0A0A0F (deep charcoal/near black)

Accent Colors:
- Primary Accent: Electric cyan/teal (buttons & highlights)
  Suggested: #00E5FF, #00BCD4
- Secondary Accent: Warm orange/gradient (Zerodha/India vibe)
  Suggested: #FF6B35, #F77F00

Text:
- Primary: #FFFFFF (white)
- Secondary: #B0B0B0 to #D0D0D0 (light gray)
- Muted: #808080 (gray)

Status Colors:
- Success: #00C853 (green)
- Error: #FF3D00 (red)
- Warning: #FFC107 (amber)
```

### Typography

**Heading Font Style:**
- Bold, modern, slightly condensed
- Recommended: Space Grotesk, Inter, DM Sans, or similar
- Weights: 600 (Semi-bold), 700 (Bold)

**Body Font Style:**
- Clean sans-serif, comfortable reading
- Recommended: Inter, system-ui, or similar
- Weights: 400 (Regular), 500 (Medium)

**Font Sizes (Responsive):**
```
H1 (Hero): 48px desktop / 32px mobile
H2 (Section): 36px desktop / 28px mobile
H3 (Card Title): 24px desktop / 20px mobile
Body: 16px desktop / 14px mobile
Small: 14px desktop / 12px mobile
Tiny: 12px desktop / 11px mobile
```

### Visual Style Elements

**Cards & Panels:**
- Soft glassmorphism effect
- Subtle blur: `backdrop-filter: blur(10px)`
- Semi-transparent: `rgba(255, 255, 255, 0.05)`
- Border: 1px solid rgba(255, 255, 255, 0.1)

**Corner Radius:**
- Cards: 16–20px
- Buttons: 12px
- Small elements: 8px

**Shadows:**
- Light drop shadows
- Example: `box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4)`

**Spacing System:**
```
XS: 4px
SM: 8px
MD: 16px
LG: 24px
XL: 32px
2XL: 48px
3XL: 64px
```

---

## 4. Header / Navigation

### Elements

**Left Side:**
- Logo or wordmark: `AskElon` or `AskElon.ai`
- Logo styling: Bold, accent color or gradient

**Right Side:**
- Link: `How it works` (smooth scroll to section)
- Link: `FAQ` (smooth scroll to section)
- Button: **"Start Asking"** (primary CTA, scrolls to Question Builder)

### Behavior

**Desktop:**
- Sticky on scroll
- Slightly transparent over hero background
- Blur effect: `backdrop-filter: blur(8px)`
- Height: ~70px

**Mobile:**
- Collapsible hamburger menu
- Full-screen overlay menu on open
- Smooth transitions

### Styling

```css
Header {
  position: sticky;
  top: 0;
  z-index: 1000;
  background: rgba(5, 5, 9, 0.8);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

Nav Links {
  color: #D0D0D0;
  hover: accent color;
  transition: 0.2s ease;
}

CTA Button {
  background: linear-gradient(accent colors);
  padding: 12px 24px;
  border-radius: 12px;
}
```

---

## 5. Hero Section

### Goal
Instantly explain the experience and drive users to the tool.

### Layout

**Desktop:**
- Two-column layout (60/40 split)
- Left: Copy + CTAs
- Right: Mock video frame preview

**Mobile:**
- Stacked vertically
- Copy first, visual second

### Content

**Headline:**
```
"Ask Elon Musk a question – through Nikhil Kamath."
```

**Subheadline:**
```
Type your question and generate an AI video where Nikhil asks Elon on your behalf.
Short, shareable, and completely unrealistically fun.
```

**Primary CTA:**
- Button text: **"Start asking"**
- Action: Smooth scroll to Question Builder section
- Style: Large, prominent, gradient background

**Secondary CTA (optional):**
- Link text: `Watch an example`
- Action: Opens sample video in lightbox or scrolls to Examples
- Style: Text link with underline on hover

### Hero Background

**Visual Elements:**
- Dark gradient base
- Faint animated elements:
  - Waveform patterns
  - Abstract neural network lines
  - Floating particles (subtle)
  - Pulsating neon ring (optional)
- Silhouettes of Elon/Nikhil (very subtle, low opacity)

**Animation:**
- Subtle, slow movements
- No distraction from copy
- Performance-optimized (CSS animations, not heavy JS)

---

## 6. Question Builder Module

**This is the CORE of the entire experience.**

### Layout Overview

**Desktop:**
- Centered card (max-width: 1200px)
- Two-column internal layout:
  - Left (60%): Form controls
  - Right (40%): Live preview

**Mobile:**
- Single column, stacked
- Form → Preview

### Card Styling

```css
Card {
  background: glassmorphism;
  padding: 48px (desktop) / 24px (mobile);
  border-radius: 20px;
  box-shadow: large;
  max-width: 1200px;
  margin: 0 auto;
}
```

### Card Header

**Title:**
```
"Create your AI Q&A video"
```

**Step Indicator (small, top-right):**
```
Step 1 of 2 – Ask your question
```
(Changes to `Step 2 of 2 – Share your video` after generation)

---

### 6.1. Form Fields (Left Side)

#### (1) Toggle: Who asks whom?

**Label:**
```
"Pick your combo"
```

**Options (Pill buttons or toggle):**
- `Nikhil asks Elon` (default selected)
- `Elon asks Nikhil`

**Visual:**
- Show mini avatars or icons for each person
- Selected state: Filled background with accent color
- Unselected state: Transparent with border

**Spacing:** 24px below

---

#### (2) Input: Your Question

**Label:**
```
"What do you want them to ask?"
```

**Element:**
- Multiline textarea (auto-expanding, 2–3 lines visible initially)
- Max height: 150px

**Placeholder:**
```
"Elon, what's the one decision that changed your life?"
```

**Helper Text (below input, small gray):**
```
Keep it under 160 characters. No hate, abuse, or harmful content.
```

**Character Counter:**
- Position: Bottom-right of textarea
- Format: `0 / 200`
- Color: Gray normally, red when approaching/exceeding limit

**Validation:**
- Min length: 10 characters
- Max length: 200-250 characters
- No hate speech, abusive language (can be backend-validated)

**Spacing:** 24px below

---

#### (3) Tone Selector

**Label:**
```
"Tone of the conversation"
```

**Options (Radio pills):**
- `Serious`
- `Curious`
- `Funny`
- `Sassy`

**Visual:**
- Pills in a row (wrap on mobile)
- Selected: Accent background
- Each pill can have a small emoji/icon

**Helper Text:**
```
This affects how the answer is phrased in the video.
```

**Spacing:** 24px below

---

#### (4) Duration Slider

**Label:**
```
"How long should the answer be?"
```

**Slider:**
- Min: 10 seconds
- Default: 30 seconds
- Max: 60 seconds
- Step: 5 seconds

**Visual:**
- Show current value above/beside slider: `30s`
- Accent color for filled track
- Labels at min/max positions

**Helper Text:**
```
Shorter answers generate faster and are easier to share.
```

**Spacing:** 24px below

---

#### (5) Email Input (Optional)

**Label:**
```
"Where should we email your video? (Optional)"
```

**Input:**
- Type: email
- Placeholder: `you@example.com`

**Note:**
- This is truly optional
- Can be hidden by default, revealed by "Email me instead" toggle

**Spacing:** 16px below

---

#### (6) Agreement Checkbox

**Text:**
```
☐ I understand this is an AI-generated parody and not an official video
  from Elon Musk or Nikhil Kamath.
```

**Link:**
- "AI-generated parody" should link to FAQ section or open modal

**Validation:**
- Must be checked to generate

**Spacing:** 24px below

---

#### (7) Generate Button

**Button:**
- Text: **"Generate my video"**
- Style: Full-width on mobile, large on desktop
- Height: 56px
- Background: Gradient or solid accent
- Font: Bold, 16-18px

**Subtext (below button, tiny):**
```
Takes ~30–60 seconds, depending on the length.
```

**States:**
- Default: Enabled with hover effect
- Disabled: Grayed out (if validation fails)
- Loading: See Section 7

**Validation Errors:**
- Show inline below button in red
- Examples:
  - `Your question is empty or too short.`
  - `Please accept the terms before generating.`
  - `Question exceeds 200 characters.`

---

### 6.2. Preview Panel (Right Side)

**Title:**
```
"Live preview"
```

**Content:**
- Mock video frame (16:9 or phone aspect ratio)
- Split screen showing:
  - Left: Nikhil placeholder/silhouette
  - Right: Elon placeholder/silhouette
- Subtitle bar at bottom showing the question

**Dynamic Behavior:**
- As user types question, update subtitle text in real-time
- When user toggles "who asks whom", swap the positions

**Note (below preview):**
```
This is just a mock. Your final video will be generated after you hit "Generate".
```

**Styling:**
- Frame has border/shadow to look like video player
- Subtle animation (breathing glow) optional

---

## 7. Generating State

### Triggered When
User clicks **"Generate my video"** and all validation passes.

### UI Changes

#### Form State
- **Disable all inputs** (dim them slightly)
- Prevent editing during generation

#### Button State
- Replace button with loading state
- New text: **"Generating video…"**
- Show spinner icon
- Remove click functionality

#### Loading Message
```
"We're asking the question in the AI universe…"
```

### Optional: Progress Timeline

Show 3-step progress indicator:

```
1. ⏳ Writing the script
2. ⏳ Rendering voices & video
3. ⏳ Preparing your share links
```

Each step:
- Gray/inactive initially
- Lights up with accent color as it completes
- Shows checkmark when done

**Visual:**
- Vertical timeline or horizontal progress bar
- Positioned below the button or in preview area

### Animation
- Subtle pulsing or rotating spinner
- Keep user engaged during 30-60 second wait

---

## 8. Video Result State

### Triggered When
Backend returns video URL successfully.

### UI Transition

**Option A: Replace Question Builder**
- Smooth transition
- Question Builder slides up/fades out
- Result section slides in

**Option B: Expand Below**
- Keep Question Builder visible (collapsed)
- Result appears below
- Auto-scroll to result

**Recommended: Option A** (cleaner UX)

---

### 8.1. Result Layout

**Card Title:**
```
"Your AI Q&A is ready! 🎉"
```

**Layout (Desktop):**
- Left (60%): Video player
- Right (40%): Share options & actions

**Layout (Mobile):**
- Stacked: Video → Share options

---

### Left: Video Player

**Video Element:**
- Embedded HTML5 video player
- Custom controls (play/pause, volume, fullscreen)
- Muted by default (user can unmute)
- No autoplay loop
- Show play button overlay

**Below Video (small text):**
```
This link is unique to your question. Save or share it before you lose it.
```

**Video Metadata (optional, small):**
- Question asked
- Generated: [timestamp]
- Duration: [actual length]

---

### Right: Share & Actions

#### 1. Share Buttons (Primary Focus)

**Layout:**
- Vertical stack of buttons
- Each button: Icon + Text

**Buttons:**

**a) Share on X (Twitter)**
- Icon: X logo
- Text: `Share on X`
- Action: Opens X share dialog with prefilled text (see below)

**b) Share on Instagram**
- Icon: Instagram logo
- Text: `Download for Instagram`
- Action: Downloads video file (Instagram doesn't allow direct web sharing)

**c) Copy Link**
- Icon: Link icon
- Text: `Copy video link`
- Action: Copies unique video URL to clipboard
- Feedback: Button text changes to `✓ Copied!` for 2 seconds

**d) Download Video**
- Icon: Download icon
- Text: `Download video`
- Action: Downloads video file directly

**Button Styling:**
- Height: 48px
- Border: 1px solid accent or white/10%
- Background: Transparent (fill on hover)
- Spacing: 12px between buttons

---

#### 2. Prefilled Share Text (for X)

**Label:**
```
Suggested caption for X:
```

**Text Box (read-only, user can select/copy):**
```
I just asked Elon (via Nikhil Kamath) this question using AI 😂

"[User's question here]"

Try it yourself: [site_link] #AskElonAI
```

**Copy Button:**
- Small icon button next to text box
- Copies caption to clipboard

---

#### 3. Secondary Actions

**"Ask another question" Button:**
- Text: `Ask another question`
- Style: Secondary button (outline or ghost)
- Action:
  - Resets form
  - Scrolls back to Question Builder
  - Clears result section

**Optional: "Make this public" Toggle**
```
☐ Add this to public examples
```
- If checked, video appears in Trending section
- Include privacy note

---

### Error State

**If Generation Fails:**

**Card Title:**
```
"Oops, something went wrong"
```

**Message:**
```
We couldn't generate your video. This might be because:
- The question contained restricted content
- Our servers are overloaded
- A technical hiccup occurred

Please try again with a different question.
```

**Action Button:**
```
"Try again"
```
(Resets to form state)

---

## 9. Trending / Example Gallery

### Goal
Provide social proof and inspire users with example questions.

### Section Header

**Title:**
```
"See what others are asking"
```

**Subtitle (optional):**
```
Get inspired by questions from the community
```

---

### Layout

**Desktop:**
- Horizontal scroll carousel OR
- Grid layout (3-4 columns)

**Mobile:**
- Single column vertical scroll OR
- Horizontal scroll cards

**Recommended:** Horizontal scroll for better browsing experience

---

### Gallery Card

Each card shows:

**Visual:**
- Thumbnail image (screenshot of video or placeholder)
- Play icon overlay (center)
- Duration badge (bottom-right): `30s`

**Text Below Thumbnail:**
- Question preview (truncated to ~80 chars)
  ```
  "What keeps you awake at night?"
  ```

**Metadata Badges:**
- Small pills showing:
  - `Nikhil → Elon` or `Elon → Nikhil`
  - `Tone: Funny`
  - Optional: Views/shares count

**Card Styling:**
- Border radius: 12px
- Hover effect: Lift + glow
- Cursor: pointer

---

### Interaction

**On Click:**
- Opens video in lightbox/modal
- Or expands card to show full video player inline
- Include share buttons in modal

**Lightbox Content:**
- Large video player
- Question text
- Share buttons
- Close button (X, top-right)

---

### Empty State

**If no examples yet:**
```
Trending videos will appear here as people start asking spicy questions.
Be the first. 👀
```

**CTA:**
- Button: `Ask the first question`
- Links to Question Builder

---

### Privacy Note (small, bottom of section)

```
Only questions where users opted into "Public examples" appear here.
```

---

## 10. "How It Works" Section

### Goal
Explain the tech in simple, non-technical terms.

### Section Header

**Title:**
```
"How this works (in simple words)"
```

**Optional Subtitle:**
```
No AI degree required
```

---

### Layout

**Three Cards/Steps:**

Horizontal layout on desktop (3 columns)
Vertical stack on mobile

Each card:
- Icon or number (1, 2, 3)
- Title
- Description

---

### Step 1

**Icon/Number:** `1`

**Title:**
```
You type a question
```

**Description:**
```
Pick who asks whom, choose the tone, and tell us what you've always
wanted to ask.
```

---

### Step 2

**Icon/Number:** `2`

**Title:**
```
AI writes the script & voices
```

**Description:**
```
We use AI to generate a short script and synthetic voices for Nikhil
and Elon.
```

---

### Step 3

**Icon/Number:** `3`

**Title:**
```
We render your video
```

**Description:**
```
Our backend stitches visuals, audio, and timing into a shareable clip
in under a minute.
```

---

### Disclaimer (below steps, small gray text)

```
This is an experimental, fan-made experience. It's not affiliated with
Elon Musk or Nikhil Kamath.
```

---

## 11. FAQ & Disclaimer

### Section Header

**Title:**
```
"FAQ & Important Notes"
```

---

### Layout

**Accordion/Expandable List:**
- Each question is clickable
- Answer expands below
- Only one open at a time (optional) or multiple allowed
- Smooth expand/collapse animation

**Styling:**
- Question: Bold, with expand icon (chevron)
- Answer: Regular weight, padded
- Divider lines between items

---

### Questions & Answers

#### Q1: Is this real? Did Elon and Nikhil actually say these things?

**Answer:**
```
No. These videos are 100% AI-generated for fun. They are not real
interviews or endorsements.
```

---

#### Q2: Is this affiliated with Elon Musk, Nikhil Kamath, Zerodha, or Tesla?

**Answer:**
```
No. This is an independent, fan-made project using publicly available
AI tools.
```

---

#### Q3: What kind of questions are allowed?

**Answer:**
```
No hate speech, no harassment, no illegal content, no political extremism.
If your question is flagged, we won't generate it.
```

---

#### Q4: How long does it take to generate a video?

**Answer:**
```
Usually between 30 and 60 seconds, depending on traffic and video length.
```

---

#### Q5: Can I use the video commercially?

**Answer:**
```
No. This is meant for personal, social sharing and fun only.
```

---

#### Q6: Will my question and video appear publicly?

**Answer:**
```
By default, only you get your video link. You can opt-in to let your
question appear in the "Trending" section.
```

---

#### Q7: What technology powers this?

**Answer:**
```
We use AI voice synthesis, video generation APIs, and custom scripts to
create these videos. All processing happens in the cloud.
```

---

#### Q8: How do I report inappropriate content?

**Answer:**
```
If you see content that violates our guidelines, please contact us at
[email/contact form]. We take moderation seriously.
```

---

### Additional Disclaimers

**Section below FAQ (if needed):**

**Title:**
```
Important Legal Notes
```

**Content:**
```
- This project is for entertainment purposes only
- Videos are clearly labeled as AI-generated
- No endorsement from Elon Musk or Nikhil Kamath is implied
- Users are responsible for how they share generated content
- We reserve the right to remove content that violates guidelines
```

---

## 12. Footer

### Layout

**Three-Column Layout (Desktop):**
- Left: Branding/Copyright
- Center: Links
- Right: Credits/Social

**Stacked (Mobile)**

---

### Left Column

**Text:**
```
© 2025 AskElon
Fan-made AI experiment
```

**Optional Logo:**
- Small version of header logo

---

### Center Column

**Links:**
- `Terms of Service`
- `Privacy Policy`
- `Contact`
- `Report Issue`

**Styling:**
- Vertical list or horizontal (separated by `|`)
- Small text (14px)
- Hover: Accent color

---

### Right Column

**Text:**
```
Built with ❤️ using AI, automation & chaos.
```

**Optional Social Icons:**
- X (Twitter)
- GitHub
- Email

---

### Footer Styling

```css
Footer {
  background: slightly darker than body;
  padding: 48px 24px;
  border-top: 1px solid rgba(255,255,255,0.1);
  margin-top: 100px;
}

Text {
  color: #808080;
  font-size: 14px;
}

Links {
  color: #B0B0B0;
  hover: accent color;
}
```

---

## 13. Microcopy & Interactions

### Small UX Details That Add Personality

---

### Empty States

**Trending Section (no videos yet):**
```
Trending videos will appear here as people start asking spicy questions.
Be the first. 👀
```

**Search/Filter (if added later):**
```
No videos match your search. Try different keywords or ask a new question.
```

---

### Validation Messages

**Question Empty:**
```
Your question is empty. What do you want to ask?
```

**Question Too Long:**
```
Your question is too long. Keep it under 200 characters.
```

**Question Too Short:**
```
Your question is too short. Try to be more specific.
```

**Terms Not Accepted:**
```
Please accept the terms before generating your video.
```

**Content Flagged:**
```
This question contains restricted content. Please rephrase and try again.
```

---

### Success Messages

**Video Generated:**
```
🎉 Your video is ready! Scroll down to watch and share.
```

**Link Copied:**
```
✓ Link copied to clipboard!
```

**Caption Copied:**
```
✓ Caption copied! Ready to paste on X.
```

---

### Loading States

**Generating:**
```
We're asking the question in the AI universe…
```

**Almost There:**
```
Putting the final touches on your video…
```

---

### Tooltips

**Generate Button (hover):**
```
We'll do our AI magic and return a video under 1 minute.
```

**Duration Slider:**
```
Shorter videos = faster generation + easier sharing
```

**Tone Selector (hover each option):**
- Serious: `Professional and thoughtful`
- Curious: `Inquisitive and exploratory`
- Funny: `Light-hearted and humorous`
- Sassy: `Cheeky and bold`

---

### Confirmation Dialogs

**Before Leaving During Generation:**
```
Your video is still generating. If you leave now, you'll lose it.
Are you sure?
```

---

### Share Dialog Text

**X (Twitter) Pre-fill:**
```
I just asked Elon (via Nikhil Kamath) this question using AI 😂

"[User's question]"

Try it yourself: [site_link] #AskElonAI
```

**Instagram Caption Suggestion:**
```
What would you ask Elon? 🤔
Made this AI video at [site_link]
#AskElon #AI #ElonMusk #NikhilKamath
```

---

## 14. Technical Implementation Guide

### Tech Stack Recommendations

**Frontend:**
- **Framework:** React, Next.js, or Vue.js
- **Styling:** Tailwind CSS or Styled Components
- **Animations:** Framer Motion or GSAP
- **Video Player:** Video.js or custom HTML5

**Backend (if building full-stack):**
- **API:** Node.js (Express) or Python (FastAPI)
- **AI Integration:** OpenAI API, ElevenLabs, D-ID, or similar
- **Video Generation:** FFmpeg, Remotion, or cloud service
- **Storage:** AWS S3, Cloudflare R2, or similar
- **Database:** PostgreSQL or MongoDB (for storing requests)

**Hosting:**
- **Frontend:** Vercel, Netlify, or Cloudflare Pages
- **Backend:** Railway, Render, or AWS

---

### Key Technical Requirements

#### 1. Responsive Design
- Mobile-first approach
- Breakpoints:
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

#### 2. Performance
- Lazy load images and videos
- Code splitting for faster initial load
- Optimize assets (compress images, minify CSS/JS)
- Use CDN for static assets

#### 3. Accessibility
- ARIA labels for interactive elements
- Keyboard navigation support
- Screen reader compatibility
- Sufficient color contrast (WCAG AA minimum)
- Focus indicators on all interactive elements

#### 4. SEO
- Meta tags (title, description, OG tags)
- Semantic HTML
- Structured data (Schema.org)
- Fast load times (Core Web Vitals)

#### 5. Analytics (optional)
- Track button clicks
- Monitor video generation success rate
- Track share actions
- User journey funnel

---

### Component Breakdown

**Suggested Component Structure:**

```
/components
  /layout
    - Header.jsx
    - Footer.jsx
    - Layout.jsx

  /sections
    - HeroSection.jsx
    - QuestionBuilder.jsx
    - VideoResult.jsx
    - TrendingGallery.jsx
    - HowItWorks.jsx
    - FAQ.jsx

  /ui
    - Button.jsx
    - Input.jsx
    - TextArea.jsx
    - Slider.jsx
    - RadioPills.jsx
    - Card.jsx
    - Modal.jsx
    - Tooltip.jsx
    - LoadingSpinner.jsx

  /video
    - VideoPlayer.jsx
    - VideoPreview.jsx
    - ShareButtons.jsx
```

---

### State Management

**Key States to Manage:**

```javascript
// Question Builder State
{
  whoAsksWhom: 'nikhil-asks-elon' | 'elon-asks-nikhil',
  question: string,
  tone: 'serious' | 'curious' | 'funny' | 'sassy',
  duration: number (10-60),
  email: string (optional),
  agreedToTerms: boolean,
  isGenerating: boolean,
  generationProgress: number (0-100),
  error: string | null
}

// Video Result State
{
  videoUrl: string,
  shareUrl: string,
  thumbnailUrl: string,
  metadata: {
    question: string,
    duration: number,
    createdAt: timestamp
  }
}

// UI State
{
  activeSection: string,
  showModal: boolean,
  modalContent: 'video' | 'example' | null,
  copiedToClipboard: boolean
}
```

---

### API Endpoints (Backend)

**POST /api/generate**
- Request body:
  ```json
  {
    "whoAsksWhom": "nikhil-asks-elon",
    "question": "What's your favorite pizza topping?",
    "tone": "funny",
    "duration": 30,
    "email": "user@example.com" // optional
  }
  ```
- Response:
  ```json
  {
    "jobId": "uuid",
    "status": "processing",
    "estimatedTime": 45
  }
  ```

**GET /api/status/:jobId**
- Response:
  ```json
  {
    "status": "completed",
    "videoUrl": "https://...",
    "shareUrl": "https://...",
    "thumbnailUrl": "https://..."
  }
  ```

**GET /api/trending**
- Response:
  ```json
  {
    "videos": [
      {
        "id": "uuid",
        "question": "...",
        "thumbnailUrl": "...",
        "shareUrl": "...",
        "views": 123
      }
    ]
  }
  ```

---

### Security Considerations

1. **Content Moderation:**
   - Filter hate speech, abuse, illegal content
   - Use AI moderation API (OpenAI Moderation, etc.)
   - Implement rate limiting

2. **Rate Limiting:**
   - Limit requests per IP: 5 per hour
   - Implement CAPTCHA for high traffic

3. **Input Validation:**
   - Sanitize all user inputs
   - Validate question length
   - Check file uploads (if any)

4. **Privacy:**
   - Don't store personal data unnecessarily
   - Clear privacy policy
   - GDPR compliance (if targeting EU)

5. **Video Storage:**
   - Generate unique, unguessable URLs
   - Set expiration on videos (optional: 30 days)
   - Implement takedown process

---

### Smooth Scroll Implementation

```javascript
// Example: Smooth scroll to section
function scrollToSection(sectionId) {
  document.getElementById(sectionId).scrollIntoView({
    behavior: 'smooth',
    block: 'start'
  });
}
```

---

### Video Player Setup

```javascript
// Custom video player with controls
<video
  controls
  preload="metadata"
  poster={thumbnailUrl}
  className="video-player"
>
  <source src={videoUrl} type="video/mp4" />
  Your browser doesn't support video playback.
</video>
```

---

### Share Functionality

**X (Twitter) Share:**
```javascript
const shareToTwitter = (question, videoUrl) => {
  const text = encodeURIComponent(
    `I just asked Elon (via Nikhil Kamath) this question using AI 😂\n\n"${question}"\n\nTry it yourself: ${videoUrl} #AskElonAI`
  );
  window.open(`https://twitter.com/intent/tweet?text=${text}`, '_blank');
};
```

**Copy to Clipboard:**
```javascript
const copyToClipboard = async (text) => {
  try {
    await navigator.clipboard.writeText(text);
    // Show success message
  } catch (err) {
    // Fallback for older browsers
  }
};
```

---

### Glassmorphism CSS

```css
.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
}
```

---

### Loading Animation

```javascript
// Progress steps
const steps = [
  { id: 1, text: 'Writing the script', duration: 20 },
  { id: 2, text: 'Rendering voices & video', duration: 30 },
  { id: 3, text: 'Preparing your share links', duration: 10 }
];

// Update progress based on time elapsed
```

---

## 15. Content Moderation Rules

### Blocked Content Types

❌ **Not Allowed:**
- Hate speech, racism, sexism
- Threats, violence, or harm
- Sexual or adult content
- Political extremism
- Misinformation about health/safety
- Impersonation attempts
- Spam or promotional content
- Illegal activities

✅ **Allowed:**
- Genuine questions (even if quirky)
- Philosophical questions
- Business/entrepreneurship questions
- Technology questions
- Humor (non-offensive)
- Personal growth questions

### Implementation
- Use OpenAI Moderation API
- Implement keyword blocklist
- Manual review for flagged content
- Appeal process for false positives

---

## 16. Success Metrics (for Post-Launch)

**Key Metrics to Track:**

1. **Generation Metrics:**
   - Total videos generated
   - Success rate
   - Average generation time
   - Most popular tone/duration

2. **Engagement:**
   - Share rate (% of users who share)
   - Platform preference (X vs Instagram vs download)
   - Return user rate

3. **Questions:**
   - Most popular questions
   - Average question length
   - Category distribution

4. **Technical:**
   - Page load time
   - Error rate
   - API response time
   - Video encoding time

---

## 17. Future Enhancements (Phase 2+)

**Potential Features:**

- [ ] More personalities (add other famous people)
- [ ] Multi-person conversations (3+ people)
- [ ] Custom backgrounds/settings
- [ ] Voice tone customization
- [ ] Subtitles in multiple languages
- [ ] Meme templates
- [ ] User accounts & saved videos
- [ ] Video remixing (respond to others' videos)
- [ ] Leaderboard (most viral questions)
- [ ] API for developers

---

## 18. Launch Checklist

**Pre-Launch:**

- [ ] All sections implemented and responsive
- [ ] Video generation working end-to-end
- [ ] Content moderation active
- [ ] Share functionality tested on all platforms
- [ ] Performance optimized (Lighthouse score > 90)
- [ ] Legal pages (Terms, Privacy) complete
- [ ] Analytics installed
- [ ] Error tracking set up (Sentry, etc.)
- [ ] Backup/recovery plan for videos
- [ ] Rate limiting configured
- [ ] Domain & SSL configured
- [ ] Meta tags & OG images set
- [ ] Browser testing (Chrome, Safari, Firefox, Mobile)

**Launch Day:**

- [ ] Monitor error rates
- [ ] Watch server load
- [ ] Check video generation queue
- [ ] Respond to user feedback
- [ ] Share on social media
- [ ] Monitor trending questions

**Post-Launch:**

- [ ] Collect user feedback
- [ ] Analyze metrics
- [ ] Fix bugs
- [ ] Iterate on UX
- [ ] Plan Phase 2 features

---

## 19. Brand Voice & Messaging

### Tone of Voice

**Characteristics:**
- Playful but not childish
- Tech-savvy but accessible
- Transparent about being AI
- Self-aware and humble
- Slightly irreverent

**Examples:**

**Good:**
> "Ask Elon what you've always wanted to know (well, sort of – it's AI, but still fun)."

**Avoid:**
> "The revolutionary platform changing how you interact with celebrities."

---

### Messaging Pillars

1. **It's AI, and that's okay**
   - Never pretend it's real
   - Embrace the experimental nature
   - "Unrealistically fun" positioning

2. **For everyone**
   - No tech knowledge required
   - Simple, fast, shareable
   - Free (if applicable)

3. **Just for fun**
   - Not serious, not official
   - Meant for social sharing
   - Light-hearted entertainment

---

## 20. Accessibility Checklist

- [ ] All images have alt text
- [ ] Color contrast meets WCAG AA (4.5:1 for text)
- [ ] Keyboard navigation works throughout
- [ ] Focus indicators visible
- [ ] Form labels properly associated
- [ ] ARIA labels on custom components
- [ ] Video player has captions option
- [ ] Screen reader tested
- [ ] Heading hierarchy logical (H1 → H2 → H3)
- [ ] Link purpose clear from text alone

---

## 21. Mobile-Specific Considerations

**Touch Targets:**
- Minimum size: 44×44px
- Adequate spacing between clickable elements

**Gestures:**
- Swipe to navigate trending videos
- Pull-to-refresh (optional)
- Pinch-to-zoom on video (if applicable)

**Performance:**
- Lazy load images
- Compress videos for mobile
- Minimize JavaScript bundle
- Test on 3G connection

**UX:**
- Larger text inputs for easier typing
- Bottom-sheet modals (easier to reach)
- Sticky CTA buttons (always visible)

---

## 22. Testing Scenarios

### User Testing Scenarios

1. **First-time user:**
   - Lands on page → understands concept → generates video → shares

2. **Mobile user:**
   - Completes entire flow on phone → downloads video → shares on Instagram

3. **Curious browser:**
   - Watches trending examples → gets inspired → creates own

4. **Repeat user:**
   - Comes back to generate multiple videos

### Edge Cases to Test

- [ ] Very long questions (at limit)
- [ ] Special characters in questions
- [ ] Slow internet connection
- [ ] Video generation failure
- [ ] Invalid email format
- [ ] Rapid-fire submissions (rate limiting)
- [ ] Back button during generation
- [ ] Page refresh during generation
- [ ] Copy/paste long text
- [ ] Disabled JavaScript
- [ ] Old browsers

---

## 23. Legal & Compliance

### Required Legal Pages

**Terms of Service:**
- User responsibilities
- Prohibited content
- Disclaimer of affiliation
- Limitation of liability
- Governing law

**Privacy Policy:**
- What data we collect
- How we use it
- Third-party services
- Data retention
- User rights (GDPR, CCPA)

**Content Policy:**
- What's allowed
- What's prohibited
- Moderation process
- Reporting mechanism
- Consequences for violations

### Disclaimers

**On Site:**
- Prominent notice that videos are AI-generated
- No affiliation with Elon Musk or Nikhil Kamath
- For entertainment only

**On Videos (Optional):**
- Watermark: "AI Generated"
- Metadata tag: "AI Parody"

---

## 24. Contact & Support

### Support Channels

**Email:**
- `support@askelon.ai` (example)

**FAQ:**
- Cover 80% of common questions

**Report Content:**
- Dedicated form or email
- Response time: 24-48 hours

**Bug Reports:**
- GitHub Issues (if open-source)
- Or dedicated bug report form

### Auto-Responses

**Confirmation Email (if collecting emails):**
```
Thanks for using AskElon!

Your video is ready: [link]

Share it on:
- X: [share link]
- Instagram: [download link]

Questions? Reply to this email or check our FAQ: [link]

– The AskElon Team
```

---

## 25. Development Timeline (Example)

**Phase 1: MVP (2-3 weeks)**
- Week 1: Frontend structure + design
- Week 2: Question Builder + Video Result
- Week 3: Backend integration + testing

**Phase 2: Polish (1 week)**
- Animations & micro-interactions
- Mobile optimization
- Performance tuning

**Phase 3: Launch Prep (1 week)**
- Legal pages
- Analytics
- Testing
- Soft launch

**Phase 4: Post-Launch**
- Monitor & iterate
- Gather feedback
- Plan v2 features

---

## 26. Repository Structure (Example)

```
/ask-elon
  /public
    - favicon.ico
    - og-image.png
    - robots.txt

  /src
    /components (see section 14)
    /pages
      - index.jsx (main page)
      - terms.jsx
      - privacy.jsx
    /styles
      - globals.css
      - tailwind.config.js
    /utils
      - api.js
      - validators.js
      - share.js
    /hooks
      - useVideoGeneration.js
      - useClipboard.js

  /api (if full-stack)
    - generate.js
    - status.js
    - trending.js

  - package.json
  - README.md
  - .env.example
```

---

## 27. Environment Variables

```bash
# Frontend
NEXT_PUBLIC_API_URL=https://api.askelon.ai
NEXT_PUBLIC_SITE_URL=https://askelon.ai

# Backend
OPENAI_API_KEY=sk-...
ELEVENLABS_API_KEY=...
S3_BUCKET_NAME=askelon-videos
S3_REGION=us-east-1
DATABASE_URL=postgresql://...
RATE_LIMIT_WINDOW=3600000
RATE_LIMIT_MAX=5
```

---

## 28. README Template

```markdown
# AskElon - AI Q&A Video Generator

A playful AI experience where you can generate videos of Nikhil Kamath
asking Elon Musk your questions (or vice versa).

## Features
- Generate custom AI videos
- Choose tone & duration
- Share on social media
- Browse trending questions

## Tech Stack
- Frontend: Next.js, Tailwind CSS, Framer Motion
- Backend: Node.js, Express
- AI: OpenAI, ElevenLabs
- Hosting: Vercel + Railway

## Getting Started
1. Clone repo
2. Install dependencies: `npm install`
3. Set up `.env` (see `.env.example`)
4. Run dev server: `npm run dev`

## Contributing
This is an experimental project. Issues and PRs welcome!

## License
MIT

## Disclaimer
This is a fan-made project. Not affiliated with Elon Musk or Nikhil Kamath.
```

---

## 29. Final Notes for Developers

### Philosophy
- **Start simple:** Build MVP first, add polish later
- **User-first:** Prioritize UX over technical complexity
- **Transparent:** Always be clear about AI nature
- **Performant:** Fast load times are critical
- **Accessible:** Don't leave anyone behind

### Common Pitfalls to Avoid
- ❌ Over-engineering the first version
- ❌ Ignoring mobile experience
- ❌ Slow video generation (set expectations)
- ❌ Unclear AI disclaimer
- ❌ Poor error handling
- ❌ No rate limiting (server costs!)
- ❌ Forgetting analytics

### Success Factors
- ✅ Fast, smooth UX
- ✅ Clear value proposition
- ✅ Easy sharing mechanics
- ✅ Viral-worthy content
- ✅ Handles failures gracefully
- ✅ Mobile-optimized
- ✅ Memorable branding

---

## 30. Questions for Stakeholders

Before starting development, clarify:

1. **Monetization:**
   - Is this free or paid?
   - Usage limits?
   - Premium features?

2. **Scale:**
   - Expected user volume?
   - Video storage limits?
   - Budget for API costs?

3. **Content:**
   - Who moderates?
   - Takedown process?
   - Legal review needed?

4. **Brand:**
   - Final name confirmed?
   - Logo ready?
   - Domain purchased?

5. **Launch:**
   - Target launch date?
   - Marketing plan?
   - Press outreach?

---

## Conclusion

This specification provides everything needed to build **"Ask Elon (via Nikhil)"** from concept to launch.

**Next steps:**
1. Review and approve this spec
2. Set up development environment
3. Build MVP (sections 1-8)
4. Test with real users
5. Polish and launch
6. Iterate based on feedback

**Ready to build?** This spec is your blueprint. Good luck! 🚀

---

**Document Version:** 1.0
**Last Updated:** November 28, 2025
**Status:** Ready for Development
