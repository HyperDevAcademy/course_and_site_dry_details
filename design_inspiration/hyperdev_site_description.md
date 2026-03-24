Section-by-section markdown description of the HyperDev Academy landing page — adapted from the Omekaa Dribbble layout. Keeps the exact same structural layout, visual language, and section order. All content updated for the OpenClaw course.

---

# Global Design System

* **Primary Color:** HyperBlue `#4285F4`. Used for primary buttons, highlighted text, accents, icons, and pill tags.
* **Secondary Colors:**
    * Soft Pastel Purple/Lavender `#F0EDFF` (backgrounds, tinted off-white)
    * Light Gray/Off-White `#F8F7FF` (secondary section backgrounds)
    * Warm Pastel Orange/Cream `#FEF0E6` (accent card backgrounds)
    * Midnight `#0D1138` (headings, primary dark buttons, nav, footer)
* **Accent Colors:**
    * HyperOrange `#F97316` (CTA buttons, highlights)
    * HyperPurple `#7B2D8B` (gradient partner, tertiary badge)
* **Gradients:** All gradients use `in oklab` color space for perceptually smooth transitions.
    * Hero gradient: `linear-gradient(135deg in oklab, #4285F4, #7B2D8B)`
    * CTA gradient: `linear-gradient(135deg in oklab, #F97316, #7B2D8B)`
    * Banner gradient: `linear-gradient(135deg in oklab, #4285F4, #7B2D8B, #F97316)`
* **Typography:** Modern, geometric sans-serif (Space Grotesk or Plus Jakarta Sans).
    * Headings: Bold, high contrast, letter-spacing: -0.03em.
    * Body text: Regular weight, muted gray `#6B6880` for readability.
    * Code/terminal: JetBrains Mono.
* **Shape Language:** Highly rounded corners on all elements. Buttons are pill-shaped (fully rounded ends). Cards and images: border-radius ~16px–24px.
* **Effects:** Soft drop shadows on floating UI badges and agent cards. OKLab gradients for all multi-color blends.

---

# 1. Header Navigation
**Layout:** Flex container, space-between, vertically aligned center. White background.

* **Logo (Left):** HyperBlue icon — three vertical rounded bars (middle bar tallest, representing an agent "heartbeat"). Text reads "HyperDev Academy" in bold Midnight sans-serif. "Dev" is highlighted in HyperOrange.
* **Navigation Links (Center):**
    * "Courses" (with downward chevron indicating dropdown)
    * "Community"
    * "Blog"
* **CTA Button (Right):** Midnight pill-shaped button with white text reading "Enroll Now".

---

# 2. Hero Section
**Layout:** Two-column grid (50/50 split). White background.

### Left Column (Text & CTAs)
* **Top Badge:** Small text "🤖 247,000+ GitHub Stars · OpenClaw is live"
* **Heading (H1):** "Build AI Agents That Actually Do Things" (Midnight, extra bold, very large font).
* **Sub-heading/Body:** "From your first Telegram agent in 10 minutes to a 24/7 personal AI secretary — one concept at a time, in a single day." (Gray `#6B6880`, regular weight).
* **Buttons (Flex Row):**
    * Primary: HyperOrange pill button reading "Start Building for Free" followed by a rightward arrow (→).
    * Secondary: Bare text link reading "Watch Demo" (Midnight, bold).
* **Partners Area (Bottom Left):**
    * Text: "Powered by open-source tools" (Small, gray).
    * Logos (Flex Row, grayscale/faded): Ollama, ClawHub, Telegram.

### Right Column (Hero Image & Floating Badges)
* **Background:** A large, tall rectangle with highly rounded corners, filled with a soft pastel purple `#F0EDFF`.
* **Main Subject:** A focused person at a desk with a laptop open, a phone showing a Telegram chat bubble, looking confident and relaxed — representing someone who has their AI agents running.
* **Floating UI Badges (White backgrounds, rounded corners, drop shadows):**
    * *Top Left:* "Early Adopters ⭐ 5.0 (12k)" with 4 overlapping circular user avatars and a black circle reading "247k+".
    * *Top Right:* "Agent 12: Secretary" (Title), "12 Agents · Built in 1 Day" (Subtitle).
    * *Middle Left:* Circular white badge with a blue brain icon + text "SOUL.md".
    * *Middle Right:* Circular white badge with a green checkmark icon + text "No Coding".
    * *Bottom Left:* Circular white badge with a purple clock icon + text "Always On".
    * *Bottom Right:* Circular white badge with an orange lightning icon + text "Free Forever".

---

# 3. Impacts Section
**Layout:** Centered header, followed by a 3-column grid for cards. White background.

### Section Header (Centered)
* **Label:** A white pill shape with a thin gray border reading "Our Impact".
* **Heading (H2):** "Real Agents. Real Results."
* **Body:** "We believe one focused day with the right curriculum can transform how you work — and thousands of early adopters already have." (Gray text).

### Metric Cards (3 Columns)
Each card features a solid pastel background, a massive metric, descriptive text, a lifestyle image, and floating pill badges.
* **Card 1 (Left):**
    * *Background:* Very light pastel purple `#F0EDFF`.
    * *Text:* "12" (Huge, Midnight), "AI agents built in a single day".
    * *Image:* A person at a laptop, looking satisfied, phone on the desk with a chat notification visible.
    * *Floating Badges:* Three white pill badges reading "No Coding", "Copy-Paste Templates", "MIT License".
* **Card 2 (Center):**
    * *Background:* Light warm peach `#FEF0E6`.
    * *Text:* "5,400+" (Huge, Midnight), "Skills available on ClawHub".
    * *Image:* A diverse group of three people looking at a shared laptop screen, engaged and smiling.
* **Card 3 (Right):**
    * *Background:* Soft light blue `#E8F0FE`.
    * *Text:* "247k+" (Huge, Midnight), "GitHub stars on OpenClaw".
    * *Image:* Two people celebrating at a desk, thumbs up, laptop open.
    * *Floating Badges:* Three white pill badges reading "Open Source", "Self-Hosted", "Free to Run".

---

# 4. Agents Section
**Layout:** Centered header, horizontal scrolling/wrapping filter pills, 3×2 grid of agent cards, centered bottom CTA. White background.

### Section Header (Centered)
* **Label:** Pill border reading "The 12 Agents".
* **Heading (H2):** "One Agent. One Concept. Built Live."
* **Body:** "Every agent is built from scratch during the lesson — no shortcuts, no skipping. By Agent 12, you have something that genuinely runs your day."

### Filter Pills
Flex row of pill-shaped buttons.
* *Active:* "All Agents" (HyperBlue background, white text).
* *Inactive (White background, thin gray border, Midnight text):* Phase 1, Phase 2, Phase 3, Bonus, SOUL.md, HEARTBEAT.md, Skills, Security, VPS, Multi-Agent, "+ More" (blue text).

### Agent Cards (Grid of 6 — showing 6 of the 12 agents)
Each card has a white background, rounded corners, soft drop shadow.
* **Top Half (Thumbnail):**
    * Solid pastel color fill (matching the agent's phase color).
    * Floating stats overlay at the bottom left: Two overlapping white pills showing "Phase [N]" and "[Duration] min".
* **Bottom Half (Content):**
    * Agent Name (Bold, Midnight).
    * "Concept: [concept name]" (Small, gray).
    * Flex row at the bottom: Phase tag in HyperBlue ("Phase 1") followed by the concept pill. On the right, a white pill showing "Agent [N] of 12".

**Specific Card Data:**
1. **Personal Chat Assistant:** Thumbnail: Pastel blue bg, phone with chat bubble icon. Details: Phase 1 · 12 min. Concept: Channels + Installation. Tag: Phase 1. Slot: Agent 01 of 12.
2. **Writing Assistant:** Thumbnail: Pastel purple bg, document with pen icon. Details: Phase 1 · 10 min. Concept: SOUL.md. Tag: Phase 1. Slot: Agent 02 of 12.
3. **Daily Check-In Coach:** Thumbnail: Pastel lavender bg, alarm clock icon. Details: Phase 1 · 12 min. Concept: HEARTBEAT.md. Tag: Phase 1. Slot: Agent 04 of 12.
4. **Morning News Briefing:** Thumbnail: Pastel orange bg, newspaper + search icon. Details: Phase 2 · 8 min. Concept: First Skill (web-search). Tag: Phase 2. Slot: Agent 05 of 12.
5. **Competitor Monitor:** Thumbnail: Pastel teal bg, radar/graph icon. Details: Phase 2 · 10 min. Concept: Trust + Approval Gates. Tag: Phase 2. Slot: Agent 08 of 12.
6. **24/7 Personal Secretary:** Thumbnail: Gradient (OKLab Blue→Purple), robot + briefcase icon. Details: Phase 3 · 12 min. Concept: Multi-Agent Orchestration. Tag: Capstone. Slot: Agent 12 of 12.

### Bottom CTA
* **Button:** HyperBlue pill reading "See All 12 Agents →", centered below the grid.

---

# 5. Features Section
**Background:** Very light off-white/lavender `#F8F7FF`. Large top padding to separate from previous section.

### Section Header (Centered)
* **Label:** Pill border reading "How It Works".
* **Heading (H2):** "Everything You Need. Nothing You Don't."
* **Body:** "No coding, no monthly fees, no overwhelm. Just one concept per lesson — practiced on a real agent you build yourself."

### Feature Block 1 (Left Image, Right Text)
* **Left Image:** A person at a laptop with a phone on the desk showing a Telegram chat — representing an agent communicating in real time.
    * *Floating Badge (Top Right):* "Agent is Running" / "SOUL.md loaded · HEARTBEAT.md active · 3 Skills installed" with a green status dot.
* **Right Content:**
    * Heading (H3): "Your Agent Knows You and Acts on Its Own"
    * Body: "SOUL.md gives your agent its identity and rules. HEARTBEAT.md gives it a schedule. Together, they turn a chatbot into a teammate that messages you — without being asked."
    * Stats Grid (2 columns):
        * Left: Blue circular clock icon. "Minutes to first agent" (gray), "10" (large Midnight).
        * Right: Blue circular robot icon. "Core concepts covered" (gray), "9" (large Midnight).

### Feature Block 2 (Left Text, Right Image)
* **Left Content:**
    * Heading (H3): "Always On, Even When Your Laptop Is Closed"
    * Body: "Deploy to a $6/month VPS with Docker and your agents run 24/7. Add approval gates so nothing goes out without your say — you're always in control."
    * Stats Grid (2 columns):
        * Left: Blue circular server icon. "VPS monthly cost" (gray), "$6" (large Midnight).
        * Right: Blue circular shield icon. "Security checklist steps" (gray), "5" (large Midnight).
* **Right Image:** A person relaxed away from their desk — phone in hand showing a notification from their agent — conveying "it runs without me".
    * *Floating Badge (Bottom Right):* White card reading "Agent Activity:". Three horizontal progress bars: Morning Briefing (sent ✓), Email Triage (sent ✓), Meeting Prep (sending…). Bars are HyperBlue.

---

# 6. Milestones Section
**Layout:** Centered header, 2-column grid for milestone cards. White background.

### Section Header (Centered)
* **Label:** Pill border reading "By the Numbers".
* **Heading (H2):** "One Day. Twelve Agents. One Secretary."
* **Body:** "The course is designed to go from zero to a running multi-agent system in a single focused day — with every concept built in, not just explained."

### Cards (2 Columns)
Both cards have rounded corners.
* **Card 1 (Left):**
    * *Background:* Very light warm peach `#FEF0E6`.
    * *Content:* "IN ONE DAY" (small Midnight), "12 Agents" (Huge Midnight), "From your first Telegram message to a 24/7 personal AI secretary — built live, one agent at a time, with copy-paste GitHub templates you keep forever." (gray).
* **Card 2 (Right):**
    * *Background:* Very light blue `#E8F0FE`.
    * *Content:* "GITHUB STARS" (small Midnight), "247,000+" (Huge Midnight), "OpenClaw is the world's most popular open-source AI agent. This course is the on-ramp that's been missing — from zero to production in a single day." (gray).

---

# 7. Testimonials Section
**Layout:** Centered header, 2×2 grid of testimonial cards. White background.

### Section Header (Centered)
* **Label:** Pill border reading "Early Access Reviews".
* **Heading (H2):** "Hear Directly From Our Learners"
* **Body:** "Find out what students say about building 12 agents in one day — and how their AI secretary is running their mornings."

### Testimonial Cards (4 Cards)
Each card has a white background, thin light gray border, rounded corners. Elements: 5 gold stars (★), bold Midnight title, gray body text, circular user avatar, user name (bold Midnight).
* **Card 1:** Title: "My Morning Runs Itself Now". Text: "I had my first agent on Telegram in under 10 minutes. By lunch I had security set up. By evening my AI secretary was sending me a daily wrap-up. Unreal." User: Sarah K. (woman, early adopter).
* **Card 2:** Title: "Finally Got OpenClaw Working". Text: "I'd tried three YouTube tutorials and given up each time. This course had me building Agent 1 in the first lesson. The one-concept approach is exactly what was missing." User: Rachel L. (woman, non-technical).
* **Card 3:** Title: "No Code. No Problem." Text: "I'm not a developer. I edit text files for a living. That's literally all this course requires. My competitor monitor is now sending me alerts every hour." User: James M. (small business owner).
* **Card 4:** Title: "Worth Every Penny". Text: "I was skeptical about a $20 course changing my workflow. Six agents in, I had to stop and tell my team about it. The email triage agent alone saves me an hour a day." User: David F. (consultant).

---

# 8. CTA Banner Section
**Layout:** Large, full-width rounded rectangle acting as a hero-style banner within the page container.

* **Background:** OKLab gradient sweeping from HyperBlue through HyperPurple to HyperOrange: `linear-gradient(135deg in oklab, #4285F4, #7B2D8B, #F97316)`. Vivid, warm, energetic.
* **Centered Text:**
    * Heading (H2): "Build Your AI Secretary Today" (White).
    * Body: "One day. 12 agents. No coding. Your entire morning, managed by AI." (White, 70% opacity).
* **Buttons (Flex Row, Center):**
    * "Enroll Now — $19.99" (Midnight pill background, white text).
    * "Explore the Course" (White pill background, Midnight text).
* **Visuals & Overlays:**
    * *Center Bottom Subject:* Cutout image of 4–5 people of diverse backgrounds — casual and confident, not corporate. Anchored to the bottom edge of the banner, partially overlapping the gradient.
    * *Left Floating Text:* "No Coding Required" / "Every agent uses a plain text template — no programming background needed". Below it, 3 overlapping profile pictures and text "247k+ GitHub Stars".
    * *Right Floating Badges:* Three staggered white pill badges with soft drop shadows: "Free to Run Forever", "MIT License Templates", "30-Day Money-Back".

---

# 9. Footer Section
**Layout:** Grid. Left column for branding and newsletter, right side split into 3 link columns. Divider line at bottom. Midnight background.

* **Left Column (Branding):**
    * Logo: "HyperDev Academy" (same icon + bold text as header, white on Midnight). "Dev" in HyperOrange.
    * Text: "Practical AI education for early adopters — with or without a programming background. Part of the DataXcelerator accelerator." (White, 55% opacity).
    * Newsletter Input: Rounded white input box with a light border. Inside: mail icon (left), placeholder "Enter your email address", HyperOrange pill button reading "Subscribe" (right, inside input container).
* **Links Columns (Right Side, white text on Midnight):**
    * *Column 1 (Academy):* Heading bold white. Links (55% opacity): Courses, Community, Mentor Program, Blog.
    * *Column 2 (Ecosystem):* Heading bold white. Links: HyperDev.app, HyperDevNews.com, ClawFlow GitHub, DataXcelerator.com.
    * *Column 3 (Legal):* Heading bold white. Links: Privacy Policy, Terms of Service, B2B Training, Support.
* **Bottom Bar:**
    * Thin gray horizontal divider line.
    * Left Text: "© 2026 HyperDev Academy. All rights reserved. A DataXcelerator venture." (White, 35% opacity).
    * Right Icons: Small white social icons for X (Twitter), LinkedIn, GitHub.