# CV / Resume Maker — සිංහල CV සාදන්න

**Live site: https://kasunaimaster02-art.github.io/cv-builder/**

GitHub Pages වල නොමිලේ host කරන්න පුළුවන්, server එකක් නැති CV builder එකක්.
එකම එක file එකයි: `index.html`

## තියෙන features

- CV form එකයි, ඒ එක්කම වෙනස් වෙන **live A4 preview** එකයි (210mm × 297mm)
- **Templates 8ක්**: Lanka Cyan Geometric, Lanka Navy + O/L Table, Lanka Classic Standard,
  Sri Lankan Govt / School, Dubai / Gulf Standard, Modern Two-Column,
  Burgundy Diagonal Executive, Minimalist Swiss Grid
- **Colour මාරු කිරීම**: ලෑස්ති colours + ඔබේම colour එක
- **Photo** එක upload කිරීම (browser එක ඇතුළේ විතරයි)
- **O/L සහ A/L result tables** — විෂයන් එකතු කරන්න / අයින් කරන්න, ලෑස්ති විෂය sets
- **A4 PDF** (Save as PDF), **Print**, **Word (.doc) download**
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
- Word file එක `.doc` හැඩයෙන් download වෙනවා; Microsoft Word / LibreOffice /
  Google Docs වලින් open කරලා edit කරන්න පුළුවන්.
