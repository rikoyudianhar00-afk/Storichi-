<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BAZAAR. — Pasar Universal</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,500;1,9..144,600&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
/* ============ TOKENS ============ */
:root{
  --espresso-950:#180F0A;
  --espresso-900:#251609;
  --espresso-850:#2E1B0F;
  --muscovado-800:#472A17;
  --muscovado-700:#6B4227;
  --muscovado-600:#8C5A34;
  --caramel-500:#B97A3E;
  --caramel-400:#D08F4C;
  --sugar-300:#E3B478;
  --sugar-200:#EFCB9C;
  --cream-100:#F6E7CF;
  --cream-50:#FBF2E3;
  --rust-600:#9C4A2E;
  --ink:#1B120C;
  --line: rgba(246,231,207,.14);
  --shadow: 0 14px 40px rgba(10,5,2,.45);
  --shadow-sm: 0 6px 16px rgba(10,5,2,.3);
  --radius: 16px;
  --radius-sm: 10px;
  --ff-display: "Fraunces", serif;
  --ff-body: "Manrope", sans-serif;
}
*{box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  margin:0;
  font-family:var(--ff-body);
  background:var(--espresso-950);
  color:var(--cream-100);
  min-height:100vh;
  -webkit-font-smoothing:antialiased;
}
img{max-width:100%;display:block;}
button{font-family:inherit;}
a{color:inherit;}
::selection{background:var(--caramel-500);color:var(--espresso-950);}
:focus-visible{outline:2px solid var(--sugar-300);outline-offset:2px;border-radius:4px;}
.hidden{display:none !important;}

/* ============ SCROLLBAR ============ */
::-webkit-scrollbar{width:10px;}
::-webkit-scrollbar-track{background:var(--espresso-950);}
::-webkit-scrollbar-thumb{background:var(--muscovado-700);border-radius:8px;}

/* ============ TEXTURE / ANIMATED BG ============ */
.grain-layer{
  position:fixed;inset:0;pointer-events:none;z-index:0;opacity:.05;mix-blend-mode:overlay;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}

/* ============ NAV ============ */
header.nav{
  position:sticky;top:0;z-index:40;
  background:rgba(24,15,10,.86);
  backdrop-filter:blur(10px);
  border-bottom:1px solid var(--line);
}
.nav-inner{
  max-width:1180px;margin:0 auto;padding:14px 22px;
  display:flex;align-items:center;gap:18px;flex-wrap:wrap;
}
.brand{display:flex;align-items:baseline;gap:2px;cursor:pointer;user-select:none;flex-shrink:0;}
.brand-word{
  font-family:var(--ff-display);font-style:italic;font-weight:600;font-size:26px;
  letter-spacing:.5px;color:var(--cream-50);
}
.brand-dot{
  width:9px;height:9px;border-radius:50% 50% 50% 45%;
  background:radial-gradient(circle at 32% 28%, var(--sugar-200), var(--caramel-500) 65%, var(--rust-600));
  display:inline-block;margin-left:3px;transform-origin:top center;
  animation:drip 2.6s ease-in-out infinite;
  box-shadow:0 0 8px rgba(208,143,76,.6);
}
@keyframes drip{
  0%,100%{transform:translateY(0) scaleY(1);}
  40%{transform:translateY(1px) scaleY(1.18);}
  55%{transform:translateY(3px) scaleY(.9);}
  70%{transform:translateY(0) scaleY(1.05);}
}
.tagline-mini{font-size:11px;color:var(--sugar-300);letter-spacing:.12em;text-transform:uppercase;margin-left:6px;display:none;}
@media(min-width:760px){.tagline-mini{display:inline;}}

.search-wrap{
  flex:1 1 220px;min-width:160px;
  display:flex;align-items:center;gap:8px;
  background:var(--espresso-900);border:1px solid var(--line);
  border-radius:999px;padding:9px 16px;
  transition:border-color .2s ease, box-shadow .2s ease;
}
.search-wrap:focus-within{border-color:var(--caramel-500);box-shadow:0 0 0 3px rgba(185,122,62,.18);}
.search-wrap input{
  flex:1;background:none;border:none;color:var(--cream-100);font-size:14px;font-family:var(--ff-body);
}
.search-wrap input::placeholder{color:#9c7c5c;}
.search-wrap svg{flex-shrink:0;opacity:.6;}

.nav-actions{display:flex;align-items:center;gap:10px;margin-left:auto;flex-wrap:wrap;}

.btn{
  font-family:var(--ff-body);font-weight:700;font-size:13.5px;
  border-radius:999px;padding:10px 18px;border:1px solid transparent;
  cursor:pointer;transition:transform .15s ease, box-shadow .2s ease, background .2s ease, border-color .2s ease;
  white-space:nowrap;letter-spacing:.01em;
}
.btn:active{transform:scale(.97);}
.btn-primary{background:linear-gradient(135deg,var(--caramel-400),var(--rust-600));color:var(--cream-50);box-shadow:var(--shadow-sm);}
.btn-primary:hover{box-shadow:0 8px 22px rgba(185,122,62,.4);transform:translateY(-1px);}
.btn-ghost{background:transparent;border-color:var(--line);color:var(--cream-100);}
.btn-ghost:hover{border-color:var(--caramel-500);color:var(--sugar-200);}
.btn-outline{background:transparent;border-color:var(--muscovado-600);color:var(--sugar-200);}
.btn-outline:hover{background:rgba(185,122,62,.12);}
.btn-sm{padding:7px 13px;font-size:12.5px;}
.btn-danger{background:rgba(156,74,46,.16);color:#e8a988;border-color:rgba(156,74,46,.4);}
.btn-danger:hover{background:rgba(156,74,46,.3);}
.btn-block{width:100%;}
.btn[disabled]{opacity:.5;cursor:not-allowed;}

.seller-chip{
  display:flex;align-items:center;gap:8px;background:var(--muscovado-800);
  border:1px solid var(--line);border-radius:999px;padding:5px 14px 5px 5px;cursor:pointer;
  transition:border-color .2s;
}
.seller-chip:hover{border-color:var(--caramel-500);}
.seller-chip .avatar-mini{width:26px;height:26px;border-radius:50%;object-fit:cover;background:var(--caramel-500);}
.seller-chip span{font-size:13px;font-weight:700;color:var(--cream-50);}

/* ============ HERO ============ */
.hero{
  position:relative;overflow:hidden;
  background:linear-gradient(120deg,var(--espresso-950),var(--espresso-900) 35%,var(--muscovado-800) 70%,var(--espresso-900));
  background-size:300% 300%;
  animation:heroShift 18s ease infinite;
  padding:64px 22px 84px;
  border-bottom:1px solid var(--line);
}
@keyframes heroShift{
  0%{background-position:0% 50%;}
  50%{background-position:100% 50%;}
  100%{background-position:0% 50%;}
}
.granules{position:absolute;inset:0;pointer-events:none;overflow:hidden;}
.granule{
  position:absolute;bottom:-10px;border-radius:50%;
  background:radial-gradient(circle at 35% 30%, var(--sugar-200), var(--caramel-500) 70%);
  opacity:.55;filter:blur(.2px);
  animation-name:rise;animation-timing-function:linear;animation-iteration-count:infinite;
}
@keyframes rise{
  0%{transform:translateY(0) translateX(0);opacity:0;}
  10%{opacity:.6;}
  90%{opacity:.35;}
  100%{transform:translateY(-620px) translateX(var(--drift,20px));opacity:0;}
}
.hero-inner{max-width:1180px;margin:0 auto;position:relative;z-index:2;
  animation:fadeUp .9s cubic-bezier(.2,.8,.2,1) both;}
@keyframes fadeUp{from{opacity:0;transform:translateY(18px);}to{opacity:1;transform:translateY(0);}}
.eyebrow{
  display:inline-flex;align-items:center;gap:8px;font-size:12px;font-weight:700;
  letter-spacing:.14em;text-transform:uppercase;color:var(--sugar-300);
  border:1px solid var(--muscovado-600);border-radius:999px;padding:6px 14px;margin-bottom:22px;
}
.eyebrow .pulse-dot{width:6px;height:6px;border-radius:50%;background:var(--sugar-300);animation:pulseDot 1.8s ease infinite;}
@keyframes pulseDot{0%,100%{opacity:.4;}50%{opacity:1;box-shadow:0 0 8px var(--sugar-300);}}
.hero h1{
  font-family:var(--ff-display);font-weight:600;font-style:italic;
  font-size:clamp(34px,6vw,58px);line-height:1.06;margin:0 0 18px;color:var(--cream-50);
  max-width:780px;
}
.hero h1 em{color:var(--sugar-300);font-style:italic;}
.hero p.lead{font-size:16.5px;line-height:1.65;color:#d8c2a4;max-width:560px;margin:0 0 30px;}
.hero-cta{display:flex;gap:14px;flex-wrap:wrap;}

.chip-row{
  max-width:1180px;margin:38px auto 0;padding:0 22px;
  display:flex;gap:10px;flex-wrap:wrap;position:relative;z-index:2;
}
.chip{
  background:rgba(251,242,227,.06);border:1px solid var(--line);color:var(--cream-100);
  border-radius:999px;padding:8px 16px;font-size:13px;font-weight:600;cursor:pointer;
  transition:all .2s ease;
}
.chip:hover{border-color:var(--caramel-500);}
.chip.active{background:linear-gradient(135deg,var(--caramel-400),var(--rust-600));border-color:transparent;color:var(--cream-50);box-shadow:var(--shadow-sm);}

/* drip divider */
.drip-divider{display:block;width:100%;height:34px;margin-top:-2px;position:relative;z-index:3;}
.drip-divider path{animation:bob 3.4s ease-in-out infinite;}
.drip-divider path:nth-child(2){animation-delay:.4s;}
.drip-divider path:nth-child(3){animation-delay:.9s;}
.drip-divider path:nth-child(4){animation-delay:1.3s;}
@keyframes bob{0%,100%{transform:translateY(0);}50%{transform:translateY(3px);}}

/* ============ MAIN / SECTIONS ============ */
main{max-width:1180px;margin:0 auto;padding:44px 22px 90px;position:relative;z-index:1;}
.section-head{display:flex;align-items:baseline;justify-content:space-between;gap:12px;margin-bottom:22px;flex-wrap:wrap;}
.section-head h2{font-family:var(--ff-display);font-style:italic;font-weight:600;font-size:26px;margin:0;color:var(--cream-50);}
.section-head .count{font-size:13px;color:#b89871;}

.grid{
  display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:20px;
}
.card{
  background:var(--espresso-900);border:1px solid var(--line);border-radius:var(--radius);
  overflow:hidden;cursor:pointer;transition:transform .25s ease, box-shadow .25s ease, border-color .25s ease;
  animation:cardIn .5s ease both;
}
@keyframes cardIn{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}
.card:hover{transform:translateY(-5px);box-shadow:var(--shadow);border-color:var(--caramel-500);}
.card-img{
  width:100%;aspect-ratio:4/3;object-fit:cover;background:linear-gradient(135deg,var(--muscovado-800),var(--espresso-900));
}
.card-img.placeholder{display:flex;align-items:center;justify-content:center;font-family:var(--ff-display);font-style:italic;font-size:34px;color:var(--muscovado-600);}
.card-body{padding:14px 15px 16px;}
.card-cat{font-size:10.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--sugar-300);margin-bottom:6px;}
.card-title{font-size:15px;font-weight:700;color:var(--cream-50);margin:0 0 8px;line-height:1.3;
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;}
.card-price{font-family:var(--ff-body);font-weight:800;font-size:16px;color:var(--sugar-200);font-variant-numeric:tabular-nums;}
.card-seller{margin-top:10px;font-size:12px;color:#b89871;display:flex;align-items:center;gap:6px;}
.card-seller .dot-sep{width:3px;height:3px;border-radius:50%;background:#b89871;}

.empty-state{
  text-align:center;padding:60px 20px;border:1px dashed var(--muscovado-700);border-radius:var(--radius);
  color:#c9ad87;
}
.empty-state h3{font-family:var(--ff-display);font-style:italic;font-size:22px;color:var(--cream-50);margin:0 0 8px;}
.empty-state p{font-size:14px;margin:0 0 18px;}

/* ============ MODAL (product detail) ============ */
.overlay{
  position:fixed;inset:0;z-index:60;display:flex;align-items:flex-end;justify-content:center;
  background:rgba(15,9,5,.7);backdrop-filter:blur(4px);
  opacity:0;pointer-events:none;transition:opacity .25s ease;
}
.overlay.open{opacity:1;pointer-events:auto;}
@media(min-width:760px){.overlay{align-items:center;}}
.modal-panel{
  background:var(--espresso-900);border:1px solid var(--line);width:100%;max-width:880px;
  max-height:92vh;overflow-y:auto;border-radius:22px 22px 0 0;
  transform:translateY(30px);transition:transform .3s cubic-bezier(.2,.8,.2,1);
  box-shadow:var(--shadow);
}
.overlay.open .modal-panel{transform:translateY(0);}
@media(min-width:760px){.modal-panel{border-radius:22px;}}
.modal-close{
  position:sticky;top:14px;float:right;margin:14px 14px 0 0;z-index:5;
  width:34px;height:34px;border-radius:50%;background:rgba(0,0,0,.4);border:1px solid var(--line);
  color:var(--cream-50);cursor:pointer;font-size:16px;display:flex;align-items:center;justify-content:center;
}
.modal-close:hover{background:rgba(0,0,0,.6);}
.modal-grid{display:grid;grid-template-columns:1fr;gap:0;}
@media(min-width:640px){.modal-grid{grid-template-columns:1fr 1fr;}}
.modal-img{width:100%;aspect-ratio:1/1;object-fit:cover;background:linear-gradient(135deg,var(--muscovado-800),var(--espresso-900));}
.modal-img.placeholder{display:flex;align-items:center;justify-content:center;font-family:var(--ff-display);font-style:italic;font-size:48px;color:var(--muscovado-600);}
.modal-content{padding:26px 26px 30px;}
.modal-cat{font-size:11px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--sugar-300);}
.modal-title{font-family:var(--ff-display);font-weight:600;font-size:24px;color:var(--cream-50);margin:8px 0 10px;line-height:1.2;}
.modal-price{font-size:24px;font-weight:800;color:var(--sugar-200);margin-bottom:16px;font-variant-numeric:tabular-nums;}
.modal-seller-link{
  display:inline-flex;align-items:center;gap:8px;padding:8px 14px 8px 8px;background:var(--espresso-950);
  border:1px solid var(--line);border-radius:999px;cursor:pointer;margin-bottom:18px;transition:border-color .2s;
}
.modal-seller-link:hover{border-color:var(--caramel-500);}
.modal-seller-link img{width:26px;height:26px;border-radius:50%;object-fit:cover;background:var(--caramel-500);}
.modal-desc{font-size:14.5px;line-height:1.75;color:#dccbb0;white-space:pre-wrap;margin-bottom:26px;}
.divider-line{border:none;border-top:1px solid var(--line);margin:22px 0;}
.comments-head{font-size:13px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--sugar-300);margin-bottom:14px;}
.comment-form{display:flex;flex-direction:column;gap:10px;margin-bottom:20px;}
.comment-list{display:flex;flex-direction:column;gap:14px;}
.comment-item{background:var(--espresso-950);border:1px solid var(--line);border-radius:12px;padding:12px 14px;}
.comment-item .c-head{display:flex;justify-content:space-between;font-size:12.5px;margin-bottom:5px;}
.comment-item .c-name{font-weight:700;color:var(--sugar-200);}
.comment-item .c-time{color:#8a6f52;}
.comment-item .c-text{font-size:13.5px;color:#dccbb0;line-height:1.5;}

/* ============ FORMS ============ */
.field{display:flex;flex-direction:column;gap:6px;margin-bottom:16px;}
.field label{font-size:12.5px;font-weight:700;color:var(--sugar-300);letter-spacing:.03em;}
.field .hint{font-size:11.5px;color:#8a6f52;font-weight:500;}
input[type=text],input[type=password],input[type=number],textarea,select{
  background:var(--espresso-950);border:1px solid var(--line);border-radius:var(--radius-sm);
  padding:11px 13px;color:var(--cream-100);font-family:var(--ff-body);font-size:14px;width:100%;
  transition:border-color .2s ease, box-shadow .2s ease;
}
input:focus,textarea:focus,select:focus{border-color:var(--caramel-500);box-shadow:0 0 0 3px rgba(185,122,62,.16);}
textarea{resize:vertical;min-height:100px;font-family:var(--ff-body);}
select{appearance:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='14' height='9'%3E%3Cpath d='M1 1l6 6 6-6' stroke='%23E3B478' stroke-width='2' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
  background-repeat:no-repeat;background-position:right 13px center;padding-right:34px;cursor:pointer;}
.row2{display:grid;grid-template-columns:1fr;gap:14px;}
@media(min-width:560px){.row2{grid-template-columns:1fr 1fr;}}
.upload-box{
  border:1.5px dashed var(--muscovado-600);border-radius:var(--radius-sm);padding:18px;text-align:center;
  cursor:pointer;transition:border-color .2s;position:relative;background:var(--espresso-950);
}
.upload-box:hover{border-color:var(--caramel-500);}
.upload-box input{position:absolute;inset:0;opacity:0;cursor:pointer;}
.upload-box .upv{font-size:12.5px;color:#b89871;}
.preview-img{width:100%;max-width:220px;border-radius:12px;margin-top:12px;aspect-ratio:1/1;object-fit:cover;}
.error-msg{font-size:12.5px;color:#e8a988;margin-top:-8px;margin-bottom:14px;}
.form-note{font-size:11.5px;color:#8a6f52;line-height:1.5;margin-top:-6px;margin-bottom:16px;}

/* ============ AUTH VIEW ============ */
.auth-wrap{max-width:420px;margin:20px auto 0;}
.auth-card{background:var(--espresso-900);border:1px solid var(--line);border-radius:var(--radius);padding:32px 28px;box-shadow:var(--shadow-sm);}
.auth-tabs{display:flex;gap:6px;background:var(--espresso-950);border-radius:999px;padding:4px;margin-bottom:26px;}
.auth-tab{flex:1;text-align:center;padding:9px;border-radius:999px;font-size:13px;font-weight:700;cursor:pointer;color:#b89871;transition:all .2s;}
.auth-tab.active{background:linear-gradient(135deg,var(--caramel-400),var(--rust-600));color:var(--cream-50);}
.auth-card h3{font-family:var(--ff-display);font-style:italic;font-weight:600;font-size:22px;margin:0 0 6px;color:var(--cream-50);}
.auth-card .sub{font-size:13px;color:#b89871;margin:0 0 22px;line-height:1.5;}

/* ============ SELLER PROFILE ============ */
.seller-banner{
  background:linear-gradient(120deg,var(--muscovado-800),var(--espresso-900) 60%);
  border:1px solid var(--line);border-radius:var(--radius);padding:32px 28px;margin-bottom:30px;
  display:flex;gap:20px;align-items:center;flex-wrap:wrap;
}
.seller-avatar{
  width:76px;height:76px;border-radius:50%;object-fit:cover;background:var(--caramel-500);
  border:3px solid var(--espresso-950);flex-shrink:0;
  display:flex;align-items:center;justify-content:center;font-family:var(--ff-display);font-style:italic;font-size:30px;color:var(--cream-50);
}
.seller-info h2{font-family:var(--ff-display);font-style:italic;font-weight:600;font-size:24px;margin:0 0 4px;color:var(--cream-50);}
.seller-info .bio{font-size:13.5px;color:#d8c2a4;max-width:480px;line-height:1.55;margin:6px 0 0;}
.love-btn{
  margin-left:auto;display:flex;align-items:center;gap:9px;background:var(--espresso-950);
  border:1px solid var(--line);border-radius:999px;padding:10px 18px;cursor:pointer;transition:all .2s;
}
.love-btn:hover{border-color:var(--rust-600);}
.love-btn.loved{background:rgba(156,74,46,.18);border-color:var(--rust-600);}
.love-btn svg{transition:transform .2s;}
.love-btn.loved svg{transform:scale(1.12);}
.love-count{font-weight:800;font-size:14px;color:var(--cream-50);}

/* ============ DASHBOARD ============ */
.dash-tabs{display:flex;gap:10px;margin-bottom:26px;flex-wrap:wrap;}
.dash-tab{padding:9px 18px;border-radius:999px;border:1px solid var(--line);font-size:13px;font-weight:700;cursor:pointer;color:#b89871;transition:all .2s;}
.dash-tab.active{background:var(--muscovado-800);border-color:var(--caramel-500);color:var(--cream-50);}
.list-row{
  display:flex;gap:14px;align-items:center;background:var(--espresso-900);border:1px solid var(--line);
  border-radius:var(--radius-sm);padding:12px;margin-bottom:12px;
}
.list-row img{width:58px;height:58px;border-radius:10px;object-fit:cover;background:var(--muscovado-800);flex-shrink:0;}
.list-row .info{flex:1;min-width:0;}
.list-row .info .t{font-weight:700;font-size:14px;color:var(--cream-50);margin-bottom:3px;
  white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.list-row .info .m{font-size:12px;color:#b89871;}
.list-row .actions{display:flex;gap:8px;flex-shrink:0;}

/* ============ TOASTS ============ */
#toast-container{position:fixed;bottom:20px;right:20px;z-index:100;display:flex;flex-direction:column;gap:10px;}
.toast{
  background:var(--espresso-900);border:1px solid var(--caramel-500);color:var(--cream-50);
  padding:13px 20px;border-radius:12px;font-size:13.5px;font-weight:600;box-shadow:var(--shadow);
  animation:toastIn .3s ease both;max-width:280px;
}
@keyframes toastIn{from{opacity:0;transform:translateX(20px);}to{opacity:1;transform:translateX(0);}}
.toast.err{border-color:var(--rust-600);}

/* ============ FOOTER ============ */
footer{border-top:1px solid var(--line);padding:30px 22px;text-align:center;color:#8a6f52;font-size:12.5px;}
footer .brand-word{font-size:18px;}

.loader-wrap{display:flex;align-items:center;justify-content:center;padding:80px 0;color:#b89871;font-size:13px;gap:10px;}
.spin{width:16px;height:16px;border:2px solid var(--muscovado-700);border-top-color:var(--sugar-300);border-radius:50%;animation:spin .7s linear infinite;}
@keyframes spin{to{transform:rotate(360deg);}}

@media (prefers-reduced-motion: reduce){
  *{animation-duration:.001ms !important;animation-iteration-count:1 !important;transition-duration:.001ms !important;}
}
</style>
</head>
<body>

<div class="grain-layer"></div>

<header class="nav">
  <div class="nav-inner">
    <div class="brand" onclick="navigate('#/')">
      <span class="brand-word">BAZAAR</span><span class="brand-dot"></span>
      <span class="tagline-mini">Segalanya bisa dijual</span>
    </div>
    <div class="search-wrap">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none"><circle cx="11" cy="11" r="7" stroke="#c9ad87" stroke-width="2"/><path d="M21 21l-4.3-4.3" stroke="#c9ad87" stroke-width="2" stroke-linecap="round"/></svg>
      <input id="search-input" type="text" placeholder="Cari produk, akun game, jasa...">
    </div>
    <div class="nav-actions" id="nav-actions"></div>
  </div>
</header>

<section class="hero">
  <div class="granules" id="granules"></div>
  <div class="hero-inner">
    <div class="eyebrow"><span class="pulse-dot"></span>Pasar untuk apa saja, milik siapa saja</div>
    <h1>Jual <em>apa pun</em>,<br>dari akun game sampai jasa joki.</h1>
    <p class="lead">BAZAAR adalah etalase terbuka: satu tempat untuk barang, jasa, akun game, joki rank, sampai hal-hal yang belum ada namanya. Buat toko dalam semenit, atau cukup datang dan lihat-lihat.</p>
    <div class="hero-cta">
      <button class="btn btn-primary" onclick="navigate('#/auth')">Mulai Berjualan</button>
      <button class="btn btn-ghost" onclick="document.getElementById('browse-anchor').scrollIntoView({behavior:'smooth'})">Lihat Etalase</button>
    </div>
  </div>
  <div class="chip-row" id="chip-row"></div>
</section>
<svg class="drip-divider" viewBox="0 0 1200 34" preserveAspectRatio="none">
  <path d="M0 0h1200v6c-40 18-80 18-120 4-40-16-80-16-120 0-40 16-80 16-120 0-40-16-80-16-120 0-40 16-80 16-120 0-40-16-80-16-120 0-40 16-80 16-120 0-40-16-80-16-120 0-40 16-80 16-120 0-40-16-80-16-120 0-20 8-40 12-60 8V0z" fill="#251609"/>
</svg>

<main>
  <!-- HOME VIEW -->
  <section id="view-home">
    <a id="browse-anchor"></a>
    <div class="section-head">
      <h2 id="home-heading">Etalase Semua Penjual</h2>
      <span class="count" id="home-count"></span>
    </div>
    <div id="home-grid"></div>
  </section>

  <!-- SELLER PROFILE VIEW -->
  <section id="view-seller" class="hidden"></section>

  <!-- AUTH VIEW -->
  <section id="view-auth" class="hidden">
    <div class="auth-wrap">
      <div class="auth-card">
        <div class="auth-tabs">
          <div class="auth-tab active" id="tab-login" onclick="switchAuthTab('login')">Masuk</div>
          <div class="auth-tab" id="tab-register" onclick="switchAuthTab('register')">Daftar Jadi Penjual</div>
        </div>
        <div id="auth-panel"></div>
      </div>
    </div>
  </section>

  <!-- DASHBOARD VIEW -->
  <section id="view-dashboard" class="hidden"></section>
</main>

<footer>
  <div class="brand"><span class="brand-word">BAZAAR</span><span class="brand-dot"></span></div>
  <p style="margin-top:10px;">Prototipe demo — akun &amp; kata sandi disimpan tanpa enkripsi backend. Jangan pakai kata sandi pentingmu.</p>
</footer>

<!-- PRODUCT MODAL -->
<div class="overlay" id="product-overlay" onclick="if(event.target===this)closeProductModal()">
  <div class="modal-panel">
    <button class="modal-close" onclick="closeProductModal()">✕</button>
    <div id="product-modal-content"></div>
  </div>
</div>

<div id="toast-container"></div>

<script>
/* ============================================================
   STORAGE HELPERS
============================================================ */
async function sset(key,val,shared){
  try{ return await window.storage.set(key, JSON.stringify(val), shared); }
  catch(e){ console.error('storage set failed',key,e); return null; }
}
async function sget(key,shared){
  try{ const r = await window.storage.get(key,shared); return r ? JSON.parse(r.value) : null; }
  catch(e){ return null; }
}
async function sdel(key,shared){
  try{ return await window.storage.delete(key,shared); }
  catch(e){ return null; }
}
async function slist(prefix,shared){
  try{ const r = await window.storage.list(prefix,shared); return (r && r.keys) ? r.keys : []; }
  catch(e){ return []; }
}

/* ============================================================
   STATE
============================================================ */
const DEFAULT_CATEGORIES = ['Akun Game','Jasa Joki','Top Up & Voucher','Elektronik','Fashion','Jasa Digital','Lainnya'];
let state = {
  sellers: {},      // id -> seller obj
  products: {},      // id -> product obj
  session: null,      // sellerId of logged-in seller
  activeCategory: 'Semua',
  searchTerm: '',
  authTab: 'login',
  dashTab: 'produk',
  editingProductId: null,
  confirmingDelete: null,
};

function esc(s){
  return String(s==null?'':s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function fmtIDR(n){
  n = Number(n)||0;
  return 'Rp' + n.toLocaleString('id-ID');
}
function fmtTime(ts){
  try{
    const d = new Date(ts);
    return d.toLocaleDateString('id-ID',{day:'numeric',month:'short',year:'numeric'});
  }catch(e){ return ''; }
}
function genId(){
  return 'id' + Date.now().toString(36) + Math.random().toString(36).slice(2,8);
}
function toast(msg, isErr){
  const c = document.getElementById('toast-container');
  const el = document.createElement('div');
  el.className = 'toast' + (isErr ? ' err' : '');
  el.textContent = msg;
  c.appendChild(el);
  setTimeout(()=>{ el.style.opacity='0'; el.style.transition='opacity .3s'; setTimeout(()=>el.remove(),300); }, 3200);
}

/* ============================================================
   INIT / DATA LOAD
============================================================ */
async function init(){
  buildGranules();
  const sessionData = await sget('session', false);
  state.session = sessionData && sessionData.sellerId ? sessionData.sellerId : null;

  await loadAllSellers();
  await loadAllProducts();
  await maybeSeed();

  renderNav();
  route();
  window.addEventListener('hashchange', route);
  document.getElementById('search-input').addEventListener('input', (e)=>{
    state.searchTerm = e.target.value.toLowerCase();
    if(!location.hash || location.hash === '#/') renderHome();
  });
}

async function loadAllSellers(){
  const keys = await slist('seller:', true);
  const vals = await Promise.all(keys.map(k => sget(k, true)));
  state.sellers = {};
  vals.forEach(v => { if(v && v.id) state.sellers[v.id] = v; });
}
async function loadAllProducts(){
  const keys = await slist('product:', true);
  const vals = await Promise.all(keys.map(k => sget(k, true)));
  state.products = {};
  vals.forEach(v => { if(v && v.id) state.products[v.id] = v; });
}

async function maybeSeed(){
  if(Object.keys(state.products).length > 0) return;
  const seeded = await sget('__seeded__', true);
  if(seeded) return;
  await sset('__seeded__', true, true);

  const sellerId = genId();
  const seller = {
    id: sellerId, username: 'tokokaramel', password: 'demo1234',
    shopName: 'Toko Warna Karamel', bio: 'Etalase contoh — jual akun game, jasa joki, dan barang preloved. Selamat datang di BAZAAR!',
    avatar: null, createdAt: Date.now()
  };
  await sset('seller:'+sellerId, seller, true);
  state.sellers[sellerId] = seller;

  const demo = [
    {name:'Akun Mobile Legends Mythic Glory', category:'Akun Game', price:850000, description:'Akun ML rank Mythic Glory, skin lengkap, emblem full, bind email tersedia. Aman & bisa ganti data setelah transaksi.'},
    {name:'Jasa Joki Valorant ke Immortal', category:'Jasa Joki', price:250000, description:'Joki rank Valorant dari Diamond ke Immortal. Dikerjakan manual, aman dari deteksi, estimasi 3-5 hari.'},
    {name:'Sepatu Sneakers Preloved Size 42', category:'Fashion', price:320000, description:'Sepatu sneakers bekas pakai wajar, kondisi 85%, box masih ada. Cocok untuk harian.'},
    {name:'Jasa Desain Logo & Branding', category:'Jasa Digital', price:150000, description:'Desain logo custom untuk bisnis atau brand pribadi. Termasuk 2x revisi dan file source.'},
  ];
  for(const d of demo){
    const pid = genId();
    const p = {id:pid, sellerId, name:d.name, category:d.category, price:d.price, description:d.description, image:null, createdAt: Date.now()};
    await sset('product:'+pid, p, true);
    state.products[pid] = p;
  }
}

function buildGranules(){
  const wrap = document.getElementById('granules');
  let html = '';
  for(let i=0;i<22;i++){
    const size = 3 + Math.random()*6;
    const left = Math.random()*100;
    const dur = 9 + Math.random()*10;
    const delay = Math.random()*10;
    const drift = (Math.random()*60-30).toFixed(0)+'px';
    html += `<span class="granule" style="width:${size}px;height:${size}px;left:${left}%;--drift:${drift};animation-duration:${dur}s;animation-delay:-${delay}s;"></span>`;
  }
  wrap.innerHTML = html;
}

/* ============================================================
   ROUTER
============================================================ */
function navigate(hash){ location.hash = hash; }

function route(){
  const hash = location.hash || '#/';
  const parts = hash.replace('#/','').split('/').filter(Boolean);

  hideAllViews();

  if(parts[0] === 'seller' && parts[1]){
    showView('view-seller');
    renderSellerProfile(parts[1]);
  } else if(parts[0] === 'auth'){
    showView('view-auth');
    renderAuth();
  } else if(parts[0] === 'dashboard'){
    if(!state.session){ navigate('#/auth'); return; }
    showView('view-dashboard');
    renderDashboard();
  } else {
    showView('view-home');
    renderHome();
  }
  window.scrollTo({top:0, behavior:'instant' in window ? 'instant' : 'auto'});
}
function hideAllViews(){
  ['view-home','view-seller','view-auth','view-dashboard'].forEach(id=>{
    document.getElementById(id).classList.add('hidden');
  });
}
function showView(id){ document.getElementById(id).classList.remove('hidden'); }

/* ============================================================
   NAV RENDER
============================================================ */
function renderNav(){
  const el = document.getElementById('nav-actions');
  if(state.session && state.sellers[state.session]){
    const s = state.sellers[state.session];
    el.innerHTML = `
      <button class="btn btn-ghost btn-sm" onclick="navigate('#/dashboard')">Dashboard</button>
      <div class="seller-chip" onclick="navigate('#/seller/${s.id}')">
        ${s.avatar ? `<img class="avatar-mini" src="${s.avatar}">` : `<span class="avatar-mini" style="display:flex;align-items:center;justify-content:center;font-family:var(--ff-display);font-style:italic;font-size:12px;">${esc((s.shopName||'?')[0])}</span>`}
        <span>${esc(s.shopName)}</span>
      </div>
      <button class="btn btn-outline btn-sm" onclick="logout()">Keluar</button>
    `;
  } else {
    el.innerHTML = `<button class="btn btn-primary btn-sm" onclick="navigate('#/auth')">Masuk / Daftar Penjual</button>`;
  }
}

/* ============================================================
   HOME VIEW
============================================================ */
function renderChips(){
  const cats = new Set();
  Object.values(state.products).forEach(p => cats.add(p.category));
  const list = ['Semua', ...Array.from(cats)];
  const row = document.getElementById('chip-row');
  row.innerHTML = list.map(c => `<div class="chip ${state.activeCategory===c?'active':''}" onclick="setCategory('${esc(c).replace(/'/g,"\\'")}')">${esc(c)}</div>`).join('');
}
function setCategory(cat){
  state.activeCategory = cat;
  renderChips();
  renderHome();
}

function productCardHtml(p){
  const seller = state.sellers[p.sellerId];
  const sellerName = seller ? seller.shopName : 'Penjual';
  const img = p.image
    ? `<img class="card-img" src="${p.image}" alt="${esc(p.name)}">`
    : `<div class="card-img placeholder">${esc((p.category||'?')[0])}</div>`;
  return `
    <div class="card" onclick="openProduct('${p.id}')">
      ${img}
      <div class="card-body">
        <div class="card-cat">${esc(p.category)}</div>
        <h3 class="card-title">${esc(p.name)}</h3>
        <div class="card-price">${fmtIDR(p.price)}</div>
        <div class="card-seller">
          <span>${esc(sellerName)}</span>
        </div>
      </div>
    </div>
  `;
}

function renderHome(){
  renderChips();
  let list = Object.values(state.products);
  if(state.activeCategory && state.activeCategory !== 'Semua'){
    list = list.filter(p => p.category === state.activeCategory);
  }
  if(state.searchTerm){
    list = list.filter(p =>
      (p.name||'').toLowerCase().includes(state.searchTerm) ||
      (p.description||'').toLowerCase().includes(state.searchTerm)
    );
  }
  list.sort((a,b)=> (b.createdAt||0) - (a.createdAt||0));

  document.getElementById('home-count').textContent = list.length + ' produk';
  const grid = document.getElementById('home-grid');
  if(list.length === 0){
    grid.innerHTML = `
      <div class="empty-state">
        <h3>Belum ada produk di sini</h3>
        <p>Coba kategori lain, atau jadilah penjual pertama yang mengisi etalase ini — barang, jasa, akun game, apa saja.</p>
        <button class="btn btn-primary" onclick="navigate('#/auth')">Daftar Jadi Penjual</button>
      </div>`;
    return;
  }
  grid.className = 'grid';
  grid.innerHTML = list.map(productCardHtml).join('');
}

/* ============================================================
   PRODUCT MODAL
============================================================ */
async function openProduct(id){
  const p = state.products[id];
  if(!p) return;
  const seller = state.sellers[p.sellerId];
  const img = p.image
    ? `<img class="modal-img" src="${p.image}" alt="${esc(p.name)}">`
    : `<div class="modal-img placeholder">${esc((p.category||'?')[0])}</div>`;

  const content = document.getElementById('product-modal-content');
  content.innerHTML = `
    <div class="modal-grid">
      ${img}
      <div class="modal-content">
        <div class="modal-cat">${esc(p.category)}</div>
        <h2 class="modal-title">${esc(p.name)}</h2>
        <div class="modal-price">${fmtIDR(p.price)}</div>
        <div class="modal-seller-link" onclick="closeProductModal();navigate('#/seller/${p.sellerId}')">
          ${seller && seller.avatar ? `<img src="${seller.avatar}">` : `<img src="" style="display:flex;align-items:center;justify-content:center;background:var(--caramel-500);font-family:var(--ff-display);font-style:italic;">`}
          <span style="font-size:13px;font-weight:700;">${esc(seller ? seller.shopName : 'Penjual')}</span>
        </div>
        <div class="modal-desc">${esc(p.description || 'Belum ada deskripsi untuk produk ini.')}</div>
        <hr class="divider-line">
        <div class="comments-head">Komentar Pembeli</div>
        <div class="comment-form">
          <input type="text" id="c-name-${p.id}" placeholder="Nama kamu">
          <textarea id="c-text-${p.id}" placeholder="Tulis komentar atau pertanyaan..." style="min-height:70px;"></textarea>
          <button class="btn btn-primary btn-sm" style="align-self:flex-start;" onclick="submitComment('${p.id}')">Kirim Komentar</button>
        </div>
        <div class="comment-list" id="comment-list-${p.id}">
          <div class="loader-wrap"><span class="spin"></span> Memuat komentar...</div>
        </div>
      </div>
    </div>
  `;
  document.getElementById('product-overlay').classList.add('open');
  loadComments(p.id);
}
function closeProductModal(){
  document.getElementById('product-overlay').classList.remove('open');
}
async function loadComments(productId){
  const list = await sget('comments:'+productId, true) || [];
  list.sort((a,b)=>(b.createdAt||0)-(a.createdAt||0));
  const el = document.getElementById('comment-list-'+productId);
  if(!el) return;
  if(list.length === 0){
    el.innerHTML = `<p style="font-size:13px;color:#8a6f52;">Belum ada komentar. Jadilah yang pertama bertanya atau memberi tanggapan.</p>`;
    return;
  }
  el.innerHTML = list.map(c => `
    <div class="comment-item">
      <div class="c-head"><span class="c-name">${esc(c.name)}</span><span class="c-time">${fmtTime(c.createdAt)}</span></div>
      <div class="c-text">${esc(c.text)}</div>
    </div>
  `).join('');
}
async function submitComment(productId){
  const nameEl = document.getElementById('c-name-'+productId);
  const textEl = document.getElementById('c-text-'+productId);
  const name = nameEl.value.trim();
  const text = textEl.value.trim();
  if(!name || !text){ toast('Isi nama dan komentar dulu ya', true); return; }
  const list = await sget('comments:'+productId, true) || [];
  list.push({id:genId(), name, text, createdAt: Date.now()});
  await sset('comments:'+productId, list, true);
  nameEl.value=''; textEl.value='';
  toast('Komentar terkirim');
  loadComments(productId);
}

/* ============================================================
   SELLER PROFILE VIEW
============================================================ */
async function renderSellerProfile(sellerId){
  const el = document.getElementById('view-seller');
  el.innerHTML = `<div class="loader-wrap"><span class="spin"></span> Memuat etalase...</div>`;
  let seller = state.sellers[sellerId];
  if(!seller){ seller = await sget('seller:'+sellerId, true); if(seller) state.sellers[sellerId]=seller; }
  if(!seller){
    el.innerHTML = `<div class="empty-state"><h3>Toko tidak ditemukan</h3><p>Etalase ini mungkin sudah tidak tersedia.</p></div>`;
    return;
  }
  const loveCount = (await sget('loves:'+sellerId, true)) || 0;
  const lovedByMe = await sget('loved:'+sellerId, false);

  const products = Object.values(state.products).filter(p => p.sellerId === sellerId)
    .sort((a,b)=>(b.createdAt||0)-(a.createdAt||0));

  const avatarHtml = seller.avatar
    ? `<img class="seller-avatar" src="${seller.avatar}">`
    : `<div class="seller-avatar">${esc((seller.shopName||'?')[0])}</div>`;

  const gridHtml = products.length
    ? `<div class="grid">${products.map(productCardHtml).join('')}</div>`
    : `<div class="empty-state"><h3>Etalase masih kosong</h3><p>Penjual ini belum menambahkan produk.</p></div>`;

  el.innerHTML = `
    <div class="seller-banner">
      ${avatarHtml}
      <div class="seller-info">
        <h2>${esc(seller.shopName)}</h2>
        <p class="bio">${esc(seller.bio || 'Penjual ini belum menulis bio toko.')}</p>
      </div>
      <div class="love-btn ${lovedByMe?'loved':''}" id="love-btn" onclick="toggleLove('${sellerId}')">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="${lovedByMe?'#C9553D':'none'}" stroke="#C9553D" stroke-width="2"><path d="M12 21s-7.5-4.6-10-9.3C.4 8.1 2 4.5 5.6 4c2-.3 3.9.7 5 2.3 1.1-1.6 3-2.6 5-2.3C19.2 4.5 20.8 8.1 19 11.7 16.5 16.4 9 21 9 21z"/></svg>
        <span class="love-count" id="love-count">${loveCount}</span>
      </div>
    </div>
    <div class="section-head"><h2>Produk dari ${esc(seller.shopName)}</h2><span class="count">${products.length} produk</span></div>
    ${gridHtml}
  `;
}
async function toggleLove(sellerId){
  const lovedByMe = await sget('loved:'+sellerId, false);
  let count = (await sget('loves:'+sellerId, true)) || 0;
  if(lovedByMe){
    count = Math.max(0, count-1);
    await sset('loves:'+sellerId, count, true);
    await sset('loved:'+sellerId, false, false);
  } else {
    count = count+1;
    await sset('loves:'+sellerId, count, true);
    await sset('loved:'+sellerId, true, false);
  }
  const btn = document.getElementById('love-btn');
  const cnt = document.getElementById('love-count');
  if(btn){
    btn.classList.toggle('loved', !lovedByMe);
    btn.querySelector('svg').setAttribute('fill', !lovedByMe ? '#C9553D' : 'none');
  }
  if(cnt) cnt.textContent = count;
  toast(!lovedByMe ? 'Terima kasih sudah memberi love!' : 'Love dibatalkan');
}

/* ============================================================
   AUTH VIEW
============================================================ */
function switchAuthTab(tab){
  state.authTab = tab;
  document.getElementById('tab-login').classList.toggle('active', tab==='login');
  document.getElementById('tab-register').classList.toggle('active', tab==='register');
  renderAuth();
}
function renderAuth(){
  const panel = document.getElementById('auth-panel');
  if(state.authTab === 'login'){
    panel.innerHTML = `
      <h3>Masuk Sebagai Penjual</h3>
      <p class="sub">Pembeli tidak perlu akun — cukup langsung lihat produk dan berkomentar. Akun hanya untuk yang ingin berjualan.</p>
      <div class="field"><label>Username</label><input type="text" id="login-username"></div>
      <div class="field"><label>Kata Sandi</label><input type="password" id="login-password"></div>
      <div class="error-msg hidden" id="login-error"></div>
      <button class="btn btn-primary btn-block" onclick="doLogin()">Masuk</button>
    `;
  } else {
    panel.innerHTML = `
      <h3>Daftar Jadi Penjual</h3>
      <p class="sub">Buat toko dan mulai jual apa saja: barang, jasa, akun game, joki rank, dan lainnya.</p>
      <div class="field"><label>Nama Toko / Etalase</label><input type="text" id="reg-shopname" placeholder="mis. Toko Warna Karamel"></div>
      <div class="field"><label>Username</label><input type="text" id="reg-username"></div>
      <div class="field"><label>Kata Sandi</label><input type="password" id="reg-password"><span class="hint">Minimal 4 karakter</span></div>
      <div class="form-note">Ini prototipe demo tanpa backend keamanan sungguhan — jangan gunakan kata sandi yang kamu pakai di akun penting lain.</div>
      <div class="error-msg hidden" id="reg-error"></div>
      <button class="btn btn-primary btn-block" onclick="doRegister()">Daftar & Buka Toko</button>
    `;
  }
}
function showAuthErr(id, msg){
  const el = document.getElementById(id);
  el.textContent = msg;
  el.classList.remove('hidden');
}
async function doLogin(){
  const u = document.getElementById('login-username').value.trim().toLowerCase();
  const p = document.getElementById('login-password').value;
  document.getElementById('login-error').classList.add('hidden');
  if(!u || !p){ showAuthErr('login-error','Isi username dan kata sandi'); return; }
  const found = Object.values(state.sellers).find(s => s.username.toLowerCase() === u && s.password === p);
  if(!found){ showAuthErr('login-error','Username atau kata sandi salah'); return; }
  state.session = found.id;
  await sset('session', {sellerId: found.id}, false);
  renderNav();
  toast('Selamat datang kembali, ' + found.shopName);
  navigate('#/dashboard');
}
async function doRegister(){
  const shopName = document.getElementById('reg-shopname').value.trim();
  const username = document.getElementById('reg-username').value.trim();
  const password = document.getElementById('reg-password').value;
  document.getElementById('reg-error').classList.add('hidden');
  if(!shopName || !username || !password){ showAuthErr('reg-error','Semua kolom wajib diisi'); return; }
  if(password.length < 4){ showAuthErr('reg-error','Kata sandi minimal 4 karakter'); return; }
  const exists = Object.values(state.sellers).some(s => s.username.toLowerCase() === username.toLowerCase());
  if(exists){ showAuthErr('reg-error','Username sudah dipakai, coba yang lain'); return; }

  const id = genId();
  const seller = {id, username, password, shopName, bio:'', avatar:null, createdAt: Date.now()};
  await sset('seller:'+id, seller, true);
  state.sellers[id] = seller;
  state.session = id;
  await sset('session', {sellerId:id}, false);
  renderNav();
  toast('Toko berhasil dibuat! Selamat berjualan.');
  navigate('#/dashboard');
}
async function logout(){
  state.session = null;
  await sset('session', {sellerId:null}, false);
  renderNav();
  toast('Berhasil keluar');
  navigate('#/');
}

/* ============================================================
   IMAGE COMPRESSION
============================================================ */
function compressImage(file, maxW){
  maxW = maxW || 640;
  return new Promise((resolve, reject)=>{
    const reader = new FileReader();
    reader.onload = (e)=>{
      const img = new Image();
      img.onload = ()=>{
        let w = img.width, h = img.height;
        if(w > maxW){ h = Math.round(h * maxW / w); w = maxW; }
        const canvas = document.createElement('canvas');
        canvas.width = w; canvas.height = h;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, w, h);
        resolve(canvas.toDataURL('image/jpeg', 0.75));
      };
      img.onerror = reject;
      img.src = e.target.result;
    };
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}

/* ============================================================
   DASHBOARD
============================================================ */
function renderDashboard(){
  const seller = state.sellers[state.session];
  if(!seller){ navigate('#/'); return; }
  const el = document.getElementById('view-dashboard');
  el.innerHTML = `
    <div class="section-head">
      <h2>Dashboard Toko</h2>
      <button class="btn btn-outline btn-sm" onclick="navigate('#/seller/${seller.id}')">Lihat Etalase Publik</button>
    </div>
    <div class="dash-tabs">
      <div class="dash-tab ${state.dashTab==='produk'?'active':''}" onclick="setDashTab('produk')">Produk Saya</div>
      <div class="dash-tab ${state.dashTab==='profil'?'active':''}" onclick="setDashTab('profil')">Profil Toko</div>
    </div>
    <div id="dash-panel"></div>
  `;
  renderDashPanel();
}
function setDashTab(tab){
  state.dashTab = tab;
  state.editingProductId = null;
  renderDashboard();
}
function renderDashPanel(){
  if(state.dashTab === 'produk') renderDashProducts();
  else renderDashProfile();
}

function renderDashProducts(){
  const panel = document.getElementById('dash-panel');
  if(state.editingProductId !== null){
    renderProductForm(panel, state.editingProductId === 'new' ? null : state.products[state.editingProductId]);
    return;
  }
  const mine = Object.values(state.products).filter(p => p.sellerId === state.session)
    .sort((a,b)=>(b.createdAt||0)-(a.createdAt||0));

  let rows = mine.map(p => `
    <div class="list-row">
      ${p.image ? `<img src="${p.image}">` : `<div style="width:58px;height:58px;border-radius:10px;background:var(--muscovado-800);display:flex;align-items:center;justify-content:center;font-family:var(--ff-display);font-style:italic;color:var(--sugar-300);">${esc((p.category||'?')[0])}</div>`}
      <div class="info">
        <div class="t">${esc(p.name)}</div>
        <div class="m">${esc(p.category)} · ${fmtIDR(p.price)}</div>
      </div>
      <div class="actions">
        <button class="btn btn-outline btn-sm" onclick="editProduct('${p.id}')">Edit</button>
        <button class="btn btn-danger btn-sm" id="del-${p.id}" onclick="confirmDeleteProduct('${p.id}')">Hapus</button>
      </div>
    </div>
  `).join('');

  if(mine.length === 0){
    rows = `<div class="empty-state"><h3>Belum ada produk</h3><p>Tambahkan produk pertamamu — barang, jasa, akun game, atau apa saja yang ingin kamu jual.</p></div>`;
  }

  panel.innerHTML = `
    <div style="margin-bottom:18px;"><button class="btn btn-primary" onclick="editProduct('new')">+ Tambah Produk</button></div>
    ${rows}
  `;
}
function editProduct(id){
  state.editingProductId = id;
  renderDashProducts();
}
function confirmDeleteProduct(id){
  const btn = document.getElementById('del-'+id);
  if(state.confirmingDelete === id){
    deleteProduct(id);
    return;
  }
  state.confirmingDelete = id;
  btn.textContent = 'Yakin? Klik lagi';
  setTimeout(()=>{
    if(state.confirmingDelete === id){
      state.confirmingDelete = null;
      if(btn && document.body.contains(btn)) btn.textContent = 'Hapus';
    }
  }, 3000);
}
async function deleteProduct(id){
  await sdel('product:'+id, true);
  delete state.products[id];
  state.confirmingDelete = null;
  toast('Produk dihapus');
  renderDashProducts();
}

function renderProductForm(panel, existing){
  const isEdit = !!existing;
  const cats = DEFAULT_CATEGORIES;
  panel.innerHTML = `
    <div class="section-head" style="margin-bottom:18px;">
      <h2 style="font-size:20px;">${isEdit?'Edit Produk':'Tambah Produk Baru'}</h2>
      <button class="btn btn-ghost btn-sm" onclick="state.editingProductId=null;renderDashProducts();">Batal</button>
    </div>
    <div class="field">
      <label>Nama Produk</label>
      <input type="text" id="pf-name" value="${isEdit?esc(existing.name):''}" placeholder="mis. Akun Free Fire Grandmaster">
    </div>
    <div class="row2">
      <div class="field">
        <label>Kategori</label>
        <select id="pf-category">
          ${cats.map(c=>`<option value="${esc(c)}" ${isEdit && existing.category===c?'selected':''}>${esc(c)}</option>`).join('')}
          <option value="__custom__" ${isEdit && !cats.includes(existing.category)?'selected':''}>+ Kategori baru...</option>
        </select>
        <input type="text" id="pf-category-custom" placeholder="Nama kategori baru" style="margin-top:8px;display:${isEdit && !cats.includes(existing.category)?'block':'none'};" value="${isEdit && !cats.includes(existing.category)?esc(existing.category):''}">
      </div>
      <div class="field">
        <label>Harga (Rp)</label>
        <input type="number" id="pf-price" min="0" value="${isEdit?existing.price:''}" placeholder="150000">
      </div>
    </div>
    <div class="field">
      <label>Gambar Produk</label>
      <div class="upload-box">
        <input type="file" id="pf-image" accept="image/*" onchange="onProductImageChange(this)">
        <div class="upv">Klik atau seret gambar ke sini (opsional)</div>
      </div>
      <img id="pf-preview" class="preview-img ${isEdit && existing.image ? '' : 'hidden'}" src="${isEdit && existing.image ? existing.image : ''}">
    </div>
    <div class="field">
      <label>Deskripsi Produk</label>
      <textarea id="pf-desc" placeholder="Jelaskan detail produk, kondisi, cara pengiriman/pengerjaan, dll.">${isEdit?esc(existing.description||''):''}</textarea>
    </div>
    <div class="error-msg hidden" id="pf-error"></div>
    <button class="btn btn-primary" onclick="saveProduct(${isEdit?`'${existing.id}'`:'null'})">${isEdit?'Simpan Perubahan':'Terbitkan Produk'}</button>
  `;
  document.getElementById('pf-category').addEventListener('change', (e)=>{
    document.getElementById('pf-category-custom').style.display = e.target.value === '__custom__' ? 'block' : 'none';
  });
}
let pendingProductImage = null;
async function onProductImageChange(input){
  const file = input.files[0];
  if(!file) return;
  try{
    const dataUrl = await compressImage(file, 640);
    pendingProductImage = dataUrl;
    const prev = document.getElementById('pf-preview');
    prev.src = dataUrl;
    prev.classList.remove('hidden');
  }catch(e){
    toast('Gagal memuat gambar', true);
  }
}
async function saveProduct(existingId){
  const name = document.getElementById('pf-name').value.trim();
  const catSelect = document.getElementById('pf-category').value;
  const catCustom = document.getElementById('pf-category-custom').value.trim();
  const category = catSelect === '__custom__' ? catCustom : catSelect;
  const price = parseInt(document.getElementById('pf-price').value, 10);
  const desc = document.getElementById('pf-desc').value.trim();
  const errEl = document.getElementById('pf-error');
  errEl.classList.add('hidden');

  if(!name || !category || isNaN(price) || price < 0){
    errEl.textContent = 'Lengkapi nama, kategori, dan harga (angka) dengan benar';
    errEl.classList.remove('hidden');
    return;
  }

  let image = pendingProductImage;
  if(image === null && existingId && state.products[existingId]){
    image = state.products[existingId].image || null;
  }

  const id = existingId || genId();
  const product = {
    id, sellerId: state.session, name, category, price,
    description: desc, image,
    createdAt: (existingId && state.products[existingId]) ? state.products[existingId].createdAt : Date.now()
  };
  await sset('product:'+id, product, true);
  state.products[id] = product;
  pendingProductImage = null;
  state.editingProductId = null;
  toast(existingId ? 'Produk diperbarui' : 'Produk diterbitkan');
  renderDashProducts();
}

function renderDashProfile(){
  const seller = state.sellers[state.session];
  const panel = document.getElementById('dash-panel');
  panel.innerHTML = `
    <div class="field">
      <label>Nama Toko</label>
      <input type="text" id="pr-shopname" value="${esc(seller.shopName)}">
    </div>
    <div class="field">
      <label>Bio Toko</label>
      <textarea id="pr-bio" placeholder="Ceritakan tentang tokomu...">${esc(seller.bio||'')}</textarea>
    </div>
    <div class="field">
      <label>Foto Profil / Logo Toko</label>
      <div class="upload-box">
        <input type="file" id="pr-avatar" accept="image/*" onchange="onAvatarChange(this)">
        <div class="upv">Klik atau seret gambar ke sini (opsional)</div>
      </div>
      <img id="pr-preview" class="preview-img ${seller.avatar?'':'hidden'}" src="${seller.avatar||''}" style="border-radius:50%;">
    </div>
    <button class="btn btn-primary" onclick="saveProfile()">Simpan Profil</button>
  `;
}
let pendingAvatarImage = null;
async function onAvatarChange(input){
  const file = input.files[0];
  if(!file) return;
  try{
    const dataUrl = await compressImage(file, 360);
    pendingAvatarImage = dataUrl;
    const prev = document.getElementById('pr-preview');
    prev.src = dataUrl;
    prev.classList.remove('hidden');
  }catch(e){ toast('Gagal memuat gambar', true); }
}
async function saveProfile(){
  const seller = state.sellers[state.session];
  const shopName = document.getElementById('pr-shopname').value.trim();
  const bio = document.getElementById('pr-bio').value.trim();
  if(!shopName){ toast('Nama toko tidak boleh kosong', true); return; }
  seller.shopName = shopName;
  seller.bio = bio;
  if(pendingAvatarImage !== null) seller.avatar = pendingAvatarImage;
  await sset('seller:'+seller.id, seller, true);
  pendingAvatarImage = null;
  renderNav();
  toast('Profil toko disimpan');
}

/* ============================================================
   START
============================================================ */
init();
</script>
</body>
</html>
