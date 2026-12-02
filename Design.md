Create a complete, responsive website (`index.html`) for "APEX EDUCATION FORUM (Since 2017)" using pure HTML5, clean CSS3, and only a small, lightweight JavaScript snippet for showing the "Courses" dropdown menu when the mouse hovers over "Courses".

### 1. Brand Identity & Exact Color Theme
-Brand Name: APEX EDUCATION FORUM (Since 2017)
- Logo:  look the apexlogo.jpg make it. Recreate the circular emblem logo using clean inline SVG: a soft pink circle (`#F8BBD0`) bordered by a metallic red-white-blue gradient ring, bold red stylized "A" with a red checkmark stroke, bold royal blue "Pex", black "EDUCATION FORUM" subtitle, a small fountain pen nib icon on the right, and "SINCE 2017" at the bottom.
- **Color Palette:**
  - Top Header Bar: Soft Blush Pink (`#F7B9C4`) with dark navy text (`#1E2B3A`)
  - Primary Accent / Active Tab / CTA Button: Vibrant Crimson Red (`#E61E2A`)
  - Secondary Accent / Badges / Icons: Royal Blue (`#1565C0`) & Sky Blue (`#1E88E5`)
  - Hero & Portfolio Backgrounds: Deep Navy Slate (`#1E2D3D` and `#263545`)
  - Light Alternating Sections: Crisp White (`#FFFFFF`) and Soft Ice Pink-Blue Tint (`#F4F6FA`)
  - Dark Footer: Deep Midnight Navy (`#18222D`)
  - the founder photo and speech align with the responsive design 
### 2. Page Structure & Sections (Top to Bottom)
1. **Header & Navigation:**
   - Left: Circular SVG Logo + bold "APEX EDUCATION FORUM" brand title.
   - Center Navigation Links: `Home` (active red pill), `Courses` (with a dropdown menu triggered by small mouseover/mouseout JavaScript listing all 4 courses), `Milestones`, `About Us`, `Contact`, and `Blog`.
   - Right: Working HTML search input and search button.

2. **Hero Banner:**
   - Dark navy background with a subtle SVG skyline/educational silhouette and floating translucent education badges.
   - Bold white headline: `EMPOWERING MINDS, SHAPING FUTURES`
   - Clean subtitle describing practical tech and language education since 2017.
   - Vibrant red CTA button: `LEARN MORE` (smooth-scrolls to Courses).
   - Bottom centered sky-blue pill badge: `OUR SERVICES` overlapping the white section below.

3. **Our Courses (4-Column Grid on White Background):**
   - Display 4 circular gradient-ringed icon cards with title, short description, and a working `Details...` link:
     1. **Web Development** (HTML5, CSS3, Responsive Design, Portfolio Projects)
     2. **App Development Using AI** (AI-Assisted App Building, Prompt Engineering, Smart UI)
     3. **Basic Computer** (MS Office, Windows, Typing, Internet & Digital Literacy)
     4. **English Language** (Spoken English, Grammar, Confidence & Interview Skills)

4. **Our Academic Milestones (Dark Navy Section):**
   - Header: `Our Academic Milestones` on the left, sky-blue `More Highlights` button on the right.
   - 3-column showcase cards (`Topper Students`, `Interactive Classrooms`, `Annual Functions`) with camera/gallery placeholders, descriptions, and working links.

5. **What We Offer (4-Column Grid on Light Tint Background):**
   - Centered heading `WHAT WE OFFER` + subtitle.
   - 4 columns: `Comprehensive Curriculum` (with `Details` button), `Expert Educators`, `Interactive Study` (with `Details` button), and `Mentorship Programs` (with `More >` link).

6. **Testimonials (White Section):**
   - Centered `TESTIMONIALS` heading, large quote from an alumnus (`Rohan Sharma / Alumnus 2024`), and 3 circular student avatar icons.

7. **Dark Navy Footer (4 Columns):**
   - **LATEST UPDATES:** Working links for admissions, workshops, and updates with timestamps.
   - **NEWSLETTER:** Working HTML email input form + `Subscribe` button.
   - **UPCOMING EVENTS:** 3 mini-cards with thumbnails, event names, and dates.
   - **CONTACT US:** Phone numbers, email addresses (`info@apexeducation.com`), and a bold white `ESTD. 2017` badge.

### 3. Technical Requirements
- **Zero External Libraries:** No Bootstrap, Tailwind, or jQuery—write clean, semantic HTML5 and modern CSS3 (Flexbox & Grid).
- **100% Working Links Without Heavy JS:** Use pure CSS `:target` modals and smooth anchor links (`#web-dev`, `#app-ai`, `#basic-computer`, `#english-lang`, `#enroll`) so clicking any course in the dropdown, any `Details...` link, `More Highlights`, or footer link opens a clean syllabus & enrollment popup modal.
- **Minimal JavaScript:** Include ONLY a small `<script>` block using `mouseenter` and `mouseleave` events on the `Courses` nav item so the dropdown menu smoothly appears when the mouse moves over `Courses` and hides when the mouse leaves.