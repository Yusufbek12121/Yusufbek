<!doctype html>
<html lang="uz">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Mening Saytim — Profil va Til Yordamchisi</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0f1724; --card:#0b1220; --accent:#00d4ff; --muted:#9aa7b2; --text:#e6f2ff;
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;background:linear-gradient(180deg,#071028,#0f1724);color:var(--text);min-height:100vh}
  header{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:14px 18px;border-bottom:1px solid rgba(255,255,255,0.03)}
  header h1{margin:0;font-size:18px}
  nav{display:flex;gap:8px;align-items:center}
  nav button{background:transparent;border:1px solid rgba(255,255,255,0.04);color:var(--text);padding:8px 12px;border-radius:10px;cursor:pointer}
  .container{max-width:980px;margin:22px auto;padding:0 16px}
  .grid{display:grid;grid-template-columns:1fr 360px;gap:18px}
  @media(max-width:900px){ .grid{grid-template-columns:1fr} }
  .card{background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(0,0,0,0.16));padding:16px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)}
  .profile-photo{width:100%;height:220px;background:linear-gradient(180deg,#071224,#0b1a2b);display:flex;align-items:center;justify-content:center;border-radius:8px;overflow:hidden;position:relative}
  .profile-photo img{width:100%;height:100%;object-fit:cover}
  .small{color:var(--muted);font-size:13px}
  label.input{display:block;margin-top:8px;font-size:13px;color:var(--muted)}
  input[type="text"], textarea, input[type="url"]{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:var(--text);margin-top:6px}
  textarea{min-height:120px;resize:vertical}
  .row{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
  .btn{background:linear-gradient(180deg,var(--accent),#00b2dd);border:none;padding:10px 14px;border-radius:10px;color:#021018;cursor:pointer;font-weight:600}
  .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--text)}
  .meta{font-size:14px;color:var(--muted);margin-top:8px}
  .preview-item{padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.03);background:rgba(255,255,255,0.01);margin-bottom:8px}
  footer{padding:18px;text-align:center;color:var(--muted);font-size:13px}
  .link{color:var(--accent);text-decoration:underline;cursor:pointer}
  .hint{font-size:13px;color:var(--muted);margin-top:8px}
  .controls{display:flex;gap:8px;align-items:center;margin-top:10px;flex-wrap:wrap}
</style>
</head>
<body>
  <header>
    <h1>Mening Saytim</h1>
    <nav>
      <button id="navHome">Home</button>
      <button id="navAbout">Haqimda</button>
      <button id="navPronounce">Til yordamchisi</button>
      <button id="navSettings">Sozlamalar</button>
    </nav>
  </header>

  <main class="container">
    <div id="pageHome" class="page">
      <div class="grid">
        <div class="card">
          <h2>Assalomu alaykum!</h2>
          <p class="small">Bu — senga moslashtirilgan shaxsiy sayt shabloni. “Haqimda” bo‘limiga o‘z malumotlaringni kiriting va saqlang. Agar kerak bo‘lsa, men saytni GitHub Pages yoki Netlify ga joylab beraman.</p>

          <h3 style="margin-top:16px">Tez havolalar</h3>
          <div class="row">
            <button class="btn" id="goAbout">Haqimda tahrirlash</button>
            <button class="btn ghost" id="exportBtn">Maʼlumotni yuklab olish (JSON)</button>
            <label class="btn ghost" style="display:inline-block;cursor:pointer">
              Import JSON <input type="file" id="importFile" accept=".json" style="display:none">
            </label>
          </div>

          <div class="hint">Saqlangan maʼlumotlar brauzering localStorage da saqlanadi. Import/Export orqali zaxira olishingiz mumkin.</div>
        </div>

        <aside>
          <div class="card profile-photo" id="photoBox">
            <div id="photoPlaceholder">
              <div style="text-align:center">
                <div style="font-size:20px;font-weight:700">Rasm yuklanmagan</div>
                <div class="small">“Haqimda” bo‘limida profil rasmini yuklang</div>
              </div>
            </div>
            <img id="profileImg" src="" alt="" style="display:none"/>
          </div>

          <div class="card" style="margin-top:12px">
            <div class="meta">Tez ko‘rinish</div>
            <div id="previewBox" style="margin-top:8px">
              <div class="preview-item small">Ism: <span id="pvName">—</span></div>
              <div class="preview-item small">Kasb / Lavozim: <span id="pvJob">—</span></div>
              <div class="preview-item small">Email: <span id="pvEmail">—</span></div>
            </div>
            <div class="hint">Maʼlumotlar "Haqimda" ga kiritilgach yangilanadi.</div>
          </div>
        </aside>
      </div>
    </div>

    <!-- About page -->
    <div id="pageAbout" class="page" style="display:none">
      <div class="grid">
        <div class="card">
          <h2>Haqimda — ma'lumotlar</h2>
          <div class="hint">Bu yerda o‘z profilingizni to‘liq to‘ldiring. Saqlashni unutmang.</div>

          <label class="input">Ism va Familiya
            <input type="text" id="inpName" placeholder="Masalan: Begim M." />
          </label>

          <label class="input">Kasb / Lavozim
            <input type="text" id="inpJob" placeholder="Masalan: YouTube kurs muallifi" />
          </label>

          <label class="input">Qisqacha bio
            <textarea id="inpBio" placeholder="O'zingiz haqingizda qisqacha yozing"></textarea>
          </label>

          <label class="input">Email
            <input type="text" id="inpEmail" placeholder="misol@pochta.uz" />
          </label>

          <label class="input">Sayt yoki Telegram
            <input type="url" id="inpSite" placeholder="https://..." />
          </label>

          <label class="input">Ijtimoiy tarmoqlar (vergul bilan ajrating)
            <input type="text" id="inpSocial" placeholder="instagram.com/..., telegram: @..." />
          </label>

          <label class="input">Ko‘nikmalar (vergul bilan)
            <input type="text" id="inpSkills" placeholder="YouTube, SEO, Video editing" />
          </label>

          <label class="input">Profil rasm yuklash
            <input type="file" id="inpPhoto" accept="image/*" />
          </label>

          <div class="row">
            <button class="btn" id="saveAbout">Saqlash</button>
            <button class="btn ghost" id="clearAbout">Tozalash</button>
            <button class="btn ghost" id="previewPublic">Jamoatchilik ko‘rinish</button>
          </div>

          <div class="hint" style="margin-top:10px">Saqlangan maʼlumotlar faqat shu brauzerda saqlanadi. Internetga chiqarish uchun GitHub Pages yoki Netlify’dan foydalaning.</div>
        </div>

        <aside>
          <div class="card">
            <h3>Oldindan ko‘rinish</h3>
            <div id="aboutPreview" style="margin-top:8px">
              <div style="font-weight:700" id="prvName">—</div>
              <div class="small" id="prvJob">—</div>
              <p id="prvBio" class="small" style="margin-top:8px">—</p>
              <div class="small" id="prvSkills">—</div>
              <div class="small" id="prvContacts" style="margin-top:8px">—</div>
            </div>
          </div>

          <div class="card" style="margin-top:12px">
            <h4>Export / Import</h4>
            <div class="row" style="margin-top:8px">
              <button class="btn" id="exportAbout">Export JSON</button>
              <label class="btn ghost">Import <input type="file" id="importAbout" accept=".json" style="display:none"></label>
            </div>
            <div class="hint" style="margin-top:8px">Siz yaratgan profil faylini yuklab olib, boshqa joyga import qilishingiz mumkin.</div>
          </div>
        </aside>
      </div>
    </div>

    <!-- Pronunciation tool page (link to pronunciation app or placeholder) -->
    <div id="pagePronounce" class="page" style="display:none">
      <div class="card">
        <h2>Talaffuz yordamchisi</h2>
        <p class="small">Bu bo‘limda so‘zlar ro‘yxatini yuklab, mikrofon orqali talaffuzni tekshirishingiz mumkin.</p>
        <div class="row" style="margin-top:10px">
          <button class="btn" id="openPronounce">Talaffuz oynasini ochish</button>
          <button class="btn ghost" id="uploadWords">So‘zlar (words.json) yuklash</button>
          <input type="file" id="wordsFile" accept=".json" style="display:none">
        </div>
        <div class="hint" id="wordsHint" style="margin-top:12px">Hozir words.json yuklanmadi. Agar katta roʻyxatni ishlatmoqchi boʻlsangiz, sayt katalogiga `words.json` joylang yoki import qiling.</div>
      </div>
    </div>

    <!-- Settings page -->
    <div id="pageSettings" class="page" style="display:none">
      <div class="card">
        <h2>Sozlamalar</h2>
        <div class="small">Sayt versiyasi: 1.0</div>
        <div style="margin-top:12px">
          <button class="btn ghost" id="clearStorage">Brauzer saqlovlarini tozalash</button>
        </div>
        <div class="hint" style="margin-top:12px">Agar saytni yangi bir holatda boshlamoqchi bo‘lsangiz, barcha lokal maʼlumotlarni o‘chiradi.</div>
      </div>
    </div>

  </main>

  <footer>
    Yaratuvchi: Siz — (bu shablon). Agar host qilishni xohlasangiz, GitHub Pages yoki Netlify yo‘riqnomasi bilan yordam beraman.
  </footer>

<script>
/* ===== SPA navigation ===== */
const pages = {
  home: document.getElementById('pageHome'),
  about: document.getElementById('pageAbout'),
  pronounce: document.getElementById('pagePronounce'),
  settings: document.getElementById('pageSettings')
};
function showPage(name){
  Object.values(pages).forEach(p => p.style.display='none');
  pages[name].style.display='block';
}
document.getElementById('navHome').onclick = ()=> showPage('home');
document.getElementById('navAbout').onclick = ()=> showPage('about');
document.getElementById('navPronounce').onclick = ()=> showPage('pronounce');
document.getElementById('navSettings').onclick = ()=> showPage('settings');
document.getElementById('goAbout').onclick = ()=> showPage('about');

/* ===== About data model + localStorage ===== */
const LS_KEY = 'my_site_profile_v1';
function loadProfile(){
  try{
    const raw = localStorage.getItem(LS_KEY);
    if(!raw) return null;
    return JSON.parse(raw);
  }catch(e){ return null; }
}
function saveProfile(obj){
  localStorage.setItem(LS_KEY, JSON.stringify(obj));
}

/* Form elements */
const inpName = document.getElementById('inpName');
const inpJob = document.getElementById('inpJob');
const inpBio = document.getElementById('inpBio');
const inpEmail = document.getElementById('inpEmail');
const inpSite = document.getElementById('inpSite');
const inpSocial = document.getElementById('inpSocial');
const inpSkills = document.getElementById('inpSkills');
const inpPhoto = document.getElementById('inpPhoto');

const pvName = document.getElementById('pvName');
const pvJob = document.getElementById('pvJob');
const pvEmail = document.getElementById('pvEmail');
const previewImg = document.getElementById('profileImg');
const photoPlaceholder = document.getElementById('photoPlaceholder');

const prvName = document.getElementById('prvName');
const prvJob = document.getElementById('prvJob');
const prvBio = document.getElementById('prvBio');
const prvSkills = document.getElementById('prvSkills');
const prvContacts = document.getElementById('prvContacts');

const exportAboutBtn = document.getElementById('exportAbout');
const importAboutInput = document.getElementById('importAbout');

function renderPreview(profile){
  if(!profile){ pvName.textContent='—'; pvJob.textContent='—'; pvEmail.textContent='—'; previewImg.style.display='none'; photoPlaceholder.style.display='block'; prvName.textContent='—'; prvJob.textContent='—'; prvBio.textContent='—'; prvSkills.textContent='—'; prvContacts.textContent='—'; return; }
  pvName.textContent = profile.name || '—';
  pvJob.textContent = profile.job || '—';
  pvEmail.textContent = profile.email || '—';
  if(profile.photo){
    previewImg.src = profile.photo; previewImg.style.display='block'; photoPlaceholder.style.display='none';
  } else { previewImg.style.display='none'; photoPlaceholder.style.display='block'; }
  prvName.textContent = profile.name || '—';
  prvJob.textContent = profile.job || '—';
  prvBio.textContent = profile.bio || '—';
  prvSkills.textContent = 'Ko‘nikmalar: ' + (profile.skills || '—');
  prvContacts.textContent = (profile.site?('Sayt: '+profile.site+' ') : '') + (profile.social?(' Ijtimoiy: '+profile.social):'');
}

/* load initially */
const initial = loadProfile();
if(initial){
  inpName.value = initial.name || '';
  inpJob.value = initial.job || '';
  inpBio.value = initial.bio || '';
  inpEmail.value = initial.email || '';
  inpSite.value = initial.site || '';
  inpSocial.value = initial.social || '';
  inpSkills.value = initial.skills || '';
  if(initial.photo){
    previewImg.src = initial.photo; previewImg.style.display='block'; photoPlaceholder.style.display='none';
  }
  renderPreview(initial);
}

/* Save button */
document.getElementById('saveAbout').onclick = ()=>{
  const profile = {
    name: inpName.value.trim(),
    job: inpJob.value.trim(),
    bio: inpBio.value.trim(),
    email: inpEmail.value.trim(),
    site: inpSite.value.trim(),
    social: inpSocial.value.trim(),
    skills: inpSkills.value.trim(),
    photo: previewImg.src || null,
    updated: (new Date()).toISOString()
  };
  saveProfile(profile);
  renderPreview(profile);
  alert('Maʼlumotlar saqlandi.');
};

/* Photo upload */
inpPhoto.addEventListener('change', (e)=>{
  const f = e.target.files && e.target.files[0];
  if(!f) return;
  const reader = new FileReader();
  reader.onload = function(ev){
    previewImg.src = ev.target.result;
    previewImg.style.display='block';
    photoPlaceholder.style.display='none';
  };
  reader.readAsDataURL(f);
});

/* Clear About */
document.getElementById('clearAbout').onclick = ()=>{
  if(!confirm('Haqimda maʼlumotlarni tozalaysizmi?')) return;
  inpName.value=''; inpJob.value=''; inpBio.value=''; inpEmail.value=''; inpSite.value=''; inpSocial.value=''; inpSkills.value='';
  previewImg.src=''; previewImg.style.display='none'; photoPlaceholder.style.display='block';
  saveProfile(null);
  renderPreview(null);
  alert('Tozalandi.');
};

/* Export / Import About JSON */
exportAboutBtn.addEventListener('click', ()=>{
  const profile = loadProfile();
  if(!profile){ alert('Hech qanday maʼlumot topilmadi.'); return; }
  const blob = new Blob([JSON.stringify(profile, null, 2)], {type:'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a'); a.href = url; a.download = 'profile.json'; document.body.appendChild(a); a.click(); a.remove();
  URL.revokeObjectURL(url);
});
importAboutInput.addEventListener('change', (e)=>{
  const f = e.target.files && e.target.files[0]; if(!f) return;
  const reader = new FileReader();
  reader.onload = (ev)=>{
    try{
      const data = JSON.parse(ev.target.result);
      // basic validation
      if(typeof data !== 'object'){ alert('Notogri format'); return; }
      saveProfile(data);
      // reload into form
      inpName.value = data.name || '';
      inpJob.value = data.job || '';
      inpBio.value = data.bio || '';
      inpEmail.value = data.email || '';
      inpSite.value = data.site || '';
      inpSocial.value = data.social || '';
      inpSkills.value = data.skills || '';
      if(data.photo){ previewImg.src = data.photo; previewImg.style.display='block'; photoPlaceholder.style.display='none'; }
      renderPreview(data);
      alert('Import yakunlandi.');
    }catch(err){ alert('Importda xatolik: '+err.message); }
  };
  reader.readAsText(f);
});

/* Quick export / import from home */
document.getElementById('exportBtn').onclick = ()=> exportAboutBtn.click();
document.getElementById('importFile').addEventListener('change', (e)=>{
  document.getElementById('importAbout').files = e.target.files; // no direct set, so we trigger handler below instead:
  const f = e.target.files && e.target.files[0];
  if(!f) return;
  const reader = new FileReader();
  reader.onload = (ev)=>{
    try{
      const data = JSON.parse(ev.target.result);
      saveProfile(data);
      // refresh form & preview
      location.reload();
    }catch(err){ alert('Import xatolik: '+err.message); }
  };
  reader.readAsText(f);
});

/* Clear all localStorage */
document.getElementById('clearStorage').onclick = ()=>{
  if(!confirm('Barcha localStorage maʼlumotlarini o‘chirilsinmi?')) return;
  localStorage.clear();
  alert('Tugatildi. Sahifani yangilang.');
};

/* Pronunciation tool link — opens small app window (we included earlier script examples) */
document.getElementById('openPronounce').onclick = ()=>{
  // opens a new tab with the pronunciation tool (you can replace URL with hosted tool)
  const w = window.open('', '_blank');
  // embed a minimal pronunciation UI that expects words.json at site root (if present)
  w.document.write(`<html><head><meta charset="utf-8"><title>Talaffuz</title></head><body><h3 style="font-family:Arial">Talaffuz oynasi</h3><p>Agar siz words.json faylini sayt katalogiga joylagan bo‘lsangiz, u bu yerda ishlaydi.</p><p>Keyingi qadamlar: words.json joylang va bu sahifani qayta yuklang.</p></body></html>`);
};

/* Words file upload (for big wordlists) */
const wordsFileInput = document.getElementById('wordsFile');
document.getElementById('uploadWords').onclick = ()=> wordsFileInput.click();
wordsFileInput.addEventListener('change', (e)=>{
  const f = e.target.files && e.target.files[0]; if(!f) return;
  const reader = new FileReader();
  reader.onload = ev=>{
    try{
      const arr = JSON.parse(ev.target.result);
      if(!Array.isArray(arr)) throw new Error('JSON must be array of strings');
      // store in localStorage under words_key
      localStorage.setItem('words_list', JSON.stringify(arr));
      document.getElementById('wordsHint').textContent = 'words.json muvaffaqiyatli yuklandi ('+arr.length+' ta so‘z). LocalStorage da saqlandi.';
      alert('So‘zlar yuklandi va localStorage ga saqlandi.');
    }catch(err){ alert('Yuklashda xatolik: '+err.message); }
  };
  reader.readAsText(f);
});

/* Preview on page load */
renderPreview(loadProfile());

/* show home initially */
showPage('home');

</script>
</body>
</html>

