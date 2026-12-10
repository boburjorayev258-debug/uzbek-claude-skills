---
name: "html-3d-video"
description: "HTML + Three.js orqali professional 3D animatsion video yasaydi va ffmpeg bilan MP4 ga o'tkazadi. Animatsion video, 3D intro, logo animatsiya, reels/shorts motion video so'ralganda ishlatiladi."
---

# HTML → 3D animatsion video → MP4

Har bir video: **Three.js (haqiqiy 3D, PBR materiallar, soya, aks-sado, bloom) + HTML/CSS matn qatlami**,
kadrma-kadr deterministik render qilinadi va ffmpeg bilan H.264 MP4 ga yig'iladi. Javoblar o'zbek tilida.

## Ish tartibi

1. **Brif** (aniq bo'lmasa bitta savol): matn/logo, format, davomiylik, rang uslubi, musiqa bormi.
   Formatlar: Reels/Shorts/TikTok `1080x1920`, post `1080x1080`, YouTube/TV `1920x1080`. FPS: 30 (silliq harakat uchun 60).
2. **Loyiha papkasi**:
   ```bash
   mkdir -p video && cd video && npm init -y >/dev/null && npm install three@0.170.0
   ```
   Pastdagi `render.py` va `index.html` shablonini aynan shu nom bilan yozing (Write). CDN ishlatmang — three faqat `node_modules` dan.
3. **Sahnani yozing** — shablonni brifga moslab o'zgartiring (obyektlar, kamera, ranglar, matn). Ssenariyni
   oldin soniyalar bo'yicha rejalang: masalan `0–1s` paydo bo'lish → `1–3s` asosiy harakat → `3–6s` matn → `6–8s` yakun/fade.
4. **Tez tekshiruv** (har o'zgarishdan keyin):
   ```bash
   python3 render.py . --out v.mp4 --stills 1,3,5,7.5     # 4 ta kadr JPG
   ```
   Kadrlarni Read bilan **ko'zdan kechiring** (yoki ffmpeg hstack bilan bitta varaqqa jamlang). Sifat ro'yxatini tekshiring.
5. **Qoralama** (ixtiyoriy): `python3 render.py . --preview --out qoralama.mp4` (960x540@15).
6. **Yakuniy render** (uzoq — fonda ishga tushiring, `run_in_background`):
   ```bash
   python3 render.py . --out final.mp4 --crf 18 [--audio musiqa.mp3]
   ```
   Keyin `ffprobe` bilan davomiylik/o'lcham/fps ni tekshiring, 2–3 kadrni ko'ring, SendUserFile bilan yuboring.
   Foydalanuvchi o'z kompyuterida render qilmoqchi bo'lsa: Node + Python + `pip install playwright && playwright install chromium` + ffmpeg kerak; GPU bilan render ancha tez.

## Majburiy qoidalar (deterministik render)

- Har bir harakat **faqat `t` (soniya)** dan hisoblanadi: `window.renderFrame(t)`. `Date.now()`, `performance.now()`,
  `requestAnimationFrame` vaqti, CSS `animation`/`transition`, `Math.random()` **taqiqlangan** (kadrlar sakraydi).
  Tasodif kerak bo'lsa — urug'li `rnd()` (shablonda bor).
- Sahifa shartnomasi: `window.ANIM={duration,fps,width,height}`, `window.renderFrame(t)`, oxirida `window.animReady=true`.
- `WebGLRenderer({preserveDrawingBuffer:true})`, `setPixelRatio(1)`, `setSize(W,H)` — ANIM o'lchamlari bilan.
- HTML matn ham `renderFrame` ichida `style.opacity/transform` orqali boshqariladi. O'lchamlar `vh`/`vw` da — format o'zgarsa moslashadi.
- Shriftlar: loyiha papkasiga `.woff2` qo'yib `@font-face` bilan ulang (tarmoqqa tayanmang); `await document.fonts.ready` dan keyin `animReady`. O'zbek lotin harflari (oʻ, gʻ, ʼ) shriftda borligini tekshiring.
- Rasm/logo tekstura: `TextureLoader().loadAsync()` ni `animReady` dan oldin `await` qiling; `texture.colorSpace = THREE.SRGBColorSpace`.

## Professional sifat ro'yxati

- **Yorug'lik**: `RoomEnvironment` + PMREM (aks-sado), key (soyali) + rim (kontur) + hemisphere. `ACESFilmicToneMapping`.
- **Materiallar**: `MeshPhysicalMaterial` — metall (`metalness:1, roughness .15–.3, clearcoat`), shisha (`transmission:1, ior, thickness`),
  porlash (`emissive` + bloom). Hech qachon yalang'och `MeshBasicMaterial` bilan "yassi" ko'rinish qoldirmang.
- **Geometriya**: yumaloq qirralar (`RoundedBoxGeometry`), yuqori segmentlar (torus 240, sfera 96), 3D matn kerak bo'lsa `TextGeometry` + `bevelEnabled`.
- **Chuqurlik**: soyalar (`PCFSoftShadowMap`, 2048 map), fog, vignette, oldingi/orqa plandagi zarrachalar, kamera perspektivasi 30–40°.
- **Harakat**: har doim easing (`outExpo`, `outBack`, `inOutCubic`); kamera doim sekin harakatda; elementlar ketma-ket (stagger 0.05–0.2s) chiqadi;
  boshida fade-in, oxirida fade-out yoki loop.
- **Kompozitsiya**: matn 9:16 da xavfsiz zonada (yuqori/pastki 15% bo'sh — UI qoplaydi); kontrast yetarli; bloom matnni yuvib yubormasin.
- **Tekshiruv**: ortiqcha yorug' joy (oq dog'), obyektlar bir-biriga kirib qolishi, matn kesilishi, kadrlar orasida sakrash yo'qligi.

## Tezlik

Bulut muhitida GPU yo'q (SwiftShader): 1080p ≈ 2–3 s/kadr → 8 s video ≈ 10 daqiqa. Shuning uchun: avval `--stills`, so'ng yakuniy renderni fonda.
Og'ir effektlar (transmission, ko'p soya, katta bloom) vaqtni oshiradi — kerak bo'lmasa olib tashlang. `--limit 1` faqat 1-soniyani render qiladi.

## Ffmpeg qo'shimchalari

- Musiqa qo'shish: `--audio fayl.mp3` (video uzunligida kesiladi). Musiqa fade-out:
  `ffmpeg -i final.mp4 -af "afade=t=out:st=7:d=1" -c:v copy out.mp4`
- Instagram uchun hajm kichik bo'lsin: `--crf 20`. Eng yuqori sifat: `--crf 16 --preset slow`.
- GIF kerak bo'lsa: `ffmpeg -i final.mp4 -vf "fps=15,scale=720:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" out.gif`

---

## Fayl: `render.py`

```python
#!/usr/bin/env python3
"""HTML animatsiyani kadrma-kadr render qilib, ffmpeg orqali MP4 ga o'tkazadi.

Sahifa shartnomasi (contract):
  window.ANIM = { duration: <soniya>, fps: <int>, width: <px>, height: <px> }
  window.renderFrame(t)  -> t soniyadagi holatni chizadi (async bo'lishi mumkin)
  window.animReady       -> true bo'lganda render boshlanadi (shrift/teksturalar yuklangach)

Ishlatish:
  python3 render.py <papka> --html index.html --out video.mp4 [--crf 18] [--audio musiqa.mp3]
"""
import argparse, asyncio, functools, http.server, os, subprocess, threading, time
from playwright.async_api import async_playwright


def serve(root):
    class Quiet(http.server.SimpleHTTPRequestHandler):
        def log_message(self, *a): pass
    handler = functools.partial(Quiet, directory=root)
    srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), handler)
    threading.Thread(target=srv.serve_forever, daemon=True).start()
    return srv


async def main(a):
    srv = serve(os.path.abspath(a.root))
    url = f"http://127.0.0.1:{srv.server_address[1]}/{a.html}"
    if a.preview:  # tezkor sinov: 960x540, 15 fps
        url += "?w=960&h=540&fps=15"
    async with async_playwright() as p:
        browser = await p.chromium.launch(args=[
            "--use-gl=angle", "--use-angle=swiftshader", "--enable-unsafe-swiftshader",
            "--ignore-gpu-blocklist", "--disable-web-security", "--hide-scrollbars",
        ])
        page = await browser.new_page(viewport={"width": 1920, "height": 1080})
        logs = []
        page.on("console", lambda m: logs.append(f"[{m.type}] {m.text}"))
        page.on("pageerror", lambda e: logs.append(f"[pageerror] {e}"))
        await page.goto(url)
        try:
            await page.wait_for_function("window.animReady === true", timeout=60000)
        except Exception:
            print("\n".join(logs)); raise
        cfg = await page.evaluate("window.ANIM")
        w, h, fps, dur = int(cfg["width"]), int(cfg["height"]), int(cfg.get("fps", 30)), float(cfg["duration"])
        await page.set_viewport_size({"width": w, "height": h})
        await page.evaluate("window.dispatchEvent(new Event('resize'))")
        n = round(dur * fps)
        if a.stills:  # faqat tanlangan soniyalardagi kadrlar -> JPG (tez tekshiruv)
            for ts in [float(x) for x in a.stills.split(",")]:
                await page.evaluate("t => window.renderFrame(t)", ts)
                f = f"{os.path.splitext(a.out)[0]}_still_{ts:g}.jpg"
                await page.screenshot(path=f, type="jpeg", quality=92, clip={"x": 0, "y": 0, "width": w, "height": h})
                print("  ", f)
            await browser.close(); srv.shutdown(); return
        cmd = ["ffmpeg", "-y", "-loglevel", "error", "-f", "image2pipe", "-framerate", str(fps),
               "-c:v", "png", "-i", "-"]
        if a.audio:
            cmd += ["-i", a.audio, "-c:a", "aac", "-b:a", "192k", "-shortest"]
        cmd += ["-c:v", "libx264", "-preset", a.preset, "-crf", str(a.crf), "-pix_fmt", "yuv420p",
                "-movflags", "+faststart", "-r", str(fps), a.out]
        ff = subprocess.Popen(cmd, stdin=subprocess.PIPE)
        t0 = time.time()
        if a.limit: n = min(n, round(a.limit * fps))
        for i in range(a.start * fps if a.start else 0, n):
            await page.evaluate("t => window.renderFrame(t)", i / fps)
            png = await page.screenshot(type="png", clip={"x": 0, "y": 0, "width": w, "height": h})
            ff.stdin.write(png)
            if i % fps == 0:
                el = time.time() - t0
                print(f"  kadr {i}/{n}  ({el:.0f}s)", flush=True)
        ff.stdin.close(); ff.wait()
        errs = [l for l in logs if "error" in l.lower()]
        if errs: print("Brauzer xatolari:\n" + "\n".join(errs[:20]))
        await browser.close()
    srv.shutdown()
    print(f"Tayyor: {a.out}  ({n} kadr, {w}x{h}@{fps}, {time.time()-t0:.0f}s)")


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("root"); ap.add_argument("--html", default="index.html")
    ap.add_argument("--out", default="video.mp4"); ap.add_argument("--crf", type=int, default=18)
    ap.add_argument("--preset", default="veryfast"); ap.add_argument("--audio")
    ap.add_argument("--start", type=int, default=0); ap.add_argument("--stills", help="masalan 1,4,7.5 — faqat shu soniyalardagi kadrlar"); ap.add_argument("--preview", action="store_true", help="960x540@15fps tezkor qoralama"); ap.add_argument("--limit", type=float, help="faqat birinchi N soniya (tezkor sinov)")
    asyncio.run(main(ap.parse_args()))
```

## Fayl: `index.html` (shablon — har video uchun moslang)

```html
<!doctype html>
<html lang="uz">
<head>
<meta charset="utf-8">
<title>3D animatsiya</title>
<style>
  html,body{margin:0;background:#07080c;overflow:hidden}
  #stage{position:relative;width:100vw;height:100vh}
  canvas{display:block;position:absolute;inset:0}
  .ov{position:absolute;left:0;right:0;text-align:center;color:#fff;
      font-family:"Montserrat","Inter","Segoe UI",Arial,sans-serif;will-change:transform,opacity}
  #title{top:74%;font-weight:800;font-size:7.2vh;letter-spacing:.02em;
         text-shadow:0 .6vh 3vh rgba(0,0,0,.6)}
  #sub{top:84.5%;font-weight:500;font-size:2.8vh;letter-spacing:.4em;text-transform:uppercase;color:#f5c26b}
  #vignette{position:absolute;inset:0;pointer-events:none;
            background:radial-gradient(ellipse at center,transparent 55%,rgba(0,0,0,.55) 100%)}
</style>
<script type="importmap">
{ "imports": {
  "three": "./node_modules/three/build/three.module.js",
  "three/addons/": "./node_modules/three/examples/jsm/"
} }
</script>
</head>
<body>
<div id="stage">
  <div id="vignette"></div>
  <div id="title" class="ov">BOBURSHOX</div>
  <div id="sub" class="ov">Graphic Design</div>
</div>
<script type="module">
import * as THREE from 'three';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

/* ---------- 1. Video sozlamalari ---------- */
window.ANIM = { duration: 8, fps: 30, width: 1920, height: 1080 };
{ const q=new URLSearchParams(location.search);            // render.py --preview uchun
  for (const [k,n] of [['w','width'],['h','height'],['fps','fps']]) if(q.get(k)) ANIM[n]=+q.get(k); }

/* ---------- 2. Vaqt yordamchilari (deterministik) ---------- */
const clamp = (x,a=0,b=1)=>Math.min(b,Math.max(a,x));
const E = {
  linear:x=>x,
  outCubic:x=>1-Math.pow(1-x,3),
  inOutCubic:x=>x<.5?4*x*x*x:1-Math.pow(-2*x+2,3)/2,
  outExpo:x=>x===1?1:1-Math.pow(2,-10*x),
  outBack:x=>{const c=1.70158,c3=c+1;return 1+c3*Math.pow(x-1,3)+c*Math.pow(x-1,2)},
};
// kf(t, [[vaqt, qiymat], ...], ease) – kalit kadrlar orasida interpolyatsiya
function kf(t, keys, ease=E.inOutCubic){
  if(t<=keys[0][0]) return keys[0][1];
  for(let i=0;i<keys.length-1;i++){
    const [t0,v0]=keys[i],[t1,v1]=keys[i+1];
    if(t<=t1){const p=ease((t-t0)/(t1-t0));
      return Array.isArray(v0)?v0.map((v,j)=>v+(v1[j]-v)*p):v0+(v1-v0)*p;}
  }
  return keys[keys.length-1][1];
}
const prog=(t,a,b,ease=E.outCubic)=>ease(clamp((t-a)/(b-a)));

/* ---------- 3. Renderer + professional yorug'lik ---------- */
const {width:W,height:H}=window.ANIM;
const renderer=new THREE.WebGLRenderer({antialias:true,preserveDrawingBuffer:true});
renderer.setPixelRatio(1); renderer.setSize(W,H);
renderer.toneMapping=THREE.ACESFilmicToneMapping; renderer.toneMappingExposure=1.05;
renderer.shadowMap.enabled=true; renderer.shadowMap.type=THREE.PCFSoftShadowMap;
document.getElementById('stage').prepend(renderer.domElement);

const scene=new THREE.Scene();
scene.background=new THREE.Color('#07080c');
scene.fog=new THREE.Fog('#07080c',12,26);
const pmrem=new THREE.PMREMGenerator(renderer);
scene.environment=pmrem.fromScene(new RoomEnvironment(),0.04).texture; // haqiqiy aks-sado
scene.environmentIntensity=0.45;

const camera=new THREE.PerspectiveCamera(35,W/H,0.1,100);

const key=new THREE.DirectionalLight('#fff2dd',3.2);          // asosiy yorug'lik
key.position.set(5,8,6); key.castShadow=true;
key.shadow.mapSize.set(2048,2048); key.shadow.radius=6; key.shadow.bias=-0.0004;
Object.assign(key.shadow.camera,{left:-8,right:8,top:8,bottom:-8});
scene.add(key);
const rim=new THREE.DirectionalLight('#6fa8ff',1.3); rim.position.set(-6,3,-6); scene.add(rim); // kontur
scene.add(new THREE.HemisphereLight('#bcd2ff','#1a1208',0.35));

/* ---------- 4. 3D obyektlar ---------- */
const floor=new THREE.Mesh(new THREE.CircleGeometry(30,96),
  new THREE.MeshStandardMaterial({color:'#050608',roughness:.55,metalness:.1,envMapIntensity:.15}));
floor.rotation.x=-Math.PI/2; floor.receiveShadow=true; scene.add(floor);

const gold=new THREE.MeshPhysicalMaterial({color:'#e8b04a',metalness:1,roughness:.22,clearcoat:.6,clearcoatRoughness:.15});
const glass=new THREE.MeshPhysicalMaterial({color:'#ffffff',metalness:0,roughness:.05,transmission:1,thickness:1.2,ior:1.45,iridescence:.4});
const dark=new THREE.MeshPhysicalMaterial({color:'#10131b',metalness:.85,roughness:.28,clearcoat:1,clearcoatRoughness:.08});
const glow=new THREE.MeshStandardMaterial({color:'#000',emissive:'#ffb347',emissiveIntensity:3});

const hero=new THREE.Group(); scene.add(hero);
const cube=new THREE.Mesh(new RoundedBoxGeometry(1.8,1.8,1.8,8,0.22),dark);
const ring=new THREE.Mesh(new THREE.TorusGeometry(1.75,0.09,48,240),gold);
const ring2=new THREE.Mesh(new THREE.TorusGeometry(2.15,0.03,32,240),glow);
const orb=new THREE.Mesh(new THREE.SphereGeometry(0.42,96,96),glass);
[cube,ring,orb].forEach(m=>{m.castShadow=true;m.receiveShadow=true;hero.add(m)});
hero.add(ring2);

// Atrofdagi zarrachalar (urug'li tasodif — har render bir xil)
let seed=7; const rnd=()=>((seed=(seed*16807)%2147483647)/2147483647);
const bits=[];
for(let i=0;i<40;i++){
  const m=new THREE.Mesh(i%3?new THREE.OctahedronGeometry(.08+rnd()*.12):new THREE.SphereGeometry(.06,16,16), i%6?gold:glow);
  const r=3+rnd()*5,a=rnd()*Math.PI*2,y=.4+rnd()*4;
  m.userData={r,a,y,s:.2+rnd()*.5}; m.castShadow=true; scene.add(m); bits.push(m);
}

/* ---------- 5. Post-processing ---------- */
const composer=new EffectComposer(renderer);
composer.addPass(new RenderPass(scene,camera));
const bloom=new UnrealBloomPass(new THREE.Vector2(W,H),0.45,0.4,0.92); composer.addPass(bloom);
composer.addPass(new OutputPass());

/* ---------- 6. Ssenariy: t (soniya) -> kadr ---------- */
const $t=document.getElementById('title'), $s=document.getElementById('sub');
window.renderFrame=(t)=>{
  // Kamera: uzoqdan yaqinlashadi, aylanadi, keyin logotip ostida to'xtaydi
  const ang=kf(t,[[0,-1.1],[4,.25],[8,.55]]);
  const dist=kf(t,[[0,16],[3.5,9.5],[8,10.5]]);
  const camY=kf(t,[[0,6.5],[4,2.6],[8,2.9]]);
  camera.position.set(Math.sin(ang)*dist,camY,Math.cos(ang)*dist);
  camera.lookAt(0,kf(t,[[0,1.4],[8,1.6]]),0);

  // Qahramon obyekt: pastdan ko'tariladi, aylanadi
  const rise=prog(t,.2,2.2,E.outBack);
  hero.position.y=-1.5+rise*4.1; hero.scale.setScalar(.4+.6*prog(t,.2,2,E.outExpo));
  cube.rotation.set(t*.35,t*.55,0);
  ring.rotation.set(Math.PI/2+Math.sin(t*.8)*.35,0,t*.9);
  ring2.rotation.set(Math.PI/2.3,t*-.6,0); ring2.scale.setScalar(prog(t,1.2,2.6,E.outExpo));
  orb.position.set(Math.cos(t*1.1)*2.7,Math.sin(t*2)*.25+.3,Math.sin(t*1.1)*2.7);
  glow.emissiveIntensity=1.5+1.5*prog(t,1.2,2.4)+Math.sin(t*3)*.3;

  bits.forEach((m,i)=>{const u=m.userData,a=u.a+t*u.s;
    m.position.set(Math.cos(a)*u.r,u.y+Math.sin(t*1.3+i)*.3,Math.sin(a)*u.r);
    m.rotation.set(t*u.s*3,t*u.s*2,0); m.scale.setScalar(prog(t,.1+i*.03,1+i*.03,E.outBack));});

  // HTML matn qatlami — CSS ham t ga bog'langan
  const p1=prog(t,2.6,3.6,E.outExpo), p2=prog(t,3.2,4.2,E.outExpo), out=prog(t,7.3,8,E.inOutCubic);
  $t.style.opacity=p1*(1-out); $t.style.transform=`translateY(${(1-p1)*4}vh) scale(${.94+.06*p1})`;
  $t.style.letterSpacing=`${.3-.28*p1}em`;
  $s.style.opacity=p2*(1-out); $s.style.transform=`translateY(${(1-p2)*3}vh)`;

  renderer.toneMappingExposure=1.05*prog(t,0,.8)*(1-out*.9); // fade in/out
  composer.render();
};

await document.fonts.ready;
window.renderFrame(0);
window.animReady=true;

// Oddiy brauzerda ochilsa jonli preview; render.py (webdriver) da o'chadi — u renderFrame(t) ni o'zi chaqiradi
if(!navigator.webdriver){const s=performance.now();
  (function loop(){window.renderFrame(((performance.now()-s)/1000)%ANIM.duration);requestAnimationFrame(loop)})();}
</script>
</body>
</html>
```