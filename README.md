# uzbek-claude-skills

**O'zbek tilidagi ochiq Claude skill'lar to'plami** — video montaj, ovoz, animatsiya, Instagram va YouTube kontenti uchun.
**Open-source Claude skills written in Uzbek** — for video editing, 3D motion, Instagram publishing and kids' YouTube content.

> Muallif / Author: **Bobur Jo'rayev (Boburshox)** — grafik dizayner, O'zbekiston. Instagram: [@jorayev_boburshox](https://instagram.com/jorayev_boburshox)

---

## 🇺🇿 O'zbekcha

### Bu nima?
[Claude](https://claude.ai) uchun **skill** — bu Claude'ga ma'lum bir ishni qanday bajarishni o'rgatadigan `SKILL.md` fayli. Bu repodagi skill'lar o'zbek tilida yozilgan: Claude siz bilan o'zbekcha gaplashadi va ishni bosqichma-bosqich, xavfsiz bajaradi.

O'zbek tilidagi kontent yaratuvchilar, video montajchilar va dizaynerlar uchun tayyor ish jarayonlari deyarli yo'q edi. Bu to'plam shu bo'shliqni to'ldirish uchun.

### Skill'lar

| Skill | Nima qiladi |
|---|---|
| [`kamera-sinxron-joylash`](skills/kamera-sinxron-joylash/SKILL.md) | 2–4 ta kamera videosini ovoz bo'yicha sinxronlab, Premiere Pro'da V1–V4 treklarga ustma-ust joylaydi (FCP XML orqali). Multicam yaratmaydi, montaj qilmaydi. |
| [`html-3d-video`](skills/html-3d-video/SKILL.md) | HTML + Three.js orqali 3D animatsion video (intro, logo, Reels) yasaydi va ffmpeg bilan MP4 ga o'tkazadi. Deterministik kadrma-kadr render. |
| [`tabiat-rasm-video`](skills/tabiat-rasm-video/SKILL.md) | Litsenziyasi toza tabiat rasmlarini topib, Ken Burns harakatli, o'tishli, musiqali slayd-video (9:16 / 16:9) yasaydi va kreditlar ro'yxatini tuzadi. |
| [`instagram-avto-joylash`](skills/instagram-avto-joylash/SKILL.md) | Kompyuterdagi videoni Instagram API (resumable upload) orqali Dropbox'siz Reels/Story qilib joylaydi, jadval bilan ham. Har bir post oldidan tasdiq so'raydi. |
| [`youtube-content-assistant`](skills/youtube-content-assistant/SKILL.md) | Bolalar uchun ta'limiy YouTube videolari: ssenariy, storyboard, AI rasm/video promptlari, thumbnail, SEO va kontent reja. |

### O'rnatish
**claude.ai / Claude ilovasi:**
1. Kerakli skill papkasini zip qiling (masalan `kamera-sinxron-joylash/` → `kamera-sinxron-joylash.zip`, ichida `SKILL.md`).
2. Settings → Capabilities → Skills → **Upload skill**.

**Claude Code:**
```bash
git clone https://github.com/boburjorayev258-debug/uzbek-claude-skills.git
cp -r uzbek-claude-skills/skills/* ~/.claude/skills/
```

### Talablar
Ba'zi skill'lar qo'shimcha dasturlarni talab qiladi: `ffmpeg`, Python 3, Node.js (html-3d-video uchun), Adobe Premiere Pro (kamera-sinxron-joylash uchun), Instagram Professional akkaunt va Meta Developer ilovasi (instagram-avto-joylash uchun). Batafsil — har bir `SKILL.md` ichida.

### Xavfsizlik tamoyillari
Barcha skill'lar bir xil qoidalarga amal qiladi:
- asl fayllarni o'chirmaydi va ustidan yozmaydi;
- ommaviy joylashdan (post, nashr) oldin tasdiq so'raydi;
- token va parollarni chatga chiqarmaydi;
- natijani uydirmaydi — tekshirilmagan ishni "tayyor" demaydi;
- mualliflik huquqi va litsenziyalarni hurmat qiladi.

### Hissa qo'shish
Yangi skill, tuzatish yoki tarjima taklif qilmoqchimisiz? [CONTRIBUTING.md](CONTRIBUTING.md) ni o'qing va Pull Request yuboring. Xato topsangiz — [Issue](../../issues) oching.

---

## 🇬🇧 English

### What is this?
A collection of [Claude](https://claude.ai) **skills** (`SKILL.md` instruction files) written in **Uzbek**, so that Uzbek-speaking creators can run professional video, motion-design and social-media workflows with Claude in their own language.

### Skills

| Skill | What it does |
|---|---|
| `kamera-sinxron-joylash` | Audio-syncs 2–4 camera angles and stacks them on V1–V4 in a plain Premiere Pro sequence via FCP 7 XML (cross-correlation of audio envelopes). No multicam, no editing. |
| `html-3d-video` | Builds 3D motion videos with Three.js (PBR, shadows, bloom), renders deterministically frame-by-frame with Playwright, encodes to MP4 with ffmpeg. |
| `tabiat-rasm-video` | Finds properly licensed nature photos, builds a Ken Burns slideshow with transitions and music, and produces an attribution list. |
| `instagram-avto-joylash` | Publishes a local video to Instagram Reels/Stories via the Graph API resumable upload — no Dropbox or public hosting — with confirmation before every post and optional scheduling. |
| `youtube-content-assistant` | Kids' educational YouTube production: scripts, storyboards, AI image/video prompts, thumbnails, SEO, content calendars. |

### Install
- **claude.ai:** zip a skill folder and upload it under Settings → Capabilities → Skills.
- **Claude Code:** copy `skills/*` into `~/.claude/skills/`.

### Contributing
Pull requests and issues are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Litsenziya / License
[MIT](LICENSE)
