# CV / Resume Maker — සිංහල CV සාදන්න

**Live site: https://kasunaimaster02-art.github.io/cv-builder/**

GitHub Pages වල නොමිලේ host කරන්න පුළුවන්, server එකක් නැති CV builder එකක්.
එකම එක file එකයි: `index.html`

## තියෙන features

- CV form එකයි, ඒ එක්කම වෙනස් වෙන **live A4 preview** එකයි (210mm × 297mm)
- **Templates 152ක්** (category අනුව filter කරන්න පුළුවන්):
  Local Sri Lankan (Cyan Geometric, Navy + O/L Table, Classic, Govt/School, NVQ/Trade, Colombo Executive),
  Foreign / Middle East (Dubai/Gulf, Hospitality & Driver, Healthcare/Caregiver, Overseas Technical/MEP),
  Modern Corporate (Two-Column, Burgundy Diagonal, Swiss Grid, Charcoal Capsule, Deep Teal Geometric,
  Mocha Editorial, Noir Dark Studio, Navy Curve & Ring, Sage Monogram, Slate Timeline),
  Creative & IT (Creative Colour Pop, IT/Software Pro, Academic/Teacher),
  Canva Style ආකාරයේ original designs 10ක් (Beige Minimal, Red & Black Bold, Brown Cream,
  Black & Yellow, Blue Gradient, Peach Blush, Green Cream, Yellow Abstract, Black Green Neon, White & Grey)
- **Colour මාරු කිරීම**: ලෑස්ති colours + ඔබේම colour එක
- Objective, Contact, Skills, Languages, Personal Details, Education, O/L,
  A/L, Working Experience, Reference සහ Declaration headings එකිනෙකට
  වෙන වෙනම **Font, පාට, Bold/Italic/Underline සහ size** මාරු කිරීම
- **Photo** එක upload කිරීම (browser එක ඇතුළේ විතරයි)
- **O/L සහ A/L result tables** — විෂයන් එකතු කරන්න / අයින් කරන්න, ලෑස්ති විෂය sets
- **A4 PDF** (Save as PDF), **Print**, **Word (.docx) download**
- Download කරපු Word (.docx) එක පස්සේ ආපහු upload කළාම, file එක ඇතුළේ
  mark කරලා තියෙන **template එක auto select වෙලා** විස්තරයි design
  settings ටිකයි load වෙනවා; ඊට පස්සේ Details විතරක් update කරන්න පුළුවන්
- **Word / computer keyboard shortcuts**: Ctrl+B/I/U, align, caps, font/size,
  Ctrl+S/O/P, Ctrl+F/H, Ctrl+Z/Y, zoom සහ තවත් බොහොමයක්; සම්පූර්ණ list එක
  **Ctrl+/** හෝ **⌨ Shortcuts** button එකෙන් බලන්න පුළුවන්
- **සිංහල typing support**
  - Singlish mode: `kohomada` ගහලා space ගැහුවම → කොහොමද
  - සිංහල අකුරු පුවරුව (on-screen keyboard)
  - සිංහල Unicode font එක auto load වෙනවා, PDF එකෙත් හරියට පේනවා
- **Save Draft**: විස්තර browser එකේ local storage එකේ save වෙනවා

## GitHub Pages වලට දාන හැටි

1. GitHub එකේ අලුත් repository එකක් හදන්න (උදා: `cv-builder`), Public තෝරන්න.
2. මේ folder එකේ `index.html` එකයි `.nojekyll` එකයි repo එකට upload කරන්න
   (Add file → Upload files).
3. Repo එකේ **Settings → Pages** යන්න.
4. **Source: Deploy from a branch**, Branch: `main`, Folder: `/ (root)` තෝරලා **Save** කරන්න.
5. විනාඩියකින් වගේ site එක ලෑස්තියි:
   `https://<ඔබේ-username>.github.io/cv-builder/`

## වැදගත්

- ඔබ පුරවන CV විස්තර (නම, NIC, passport, දුරකථනය…) **GitHub එකට යන්නේ නැහැ**.
  ඒවා තියෙන්නේ ඔබේ browser එකේ විතරයි.
- ඒ නිසා පුරවපු විස්තර තියෙන file එකක් repo එකට upload කරන්න එපා.
- PDF එක ගන්නකොට print window එකේ **Paper: A4, Margins: None,
  Background graphics: ON** කරන්න. එතකොට template එකේ colours හරියට එනවා.
- Word file එක `.docx` හැඩයෙන් download වෙනවා; Microsoft Word / LibreOffice /
  Google Docs වලින් open කරන්න පුළුවන්. පස්සේ CV එක update කරන්න ඕනි නම්
  CV Maker එකෙන් download කරපු මුල් `.docx` file එකම site එකට upload කරන්න.
  වෙන app එකකින් ආපහු save කළොත් file එක ඇතුළේ තියෙන CV Maker marking එක
  නැති වෙන්න පුළුවන්.

## Install as an app (PWA)
Open the live site in Chrome/Edge and tap **⬇ App එක Install කරන්න** (or browser menu → Install app / Add to Home screen). Works offline after the first visit. UI adapts to phone and desktop.

- Mobile app style on phones: bottom navigation (Details, Templates, Design, Preview, Download), template search, design/download sheets and preview zoom. Desktop layout is unchanged.
