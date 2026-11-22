# Indonesian & Bilingual AI-Tells Catalog

Use this reference during Pass 1 (Diagnose) and Pass 3 (Audit) of `humanizer-id`.

## 1. Opening Clichés & Significance Inflation

**Watch for:**
- *"Di era digital / transformasi digital yang terus berkembang..."*
- *"Dalam lanskap teknologi yang dinamis..."*
- *"merupakan langkah krusial / fondasi penting / tonggak strategis"*
- *"menjadi bukti nyata / cerminan dari"*

**Fix:** Drop the throat-clearing opener and state the concrete subject directly.
- *Before:* Di era transformasi digital ini, implementasi alat otomasi merupakan fondasi krusial untuk meningkatkan produktivitas tim.
- *After:* Implementasi alat otomasi difokuskan untuk menurunkan waktu kerja repetitif tim.

## 2. English Calques (Translationese)

**Watch for:**
- *"secara mulus"* (`seamlessly`) -> *"tanpa hambatan"* or cut it
- *"menggarisbawahi"* (`underscore`) -> *"menunjukkan"*, *"menegaskan"*
- *"menyelaraskan dengan"* (`align with`) -> *"sesuai dengan"*, *"mendukung"*
- *"memberdayakan"* (`empower`) -> *"membantu"*, *"memudahkan"*
- *"memanfaatkan"* (`leverage`) repeated everywhere -> *"memakai"*, *"menggunakan"*
- *"bukan hanya X, melainkan juga Y"* / *"bukan sekadar X, tapi Y"* -> state X and Y directly

**Fix:**
- *Before:* Alat ini tidak hanya mempercepat dokumentasi, melainkan juga secara mulus menyelaraskan kolaborasi lintas fungsi.
- *After:* Alat ini mempercepat penyusunan dokumen dan memudahkan review antar Product, Dev, QA, dan BP.

## 3. Bureaucratic Padding & Filler

**Watch for:**
- *"dalam rangka"* -> *"untuk"*
- *"sehubungan dengan hal tersebut"* -> *"karena itu"* or cut
- *"perlu dicatat bahwa"* / *"penting untuk diketahui bahwa"* -> drop and state the fact
- *"guna memastikan tercapainya"* -> *"agar"* / *"supaya"*
- *"secara holistik / komprehensif / optimal / signifikan"* -> replace with specific scope or cut

**Fix:**
- *Before:* Dalam rangka memastikan kualitas tetap optimal, perlu dicatat bahwa review manusia wajib dilakukan secara komprehensif.
- *After:* Review manusia tetap wajib dilakukan sebelum dokumen atau kode dirilis.

## 4. Pronoun Drift & Forced Slang

**Watch for:**
- Mixing `gue/lo`, `aku/kamu`, and `saya/Anda` in one text.
- Forced slang in work writing: *"sat-set"*, *"gaspol"*, *"auto cuan"*, *"no debat"*, *"literally"*, *"basically"*, *"which is"*.

**Fix:** Lock one pronoun set per preset (`saya/kita/Anda` for `work-polite`; `aku/kita/kamu` for `casual-team`; `kami/tim` for `formal-id`) and use plain Indonesian verbs instead of trendy filler.

## 5. Formatting & Structural Tells

**Watch for:**
- Em dashes (`—`) used for dramatic pauses in every paragraph. Use commas, colons, periods, or parentheses instead.
- Decorative emojis on headings or bullets (`🚀`, `💡`, `✅`, `🎯`, `❌`) unless explicitly requested.
- Mechanical `**Bold Header:** explanation` lists when plain sentences or bullets read cleaner.
- Forced rule-of-three lists (*"cepat, efisien, dan terukur"* on every slide).
- Subjectless passive stacks that hide who does the work.

## 6. Bilingual Policy (Indonesian + English Tech/Business)

- **Keep in English** when it is normal workplace vocabulary: `ticket`, `PR`, `review`, `baseline`, `pilot`, `scope`, `RBAC`, `handover`, `rollback`, `deployment`, `workflow`, `checklist`, `blocker`.
- **Keep in Indonesian** for normal verbs, connectors, and framing: *"ukur dulu"*, *"cek ulang"*, *"batas akses"*, *"pekerjaan berulang"*, *"keputusan lanjut atau berhenti"*.
- **Cut** empty English-Indonesian hybrids like *"secara seamless"*, *"game-changer yang strategis"*, or *"deep dive secara holistik"*.

## 7. False Positives & Exceptions (Do Not Over-Edit)

- **Standard ranges:** Keep en dashes (`–`) in date and numeric ranges (`Nov 2026 – Jan 2027`, `3–5 sampel`).
- **Required formal clauses:** Under `formal-id`, keep legally or policy-required wording in SOPs, contracts, or audit reports even if it sounds formal.
- **Domain terminology:** Do not rewrite established frameworks (`SMART`, `PDCA`, `VoC/VoB/VoE/VoP`, `Cost-Benefit Analysis`, `First-Pass Approval`) into awkward synonyms.
- **Intentional structure:** Keep bold labels where a template or framework structurally expects them (for example, `Specific:`, `Measurable:` on a SMART slide, or table column headers).
