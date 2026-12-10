---
name: "tabiat-rasm-video"
description: "Google va bepul manbalardan tabiat rasmlarini litsenziyasini tekshirib topish, yuklab olish va ulardan Ken Burns harakatli, o'tishli, musiqali video (9:16 yoki 16:9) yasash."
---

# Tabiat rasmlaridan video

Maqsad: mavzu bo'yicha (tog'lar, sharsharalar, o'rmon, cho'l, dengiz, fasllar...) sifatli tabiat rasmlarini topish, ishlatish huquqini tekshirish, yuklab olish va ffmpeg bilan silliq slayd-video qilish. Foydalanuvchi bilan o'zbekcha (lotin) gaplash.

## 1. Brif (bitta qisqa savol, qolganini standart bilan to'ldir)
- Mavzu va kayfiyat (masalan: "O'zbekiston tog'lari, sokin")
- Format: standart **9:16, 1080x1920** (Reels/Shorts). 16:9 bo'lsa 1920x1080.
- Davomiylik yoki rasm soni: standart 10 ta rasm x 4 s, o'tish 0.8 s (~33 s).
- Musiqa: foydalanuvchining fayli bo'lsa o'sha; bo'lmasa musiqasiz yoki `sfx-izlash` skilli orqali litsenziyasi aniq trek.
- Ustidagi matn (sarlavha, joy nomi, CTA) kerakmi. Matn bo'lsa avval `fonthound` skilli bo'yicha shrift tanlashni taklif qil.
Foydalanuvchi javob bermasa — standartlar bilan davom et va qaysi variantni olganingni ayt.

## 2. Rasm topish (huquqi toza rasmlar)
Google'dagi har qanday rasm erkin emas. Faqat qayta ishlatishga ruxsat berilganlarini ol:
- **Google Images, litsenziya filtri bilan**: `https://www.google.com/search?q=<so'rov>&tbm=isch&tbs=il:cl` (Tools → Usage rights → Creative Commons licenses). Natijani bosib, rasmning **asl sahifasiga** o'tib, litsenziyani o'sha yerda tasdiqla.
- To'g'ridan-to'g'ri bepul manbalar (ko'pincha sifatliroq): Wikimedia Commons, Unsplash, Pexels, Pixabay.
- So'rovlarni inglizcha ham yoz ("Chimgan mountains", "Charvak lake aerial", "autumn forest fog") — natija ko'proq chiqadi.
- Tashla: suv belgili (watermark) rasmlar, Shutterstock/Getty/Adobe Stock/Depositphotos preview'lari, 1080 pikseldan kichik rasmlar, odamlar yuzi asosiy bo'lgan rasmlar, mashhur shaxslar suratlari, birovning brendi/logotipi tushgan rasmlar.
- Har bir rasm uchun yozib bor: fayl nomi, asl sahifa URL, muallif, litsenziya (CC0 / CC BY / CC BY-SA / Unsplash / Pexels). CC BY va CC BY-SA muallifni ko'rsatishni talab qiladi.

Rasmlarni qidirish va asl sahifani ochish uchun foydalanuvchining afzal brauzerini (built-in browser) ishlat; `built-in-browser` skillini birinchi qadamdan oldin o'qi.

## 3. Yuklab olish
Bulutdagi ish muhiti ko'p saytlarga ulana olmaydi — u yerdan `curl` bilan qayta-qayta urinma.
Tartib:
1. **Foydalanuvchi kompyuteri ulangan bo'lsa** (`device_bash` mavjud): avval yuklanadigan fayllar ro'yxatini (nom, manba, taxminiy hajm) ko'rsatib ruxsat so'ra, keyin ulangan papkaga yukla:
   `mkdir -p rasmlar && curl -L -o rasmlar/01_chimgan.jpg "<to'g'ridan-to'g'ri rasm URL>"`
   Fayllarni 01_, 02_ ... tartibida nomla — video shu tartibda yig'iladi. So'ng `device_stage_files` bilan ish muhitiga ol.
2. **Kompyuter ulanmagan bo'lsa**: tanlangan rasmlar havolalari ro'yxatini ber va foydalanuvchidan ularni chatga biriktirishni so'ra.
3. Faqat rasm fayllarini (jpg/png/webp) yukla; .exe, .zip va boshqa fayllarni hech qachon.

## 4. Tekshirish
- Har bir rasmni `Read` bilan ko'z bilan ko'r: suv belgisi, xira, mavzuga mos emas bo'lsa — almashtir.
- O'lchamni tekshir: `ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 rasm.jpg`. 9:16 uchun kichik tomoni kamida 1080 bo'lsin.
- Ketma-ketlikni kayfiyat bo'yicha tuz: umumiy manzara → yaqin detal → yana keng; ranglar keskin sakramasin.

## 5. Video yig'ish
Quyidagi skriptni `make_slideshow.py` sifatida yoz va ishga tushir. U har bir rasmni kadrga to'ldirib kesadi, navbatma-navbat sekin yaqinlashish/uzoqlashish (Ken Burns) beradi, rasmlar orasiga xfade qo'yadi, boshida va oxirida qorayish, musiqa bo'lsa uni kesib, fade qiladi.

```python
#!/usr/bin/env python3
# python3 make_slideshow.py rasmlar/ chiqish.mp4 --sec 4 --fade 0.8 --size 1080x1920 --music trek.mp3
import argparse, glob, os, subprocess
p = argparse.ArgumentParser()
p.add_argument("dir"); p.add_argument("out")
p.add_argument("--sec", type=float, default=4.0)
p.add_argument("--fade", type=float, default=0.8)
p.add_argument("--size", default="1080x1920")
p.add_argument("--fps", type=int, default=30)
p.add_argument("--transition", default="fade")  # fade, smoothleft, circleopen, dissolve ...
p.add_argument("--music")
a = p.parse_args()
W, H = map(int, a.size.split("x"))
imgs = sorted(f for f in glob.glob(os.path.join(a.dir, "*"))
              if f.lower().endswith((".jpg", ".jpeg", ".png", ".webp")))
assert len(imgs) >= 2, "Kamida 2 ta rasm kerak"
n, fr = len(imgs), int(a.sec * a.fps)
cmd = ["ffmpeg", "-y"]
for f in imgs:
    cmd += ["-i", f]
if a.music:
    cmd += ["-i", a.music]
parts = []
for i in range(n):
    z = f"min(1+0.12*on/{fr},1.12)" if i % 2 == 0 else f"max(1.12-0.12*on/{fr},1)"
    parts.append(
        f"[{i}:v]scale={W*2}:{H*2}:force_original_aspect_ratio=increase,crop={W*2}:{H*2},setsar=1,"
        f"zoompan=z='{z}':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d={fr}:s={W}x{H}:fps={a.fps},"
        f"trim=duration={a.sec},setpts=PTS-STARTPTS,format=yuv420p[v{i}]")
prev, off = "v0", 0.0
for i in range(1, n):
    off += a.sec - a.fade
    parts.append(f"[{prev}][v{i}]xfade=transition={a.transition}:duration={a.fade}:offset={off:.3f}[x{i}]")
    prev = f"x{i}"
total = n * a.sec - (n - 1) * a.fade
parts.append(f"[{prev}]fade=t=in:st=0:d=0.5,fade=t=out:st={total-0.8:.3f}:d=0.8[vout]")
maps = ["-map", "[vout]"]
if a.music:
    parts.append(f"[{n}:a]atrim=0:{total:.3f},asetpts=PTS-STARTPTS,afade=t=in:d=1,"
                 f"afade=t=out:st={max(total-2,0):.3f}:d=2[aout]")
    maps += ["-map", "[aout]", "-c:a", "aac", "-b:a", "192k"]
cmd += ["-filter_complex", ";".join(parts)] + maps + [
    "-c:v", "libx264", "-preset", "veryfast", "-crf", "20", "-pix_fmt", "yuv420p",
    "-r", str(a.fps), "-movflags", "+faststart", a.out]
subprocess.run(cmd, check=True)
print(f"Tayyor: {a.out} ({total:.1f} s, {n} rasm)")
```

Eslatmalar:
- Rasmlar 2x kattalashtirilib zoompan qilinadi — bu harakatdagi titrashni yo'qotadi.
- 15+ rasmda xotira ko'p ketadi; bunday holda 8 tadan bo'lib yig'ib, keyin `concat` bilan ula.
- Matn kerak bo'lsa, tayyor videoga `drawtext` qo'sh (shrift faylini `fontfile=` bilan aniq ber, o'zbekcha o', g' harflari to'g'ri chiqishini kadrda tekshir), masalan sarlavha birinchi 3 soniyada:
  `drawtext=fontfile=Font.ttf:text='Chimyon tog\'lari':fontsize=72:fontcolor=white:borderw=3:bordercolor=black@0.6:x=(w-tw)/2:y=h*0.12:enable='lt(t,3)'`
- Uzoq ovozli izoh kerak bo'lsa `ozbekcha-ovoz-berish` skilliga o't.

## 6. Tekshirish va topshirish
- 3-4 kadrni chiqarib ko'r: `ffmpeg -ss 5 -i chiqish.mp4 -frames:v 1 k1.png` — kesilish, xiralik, matn chegarasi (9:16 da yuqori 250 va pastki 350 piksel Instagram interfeysi ostida qoladi).
- `ffprobe` bilan davomiylik va o'lchamni tasdiqla.
- Videoni `SendUserFile` bilan yubor; kompyuter ulangan bo'lsa rasmlar papkasi yoniga ham yoz.
- Yonida **kreditlar ro'yxati** (`kreditlar.txt`): har rasm uchun muallif — litsenziya — manba havolasi. CC BY / CC BY-SA rasmlar bo'lsa, post tavsifiga qo'yish uchun qisqa kredit matnini ham ber.