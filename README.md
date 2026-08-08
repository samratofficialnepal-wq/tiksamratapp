<!DOCTYPE html>
<html lang="ne">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fake Profile Prank Maker</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<style>
  :root{
    --bg:#000000;
    --panel:#121212;
    --line:#242424;
    --text:#ffffff;
    --dim:#a8a8a8;
    --pink:#fe2c55;
    --cyan:#25f4ee;
    --editor-bg:#0b0b0b;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif;
    background:linear-gradient(160deg,#0a0a0a 0%, #151016 45%, #0a0a0a 100%);
    color:var(--text);
    min-height:100vh;
    display:flex;
    flex-direction:column;
    align-items:center;
    padding:24px 16px 60px;
  }
  h1{
    font-size:20px;
    font-weight:700;
    margin:6px 0 2px;
    letter-spacing:.3px;
  }
  .subtitle{
    color:var(--dim);
    font-size:13px;
    margin-bottom:22px;
    text-align:center;
  }
  .warn{
    max-width:420px;
    background:#1a1a1a;
    border:1px solid #2c2c2c;
    border-left:3px solid var(--pink);
    padding:10px 14px;
    border-radius:8px;
    font-size:12px;
    color:var(--dim);
    margin-bottom:22px;
    line-height:1.5;
  }
  .layout{
    display:flex;
    gap:28px;
    flex-wrap:wrap;
    justify-content:center;
    align-items:flex-start;
    width:100%;
    max-width:900px;
  }

  /* ---------- EDITOR ---------- */
  .editor{
    background:var(--editor-bg);
    border:1px solid var(--line);
    border-radius:16px;
    padding:20px;
    width:320px;
    flex-shrink:0;
  }
  .editor h2{
    font-size:13px;
    text-transform:uppercase;
    letter-spacing:.08em;
    color:var(--dim);
    margin:0 0 14px;
  }
  .field{
    margin-bottom:14px;
  }
  .field label{
    display:block;
    font-size:11px;
    color:var(--dim);
    margin-bottom:5px;
  }
  .field input[type=text], .field textarea{
    width:100%;
    background:#1c1c1c;
    border:1px solid #2c2c2c;
    color:var(--text);
    padding:9px 10px;
    border-radius:8px;
    font-size:13.5px;
    outline:none;
    font-family:inherit;
  }
  .field textarea{resize:vertical;min-height:50px;}
  .field input:focus, .field textarea:focus{border-color:var(--pink);}
  .row2{display:flex;gap:10px;}
  .row2 .field{flex:1;}

  .toggle-row{
    display:flex;
    align-items:center;
    justify-content:space-between;
    background:#1c1c1c;
    border:1px solid #2c2c2c;
    padding:10px 12px;
    border-radius:8px;
    margin-bottom:14px;
  }
  .toggle-row span{font-size:13px;}
  .switch{
    position:relative;
    width:38px;
    height:22px;
    flex-shrink:0;
  }
  .switch input{opacity:0;width:0;height:0;}
  .slider{
    position:absolute;inset:0;
    background:#3a3a3a;
    border-radius:22px;
    cursor:pointer;
    transition:.2s;
  }
  .slider:before{
    content:"";
    position:absolute;
    width:16px;height:16px;
    left:3px;top:3px;
    background:white;
    border-radius:50%;
    transition:.2s;
  }
  .switch input:checked + .slider{background:var(--pink);}
  .switch input:checked + .slider:before{transform:translateX(16px);}

  .upload-btn{
    display:block;
    width:100%;
    text-align:center;
    background:#1c1c1c;
    border:1px dashed #3a3a3a;
    color:var(--dim);
    padding:10px;
    border-radius:8px;
    font-size:12.5px;
    cursor:pointer;
    margin-bottom:14px;
  }
  .upload-btn:hover{border-color:var(--pink);color:var(--text);}

  .download-btn{
    width:100%;
    background:linear-gradient(90deg,var(--pink),#ff5c7c);
    border:none;
    color:white;
    padding:12px;
    border-radius:10px;
    font-weight:700;
    font-size:13.5px;
    cursor:pointer;
    margin-top:4px;
    letter-spacing:.02em;
  }
  .download-btn:active{transform:scale(.98);}

  /* ---------- PHONE PREVIEW ---------- */
  .phone-wrap{
    background:#ffffff;
    border:10px solid #1a1a1a;
    border-radius:38px;
    padding:0;
    width:300px;
    box-shadow:0 20px 60px rgba(0,0,0,.6);
    overflow:hidden;
  }
  .status-bar{
    height:26px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 18px;
    font-size:11px;
    color:#111;
    font-weight:600;
    background:#fff;
  }
  #capture{
    background:#ffffff;
    padding-bottom:6px;
    color:#111;
  }
  .topbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:10px 14px 4px;
    position:relative;
    font-size:15px;
    font-weight:700;
    color:#111;
  }
  .topbar .icon-btn{display:flex;align-items:center;justify-content:center;color:#111;}
  .topbar .right-icons{display:flex;align-items:center;gap:16px;}

  .profile-block{
    text-align:center;
    padding:6px 20px 0;
  }
  .avatar{
    width:88px;height:88px;
    border-radius:50%;
    margin:6px auto 10px;
    background:#e4e4e4 center/cover no-repeat;
    border:1.5px solid #eee;
    position:relative;
  }
  .avatar:after{
    content:"";
    position:absolute;
    right:-2px;bottom:0px;
    width:22px;height:22px;
    border-radius:50%;
    background:#fe2c55;
    border:2px solid #fff;
  }
  .avatar:before{
    content:"+";
    position:absolute;
    right:0px;bottom:1px;
    width:22px;height:22px;
    border-radius:50%;
    color:#fff;
    font-size:15px;
    font-weight:700;
    display:flex;
    align-items:center;
    justify-content:center;
    z-index:1;
  }
  .handle-row{
    display:flex;
    align-items:center;
    justify-content:center;
    gap:5px;
    font-weight:700;
    font-size:17px;
    color:#111;
  }
  .verified-badge{
    width:15px;height:15px;
    display:inline-flex;
    flex-shrink:0;
  }
  .username{
    color:#8e8e8e;
    font-size:13.5px;
    margin-top:2px;
  }

  .stats{
    display:flex;
    justify-content:center;
    align-items:stretch;
    gap:0;
    margin:16px 0 14px;
    padding:0 30px;
  }
  .stat{flex:1;text-align:center;padding:0 6px;position:relative;min-width:0;}
  .stat:not(:first-child):before{
    content:"";
    position:absolute;
    left:0;top:4px;bottom:4px;
    width:1px;
    background:#eee;
  }
  .stat b{display:block;font-size:16px;font-weight:800;color:#111;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
  .stat span{font-size:11px;color:#8e8e8e;white-space:nowrap;}

  .action-row{
    display:flex;
    align-items:center;
    gap:8px;
    padding:0 20px;
    margin-bottom:14px;
  }
  .follow-btn{
    flex:1;
    height:42px;
    background:linear-gradient(90deg,#fe2c55,#ff3f5e);
    color:#fff;
    border:none;
    padding:0 12px;
    border-radius:21px;
    font-weight:700;
    font-size:15px;
    box-shadow:0 4px 10px rgba(254,44,85,.25);
  }
  .msg-btn{
    flex:0 0 auto;
    width:42px;height:42px;
    border-radius:50%;
    background:#f0f0f0;
    color:#111;
    border:none;
    font-size:13px;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:0;
  }
  .bio{
    text-align:center;
    font-size:13px;
    color:#333;
    padding:0 26px;
    margin-bottom:14px;
    line-height:1.5;
    white-space:pre-wrap;
    font-weight:500;
  }
  .tabs{
    display:flex;
    justify-content:space-between;
    align-items:center;
    border-top:1px solid #eee;
    padding:8px 18px;
  }
  .tab{
    flex:1;
    text-align:center;
    padding:10px 0 8px;
    font-size:18px;
    color:#bbb;
    position:relative;
  }
  .tab.active{color:#fe2c55;}
  .tab.active:after{
    content:"";
    position:absolute;
    bottom:0;left:50%;
    transform:translateX(-50%);
    width:24px;height:2px;
    background:#fe2c55;
  }
  .grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:1.5px;
    background:#fff;
    min-height:70px;
    align-items:center;
    justify-items:center;
    position:relative;
  }
  .grid:before{
    content:"Add a post to get started!";
    position:absolute;
    color:#aaa;
    font-size:12.5px;
    top:50%;left:50%;
    transform:translate(-50%,-50%);
    width:100%;
    text-align:center;
  }
  .grid div{display:none;}
  .grid div:after{
    content:"▶ " attr(data-views);
    position:absolute;
    bottom:5px;left:5px;
    font-size:10px;
    color:#eee;
    font-weight:600;
  }
</style>
</head>
<body>

<h1>🎭 Fake Profile Prank Maker</h1>
<p class="subtitle">TikTok-style profile — friends lai prank dine ko lagi banaeko</p>
<div class="warn">
  Yo purai fake / entertainment purpose ko lagi ho. Real account hoina, kunai official app sanga sambandh xaina. Kripaya kunai lai dhoka dine niyat le use nagarnu, only for fun/prank among friends.
</div>

<div class="layout">

  <!-- EDITOR -->
  <div class="editor">
    <h2>Profile Edit Garnu</h2>

    <label class="upload-btn" for="dpInput">📷 DP / Profile Photo Upload Garnu</label>
    <input type="file" id="dpInput" accept="image/*" style="display:none">

    <div class="field">
      <label>Full Name</label>
      <input type="text" id="nameInput" value="Sagar Karki" maxlength="30">
    </div>

    <div class="field">
      <label>Username (@)</label>
      <input type="text" id="usernameInput" value="sagar.karki" maxlength="24">
    </div>

    <div class="toggle-row">
      <span>✅ Verified Blue Tick</span>
      <label class="switch">
        <input type="checkbox" id="verifiedToggle" checked>
        <span class="slider"></span>
      </label>
    </div>

    <div class="row2">
      <div class="field">
        <label>Following</label>
        <input type="text" id="followingInput" value="182">
      </div>
      <div class="field">
        <label>Followers</label>
        <input type="text" id="followersInput" value="1200000">
      </div>
    </div>

    <div class="field">
      <label>Total Likes</label>
      <input type="text" id="likesInput" value="15400000">
    </div>

    <div class="field">
      <label>Bio</label>
      <textarea id="bioInput">📍 Kathmandu, Nepal
✉️ business inquiries below 👇</textarea>
    </div>

    <button class="download-btn" id="confirmBtn" style="background:linear-gradient(90deg,#25d366,#1fb959);margin-bottom:10px;">✅ Confirm</button>
    <button class="download-btn" id="downloadBtn">⬇️ Screenshot Save Garnu</button>
    <div id="confirmMsg" style="display:none;text-align:center;font-size:12.5px;color:#25d366;margin-top:10px;font-weight:600;">✅ Profile Confirmed! Ready to prank 🎭</div>
  </div>

  <!-- PHONE PREVIEW -->
  <div class="phone-wrap">
    <div id="capture">
      <div class="topbar">
        <span class="icon-btn">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M15 18l-6-6 6-6"/></svg>
        </span>
        <span class="right-icons">
          <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8a6 6 0 0 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
          <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12v7a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-7"/><path d="M16 6l-4-4-4 4"/><path d="M12 2v14"/></svg>
        </span>
      </div>

      <div class="profile-block">
        <div class="avatar" id="avatarPreview"></div>
        <div class="handle-row">
          <span id="namePreview">Sagar Karki</span>
          <svg class="verified-badge" id="verifiedBadge" viewBox="0 0 24 24">
            <path fill="#20D5EC" d="M12 2l2.4 1.2 2.6-.6 1.6 2.2 2.6.8.1 2.7 1.9 1.9-1 2.5 1 2.5-1.9 1.9-.1 2.7-2.6.8-1.6 2.2-2.6-.6L12 22l-2.4-1.2-2.6.6-1.6-2.2-2.6-.8-.1-2.7L.8 13.8l1-2.3-1-2.5 1.9-1.9.1-2.7 2.6-.8 1.6-2.2 2.6.6z"/>
            <path fill="#fff" d="M10 15.2l-3-3 1.4-1.4L10 12.4l5.6-5.6L17 8.2z"/>
          </svg>
        </div>
        <div class="username" id="usernamePreview">@sagar.karki</div>
      </div>

      <div class="stats">
        <div class="stat"><b id="followingPreview">182</b><span>Following</span></div>
        <div class="stat" id="followersStat" style="cursor:pointer;"><b id="followersPreview">1.2M</b><span>Followers</span></div>
        <div class="stat"><b id="likesPreview">15.4M</b><span>Likes</span></div>
      </div>

      <div class="action-row">
        <button class="follow-btn">Follow</button>
        <button class="msg-btn">▾</button>
        <button id="miniConfirmBtn" title="Confirm" style="flex:0 0 auto;padding:0 14px;height:42px;border-radius:21px;background:transparent;border:1px solid #ddd;color:#0a8f4f;font-size:12px;font-weight:700;display:flex;align-items:center;justify-content:center;cursor:pointer;white-space:nowrap;">Confirm</button>
      </div>

      <div id="confirmedBadgeWrap" style="display:none;text-align:center;margin-bottom:12px;">
        <span style="display:inline-flex;align-items:center;gap:5px;background:#0f2e1a;color:#3ddc84;border:1px solid #1e5c37;padding:5px 12px;border-radius:20px;font-size:11.5px;font-weight:700;">
          ✅ Account Confirmed
        </span>
      </div>

      <div class="bio" id="bioPreview">📍 Kathmandu, Nepal
✉️ business inquiries below 👇</div>

      <div class="tabs">
        <div class="tab active">▦</div>
        <div class="tab" style="display:flex;align-items:center;justify-content:center;">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="4" y="10" width="16" height="10" rx="2"/>
            <path d="M8 10V7a4 4 0 0 1 8 0v3"/>
          </svg>
        </div>
        <div class="tab">♡</div>
      </div>

      <div class="grid">
        <div data-views="245K"></div>
        <div data-views="1.1M"></div>
        <div data-views="88K"></div>
        <div data-views="512K"></div>
        <div data-views="76K"></div>
        <div data-views="2.3M"></div>
      </div>
    </div>
  </div>

</div>

<div id="followersModal" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.72);z-index:50;align-items:center;justify-content:center;padding:20px;">
  <div style="background:#fafafa;border-radius:16px;width:100%;max-width:340px;max-height:82vh;display:flex;flex-direction:column;overflow:hidden;box-shadow:0 20px 60px rgba(0,0,0,.5);">
    <div style="display:flex;align-items:center;justify-content:space-between;padding:16px 16px 10px;">
      <span style="width:22px;"></span>
      <b style="font-size:16px;color:#111;">Followers</b>
      <button id="closeFollowersModal" style="background:none;border:none;color:#111;font-size:18px;cursor:pointer;line-height:1;">✕</button>
    </div>
    <div style="display:flex;border-bottom:1px solid #e5e5e5;">
      <div id="followingTab" style="flex:1;text-align:center;padding:10px 0;font-size:13px;color:#8e8e8e;font-weight:600;">Following <span id="followingTabCount"></span></div>
      <div id="followersTab" style="flex:1;text-align:center;padding:10px 0;font-size:13px;color:#111;font-weight:700;border-bottom:1.5px solid #111;">Followers <span id="followersTabCount"></span></div>
    </div>
    <div id="followersList" style="overflow-y:auto;padding:4px 14px;background:#fff;"></div>
  </div>
</div>

<script>
function formatNum(n){
  n = Number(n) || 0;
  if(n >= 1000000000) return (n/1000000000).toFixed(1).replace(/\.0$/,'') + 'B';
  if(n >= 1000000) return (n/1000000).toFixed(1).replace(/\.0$/,'') + 'M';
  if(n >= 1000) return (n/1000).toFixed(1).replace(/\.0$/,'') + 'K';
  return String(n);
}

const nameInput = document.getElementById('nameInput');
const usernameInput = document.getElementById('usernameInput');
const followingInput = document.getElementById('followingInput');
const followersInput = document.getElementById('followersInput');
const likesInput = document.getElementById('likesInput');
const bioInput = document.getElementById('bioInput');
const verifiedToggle = document.getElementById('verifiedToggle');
const dpInput = document.getElementById('dpInput');

const namePreview = document.getElementById('namePreview');
const usernamePreview = document.getElementById('usernamePreview');
const followingPreview = document.getElementById('followingPreview');
const followersPreview = document.getElementById('followersPreview');
const likesPreview = document.getElementById('likesPreview');
const bioPreview = document.getElementById('bioPreview');
const verifiedBadge = document.getElementById('verifiedBadge');
const avatarPreview = document.getElementById('avatarPreview');

function render(){
  namePreview.textContent = nameInput.value || 'Name';
  usernamePreview.textContent = '@' + (usernameInput.value.replace(/^@/,'') || 'username');
  followingPreview.textContent = formatNum(followingInput.value);
  followersPreview.textContent = formatNum(followersInput.value);
  likesPreview.textContent = formatNum(likesInput.value);
  bioPreview.textContent = bioInput.value;
  verifiedBadge.style.display = verifiedToggle.checked ? 'inline-flex' : 'none';
}

[nameInput, usernameInput, followingInput, followersInput, likesInput, bioInput].forEach(el=>{
  el.addEventListener('input', render);
});
verifiedToggle.addEventListener('change', render);

dpInput.addEventListener('change', (e)=>{
  const file = e.target.files[0];
  if(!file) return;
  const reader = new FileReader();
  reader.onload = (ev)=>{
    avatarPreview.style.backgroundImage = `url(${ev.target.result})`;
  };
  reader.readAsDataURL(file);
});

const confirmBtn = document.getElementById('confirmBtn');
const confirmMsg = document.getElementById('confirmMsg');
const allFields = [nameInput, usernameInput, followingInput, followersInput, likesInput, bioInput, verifiedToggle, dpInput];
let isConfirmed = false;
const confirmedBadgeWrap = document.getElementById('confirmedBadgeWrap');

confirmBtn.addEventListener('click', ()=>{
  isConfirmed = !isConfirmed;
  allFields.forEach(el => el.disabled = isConfirmed);
  if(isConfirmed){
    confirmBtn.textContent = '✏️ Edit Again';
    confirmBtn.style.background = 'linear-gradient(90deg,#555,#333)';
    confirmMsg.style.display = 'block';
    confirmedBadgeWrap.style.display = 'block';
  } else {
    confirmBtn.textContent = '✅ Confirm';
    confirmBtn.style.background = 'linear-gradient(90deg,#25d366,#1fb959)';
    confirmMsg.style.display = 'none';
    confirmedBadgeWrap.style.display = 'none';
  }
  syncMiniConfirm();
});

/* ---------- Followers list modal ---------- */
const FIRST_NAMES = ["Aayush","Bishal","Sujata","Rojina","Prakash","Anita","Sandesh","Nabin","Sabina","Rojan","Kritika","Manish","Puja","Suraj","Anisha","Bikash","Sarita","Rabin","Pratima","Dipesh","Sunita","Rajan","Nirmala","Sagar","Kabita","Bibek","Shristi","Arjun","Rekha","Dinesh","Sabin","Rachana","Prashant","Sunil","Mina","Bishwas","Rupa","Sanjay","Kamala","Sushant","Ramesh","Anjali","Roshan","Sabnam","Dipak","Sabita","Yubraj","Shova","Milan","Rita"];
const LAST_NAMES = ["Shrestha","Sharma","Karki","Thapa","Gurung","Basnet","Adhikari","Rai","Magar","Poudel","Khadka","Bhandari","Tamang","Lama","Chettri","Bogati","Neupane","Bista","Subedi","KC"];

function generateFollowers(count){
  const list = [];
  const BG_COLORS = ['#d32f2f','#1976d2','#388e3c','#f57c00','#512da8','#00796b','#c2185b','#5d4037','#455a64','#7b1fa2'];
  const QUOTES = ["ALWAYS SMILE","YOU'RE DOING GREAT","personal space","BE KIND","GOOD VIBES","stay wild","one day at a time","chase the sun"];
  for(let i=0;i<count;i++){
    const fn = FIRST_NAMES[Math.floor(Math.random()*FIRST_NAMES.length)];
    const ln = LAST_NAMES[Math.floor(Math.random()*LAST_NAMES.length)];

    // realistic varied username styles like the reference: "ana.w", "_wr", ".shahicks", "jules.duval"
    const style = Math.floor(Math.random()*4);
    let uname;
    if(style === 0) uname = fn.toLowerCase() + "." + ln[0].toLowerCase();
    else if(style === 1) uname = "_" + fn[0].toLowerCase() + ln[0].toLowerCase();
    else if(style === 2) uname = "." + fn.toLowerCase() + ln.toLowerCase();
    else uname = fn.toLowerCase() + "." + ln.toLowerCase();

    const isQuoteCard = Math.random() < 0.35;
    const initial = (fn[0] + ln[0]).toUpperCase();
    const color = BG_COLORS[Math.floor(Math.random()*BG_COLORS.length)];
    const quote = QUOTES[Math.floor(Math.random()*QUOTES.length)];

    list.push({name: fn + " " + ln, uname, initial, color, isQuoteCard, quote});
  }
  return list;
}

const followersModal = document.getElementById('followersModal');
const followersList = document.getElementById('followersList');
const followersStat = document.getElementById('followersStat');
const closeFollowersModal = document.getElementById('closeFollowersModal');
const followingTabCount = document.getElementById('followingTabCount');
const followersTabCount = document.getElementById('followersTabCount');
let cachedFollowers = null;

followersStat.addEventListener('click', ()=>{
  followingTabCount.textContent = formatNum(followingInput.value);
  followersTabCount.textContent = formatNum(followersInput.value);
  if(!cachedFollowers){
    cachedFollowers = generateFollowers(100);
    followersList.innerHTML = cachedFollowers.map(f => {
      const avatar = f.isQuoteCard
        ? `<div style="width:44px;height:44px;border-radius:50%;background:#111;display:flex;align-items:center;justify-content:center;flex-shrink:0;overflow:hidden;">
             <span style="font-size:7px;font-weight:800;color:#fff;text-align:center;line-height:1.15;letter-spacing:.02em;padding:2px;">${f.quote}</span>
           </div>`
        : `<div style="width:44px;height:44px;border-radius:50%;background:${f.color};display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;color:#fff;flex-shrink:0;letter-spacing:.3px;">${f.initial}</div>`;
      return `<div style="display:flex;align-items:center;gap:11px;padding:9px 2px;border-bottom:1px solid #f2f2f2;">
        ${avatar}
        <div style="flex:1;min-width:0;">
          <div style="font-size:13.5px;font-weight:700;color:#111;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${f.uname}</div>
          <div style="font-size:12.5px;color:#8e8e8e;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${f.name}</div>
        </div>
        <button style="flex-shrink:0;background:#0095f6;border:none;color:#fff;font-size:11.5px;font-weight:700;padding:7px 12px;border-radius:6px;letter-spacing:.02em;">FOLLOW BACK</button>
      </div>`;
    }).join('');
  }
  followersModal.style.display = 'flex';
});

closeFollowersModal.addEventListener('click', ()=> followersModal.style.display = 'none');
followersModal.addEventListener('click', (e)=>{ if(e.target === followersModal) followersModal.style.display = 'none'; });

/* ---------- mini confirm button (in profile action row) synced with main confirm ---------- */
const miniConfirmBtn = document.getElementById('miniConfirmBtn');
function syncMiniConfirm(){
  if(isConfirmed){
    miniConfirmBtn.textContent = 'Confirmed';
    miniConfirmBtn.style.background = '#3ddc84';
    miniConfirmBtn.style.color = '#06210f';
    miniConfirmBtn.style.borderColor = '#3ddc84';
  } else {
    miniConfirmBtn.textContent = 'Confirm';
    miniConfirmBtn.style.background = 'transparent';
    miniConfirmBtn.style.color = '#3ddc84';
    miniConfirmBtn.style.borderColor = '#333';
  }
}
miniConfirmBtn.addEventListener('click', ()=> confirmBtn.click());

document.getElementById('downloadBtn').addEventListener('click', ()=>{
  const target = document.querySelector('.phone-wrap');
  html2canvas(target, {backgroundColor:'#000000', scale:3}).then(canvas=>{
    const link = document.createElement('a');
    link.download = 'fake-profile-prank.png';
    link.href = canvas.toDataURL('image/png');
    link.click();
  });
});

render();
</script>

</body>
</html>
