---
name: "kamera-sinxron-joylash"
description: "Bir nechta (odatda 4 ta) kamera videosini Premiere Pro'da oddiy sequence'ga ovoz bo'yicha sinxronlab, V1–V4 ga ustma-ust joylash kerak bo'lganda ishlating; multicam yaratilmaydi, montaj qilinmaydi."
---

# Ko'p kamerali videoni sinxronlab ustma-ust joylash

Foydalanuvchi bilan o'zbekcha (lotin) gaplash. Maqsad: 4 ta (yoki boshqa sonli) kamera fayllarini Premiere Pro'da bitta sequence'ga **ovoz bo'yicha aniq sinxronlab**, har birini alohida video trekka (V1, V2, V3, V4) ustma-ust qo'yish. Ularning ovozlari ham shu vaqtga mos audio treklarga (A1–A4) tushadi. Agar alohida toza ovoz (mikser, recorder yoki studiya treki) bo'lsa, u alohida trekka qo'yiladi.

Montaj (kesish), rang va effektlar bu skill vazifasi emas. Faqat tayyor, sinxron "xom" sequence beriladi.

**Hech qachon multicamera yaratma:** Create Multi-Camera Source Sequence, multicam klip, nest yoki multicamera ko'rinishi ishlatilmaydi. Natija har doim **bitta oddiy sequence** bo'ladi: kameralar V1–V4 da alohida turadi, montaj qilinmaydi.

## Xavfsizlik qoidalari
- Asl media fayllarni o'chirma, ustidan yozma, qayta nomlama.
- Sinxrondan oldin loyihani saqla va zaxira nusxasini qoldir. Mavjud loyiha ustidan saqlashdan oldin so'ra.
- Kameraning videosi va ovozi bog'langan (linked) qoladi. Ularni ajratish faqat zarur bo'lsa va foydalanuvchi ruxsat bersa mumkin.
- Sinxronni "to'g'rilash" uchun tezlikni o'zgartirma: time-stretch, speed yoki Interpret Footage (fps) avtomatik qo'llanmaydi.
- Ovoz bo'yicha moslik topilmasa, taxmin qilma. Muammoni ayt va timecode, qarsak (slate) yoki qo'lda belgilangan nuqta so'ra. Tekshirilmagan sinxronni "tayyor" dema.
- Ovozni o'chirish yoki boshqa qaytarib bo'lmaydigan ishlardan oldin so'ra.

## 0. Brif (bitta qisqa savol)
So'ra yoki o'zing aniqlab ol:
- kamera fayllari qaysi papkada (kamera bo'yicha alohida papkalar bo'lishi mumkin: 1_CAM, 2_CAM ...);
- alohida ovoz fayli (mikser yoki recorder, qo'shiq treki) bormi;
- qaysi kamera asosiy umumiy plan (u V1 ga qo'yiladi; aytilmasa, eng uzun yoki eng birinchi boshlangan fayl).

Bitta kamera bir nechta faylga bo'lingan bo'lsa (C0012, C0013 ...), ularni vaqt bo'yicha ketma-ket, shu kameraning bitta trekiga qo'y.

## 1. Fayllarni tekshirish
- `device_list_dir` bilan papkalarni ko'r, video fayllar ro'yxatini ol.
- Har fayl uchun davomiylik, fps, o'lcham kerak. `device_bash` bo'lsa: `ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,r_frame_rate -of json FAYL`.
- Kamera fayllari odatda 1–2 GB: ularni workspace'ga **ko'chirma** (staging chegarasi 400 MB). Sinxron uchun faqat ovozi kerak, u quyidagicha olinadi.

## 2. Ovozni ajratib olish (sinxron uchun)
Sinxron uchun har kameraning yengil, past sifatli ovozi yetarli.

**A yo'l, `device_bash` bor bo'lsa (eng yaxshisi):** kompyuterning o'zida, kamera papkasining yonidagi `_sync` papkasiga yoz:
```
ffmpeg -v error -i "C0013.MP4" -vn -ac 1 -ar 8000 -c:a pcm_s16le "_sync/C0013.wav"
```
Keyin `_sync` ichidagi wav fayllarni `device_stage_files` bilan workspace'ga ol (har biri bir necha MB bo'ladi).

**B yo'l, shell yo'q bo'lsa:** Premiere'ning o'z sinxron funksiyasidan foydalan (5-bo'lim, zaxira yo'l). Fayllarni workspace'ga ko'chirishga urinma.

## 3. Siljishlarni (offset) hisoblash
Workspace'da Python bilan har kameraning asosiy ovozga nisbatan siljishini top. Asosiy ovoz: alohida toza ovoz bo'lsa o'sha, bo'lmasa V1 kamera.

```python
import numpy as np, soundfile as sf
from scipy.signal import fftconvolve

def load(p, sr=8000):
    y, s = sf.read(p, dtype='float32')
    if y.ndim > 1: y = y.mean(1)
    assert s == sr
    # baland-pastni tenglash: energiya konverti (shovqinga chidamli)
    env = np.abs(y)
    env = np.convolve(env, np.ones(80)/80, mode='same')[::80]   # 100 Hz
    env = env - env.mean()
    return env / (env.std() + 1e-9)

def offset(ref, oth, rate=100):
    c = fftconvolve(ref, oth[::-1], mode='full')
    lag = c.argmax() - (len(oth) - 1)
    peak = c.max() / (np.sort(c)[-50:-1].mean() + 1e-9)   # ishonch
    return lag / rate, peak   # soniya: oth fayl ref'dan shuncha keyin boshlanadi
```
- Natija: har fayl uchun `start_sec` (asosiy ovoz boshiga nisbatan qayerdan boshlanishi). Manfiy bo'lsa, fayl asosiy ovozdan oldin boshlangan: hamma narsani eng kichik qiymat 0 bo'ladigan qilib suradi.
- Aniqlikni oshirish: topilgan siljish atrofida (±0.2 s) 8000 Hz xom signal bilan qayta korrelyatsiya qil va kadrgacha (1/fps) yaxlitla.
- **Ishonch past bo'lsa** (cho'qqi aniq emas, peak < ~3): o'sha faylni foydalanuvchiga ayt. Ehtimol u boshqa joyda olingan yoki ovozi yo'q. Taxmin bilan joylama.
- Bitta kameraning ketma-ket fayllari ham har biri alohida sinxronlanadi (operator yozishni to'xtatib qayta yoqqan bo'lishi mumkin, oraliq bo'shliq bo'ladi).

## 4. Premiere uchun XML yasash
`premiere-xml` skillidagi qoidalarga amal qil (FCP 7 xmeml, absolyut `file://` yo'llar, standart fps). Tuzilish:
- Sequence: kameralar o'lchami va fps'i (asosiy kamera yoki topshirish talabiga mos, odatda 1920x1080, 25 fps), nomi `<loyiha>_4CAM_SYNC` (masalan `YANGI_YIL_4CAM_SYNC`). Oddiy sequence bo'ladi, multicam emas.
- Treklarni nomla: `CAM 1`, `CAM 2`, `CAM 3`, `CAM 4` (video va mos audio treklar).
- **Video:** V1 = asosiy kamera, V2 = 2-kamera, V3, V4 ... Har fayl bitta clipitem, `start = round(start_sec*fps)`, `in = 0`, `out = davomiylik`.
- **Audio:** har kameraning ovozi o'z video klipi bilan bir xil vaqtda: A1 = V1 kamera ovozi, A2 = V2 kamera ovozi va hokazo. Stereo bo'lsa, kanal soniga e'tibor ber. Video va audio clipitem'larni `link` bilan bog'la.
- Alohida toza ovoz bo'lsa: eng pastki audio trekka (A5) qo'y. Kamera ovozlarini o'chirma, faqat foydalanuvchi so'rasa ularning ovozini 0 ga tushir (Audio Levels).
- Yo'llarni foydalanuvchi kompyuteridagi haqiqiy yo'l bilan yoz: `file://localhost/D:/papka/1_CAM/C0013.MP4` ko'rinishida.

XMLni loyiha papkasiga `device_commit_files` bilan yoz, so'ng computer use orqali Premiere'da `File → Import` (Ctrl+I) bilan import qil va yangi sequence'ni och. Asl media fayllarga hech qachon tegma, ularni nomlama, ko'chirma.

## 5. Zaxira yo'l: Premiere'ning o'z sinxroni
Shell yo'q bo'lsa yoki korrelyatsiya ishonchsiz chiqsa, Premiere'da (computer use bilan):
1. Loyihani saqla. Oddiy yangi sequence yarat (multicam preset yoki buyrug'i emas) va uni `<loyiha>_4CAM_SYNC` deb nomla.
2. Kameralarni joyla: 1-kamera V1/A1, 2-kamera V2/A2, 3-kamera V3/A3, 4-kamera V4/A4. Hammasini taxminan bir joydan (00:00:00:00) boshlat, ular timeline'da bir-birini qoplasin. Ovoz videoga bog'langan qoladi.
3. Timeline'da to'rtala video+audio juftini belgila → o'ng tugma → **Synchronize…** → Synchronize Point: **Audio** → mavjud bo'lsa **Mix Down** → OK. Premiere to'lqin shaklini tahlil qilib bo'lguncha kut.
4. "Audio" varianti faol bo'lmasa, belgilanganlar orasida audio kliplar ham borligini tekshir (faqat video tanlangan bo'lishi mumkin).
5. Sinxrondan keyin kliplarni qo'lda surma. Faqat tekshiruvda aniq xato topilsa surasan.
6. **Create Multi-Camera Source Sequence ishlatilmaydi.**
7. Natijani tekshir (6-bo'lim).

## 6. Tekshirish (majburiy)
- Kamida 3 nuqtada (boshi, o'rtasi, oxiri) har trekni navbat bilan yoqib-o'chirib (ko'z belgisi) ko'r: qarsak, baraban zarbasi, lab harakati barcha kameralarda bir xil kadrda bo'lsin.
- Ovozlarni birga eshitganda "exo" (aks-sado) eshitilmasa, sinxron to'g'ri.
- Uzun yozuvda oxirida siljish (drift) bo'lsa, bu kameralar soati farqi yoki o'zgaruvchan fps (VFR) belgisi: bitta umumiy siljish uni tuzatmaydi. Tezlikni o'zgartirma, foydalanuvchiga ayt.
- Bitta kamera mos kelmasa, uni ishonchli kameraga nisbatan alohida sinxronla va qayta tekshir.
- Tekshiruvdan keyin: treklar `CAM 1`–`CAM 4` deb nomlangan bo'lsin. Foydalanuvchi faqat bitta kamera ovozini eshitmoqchi bo'lsa, qolgan audio treklarni **mute** qil, o'chirma. Loyihani saqla va sequence'ning nusxasini `<loyiha>_4CAM_SYNC_BACKUP` nomi bilan qoldir.
- Agar sequence'da faqat bitta qo'shiq kerak bo'lsa, foydalanuvchi aytgan oraliqqa In/Out qo'yish mumkin. Ortiqcha joylarni o'chirmaslik kerak, ular foydalanuvchiniki.

## Yakuniy hisobot
Qisqa yoz:
- har kamera qaysi trekda va qancha siljish bilan joylandi;
- ishonchi past yoki joylanmagan fayllar bormi;
- sequence nomi va loyiha fayli qayerda;
- uchta nuqtadagi tekshiruv natijasi;
- sinxron usuli (o'z hisob-kitobi va XML, yoki Premiere Synchronize: Audio / Mix Down);
- loyiha saqlandimi va zaxira sequence bormi.

Premiere'ni to'g'ridan-to'g'ri boshqarib bo'lmasa, qadamlarni foydalanuvchiga aniq ko'rsatib ber. Bajarilmagan ishni "bajarildi" dema.

Shu bilan ish tugaydi. Montaj, multicam yoki rangni o'zing boshlama va taklif ham qilma. Foydalanuvchi alohida so'rasagina montajga (`premiere-plagin-montaj` skilli) o'tiladi.