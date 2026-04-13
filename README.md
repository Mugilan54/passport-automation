<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PassportSeva — Automation System</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --navy:#0D1B2A;--navy-mid:#1A2D42;--navy-light:#243B55;
  --gold:#C9A84C;--gold-pale:#E8D4A0;--gold-dim:#8B6E30;
  --cream:#F5F0E8;--cream-dark:#E8E0D0;--white:#FFFFFF;
  --text:#1A1A2E;--text-mid:#4A5568;--text-dim:#718096;
  --green:#1D6A54;--green-pale:#E0F0EB;
  --red:#9B2335;--red-pale:#F9E8EA;
  --amber:#92590A;--amber-pale:#FDF3E3;
  --blue:#1A4F8A;--blue-pale:#E3EDF8;
  --border:rgba(201,168,76,0.2);
  --shadow-sm:0 2px 8px rgba(13,27,42,0.08);
  --shadow-md:0 8px 32px rgba(13,27,42,0.14);
  --shadow-lg:0 24px 64px rgba(13,27,42,0.22);
  --r-sm:6px;--r-md:10px;--r-lg:16px;--r-xl:24px;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:'Outfit',sans-serif;background:var(--cream);color:var(--text);min-height:100vh;overflow-x:hidden}

@keyframes fadeUp{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes slideRight{from{transform:scaleX(0)}to{transform:scaleX(1)}}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:0.4}}
.fade-up{animation:fadeUp 0.6s ease both}
.fade-up-1{animation-delay:.1s}.fade-up-2{animation-delay:.2s}
.fade-up-3{animation-delay:.3s}.fade-up-4{animation-delay:.4s}

/* NAVBAR */
.navbar{position:sticky;top:0;z-index:200;background:var(--navy);border-bottom:1px solid rgba(201,168,76,0.25);display:flex;align-items:center;justify-content:space-between;padding:0 2.5rem;height:60px}
.nav-brand{display:flex;align-items:center;gap:10px;cursor:pointer}
.nav-emblem{width:34px;height:34px;border:1.5px solid var(--gold);border-radius:6px;display:flex;align-items:center;justify-content:center;color:var(--gold);font-size:16px}
.nav-name{font-family:'Cormorant Garamond',serif;font-size:20px;color:var(--white);letter-spacing:.04em}
.nav-name em{color:var(--gold);font-style:normal}
.nav-links{display:flex;align-items:center;gap:2px;list-style:none}
.nav-links a{display:block;color:rgba(255,255,255,0.65);text-decoration:none;font-size:13.5px;padding:6px 14px;border-radius:var(--r-sm);transition:all .18s;cursor:pointer}
.nav-links a:hover,.nav-links a.active{color:var(--gold-pale);background:rgba(201,168,76,0.1)}
.nav-cta{background:var(--gold);color:var(--navy)!important;font-weight:600!important;padding:7px 18px!important;font-size:13px!important}
.nav-cta:hover{background:var(--gold-pale)!important}

/* PAGES */
.page{display:none}.page.active{display:block;animation:fadeIn .35s ease}

/* HERO */
.hero{background:var(--navy);min-height:calc(100vh - 60px);display:flex;align-items:center;position:relative;overflow:hidden;padding:4rem 2.5rem}
.hero-pattern{position:absolute;inset:0;background-image:repeating-linear-gradient(0deg,transparent,transparent 80px,rgba(201,168,76,0.04) 80px,rgba(201,168,76,0.04) 81px),repeating-linear-gradient(90deg,transparent,transparent 80px,rgba(201,168,76,0.04) 80px,rgba(201,168,76,0.04) 81px);pointer-events:none}
.hero-orb{position:absolute;border-radius:50%;pointer-events:none}
.orb-1{width:600px;height:600px;background:radial-gradient(circle,rgba(201,168,76,0.08) 0%,transparent 70%);right:-100px;top:-100px}
.orb-2{width:400px;height:400px;background:radial-gradient(circle,rgba(26,79,138,0.2) 0%,transparent 70%);left:30%;bottom:-100px}
.hero-content{max-width:1100px;margin:0 auto;width:100%;display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center;position:relative;z-index:1}
.hero-badge{display:inline-flex;align-items:center;gap:7px;background:rgba(201,168,76,0.12);border:1px solid rgba(201,168,76,0.3);border-radius:99px;padding:5px 14px;font-size:12px;color:var(--gold-pale);letter-spacing:.06em;margin-bottom:1.25rem}
.hero-badge-dot{width:6px;height:6px;border-radius:50%;background:var(--gold);animation:pulse 2s infinite}
.hero-h1{font-family:'Cormorant Garamond',serif;font-size:clamp(38px,5vw,60px);font-weight:500;color:var(--white);line-height:1.1;margin-bottom:1.25rem}
.hero-h1 span{color:var(--gold)}
.hero-sub{font-size:16px;font-weight:300;color:rgba(255,255,255,0.6);line-height:1.75;margin-bottom:2.25rem;max-width:460px}
.hero-actions{display:flex;gap:12px;flex-wrap:wrap}
.btn-hp{background:var(--gold);color:var(--navy);font-family:'Outfit',sans-serif;font-size:14px;font-weight:600;padding:13px 28px;border:none;border-radius:var(--r-md);cursor:pointer;transition:all .22s;letter-spacing:.02em}
.btn-hp:hover{background:var(--gold-pale);transform:translateY(-1px);box-shadow:0 8px 24px rgba(201,168,76,0.3)}
.btn-hs{background:transparent;color:rgba(255,255,255,0.8);font-family:'Outfit',sans-serif;font-size:14px;padding:13px 28px;border:1px solid rgba(255,255,255,0.2);border-radius:var(--r-md);cursor:pointer;transition:all .22s}
.btn-hs:hover{border-color:rgba(255,255,255,0.45);background:rgba(255,255,255,0.05)}
.hero-stats{display:flex;gap:2rem;margin-top:3rem;padding-top:2rem;border-top:1px solid rgba(255,255,255,0.08)}
.hs-val{font-family:'Cormorant Garamond',serif;font-size:30px;color:var(--gold);font-weight:600}
.hs-lbl{font-size:12px;color:rgba(255,255,255,0.45);margin-top:2px;letter-spacing:.04em}

/* PASSPORT CARD */
.hero-visual{display:flex;flex-direction:column;gap:12px}
.passport-card{background:linear-gradient(135deg,var(--navy-mid),var(--navy-light));border:1px solid rgba(201,168,76,0.25);border-radius:var(--r-xl);padding:1.75rem;position:relative;overflow:hidden;animation:fadeUp .7s .3s both}
.passport-card::before{content:'';position:absolute;top:-40px;right:-40px;width:180px;height:180px;border-radius:50%;border:1px solid rgba(201,168,76,0.12)}
.pc-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:1.25rem}
.pc-flag{display:flex;gap:3px;align-items:center}
.pc-flag-bar{width:4px;height:20px;border-radius:2px}
.pc-title{font-family:'Cormorant Garamond',serif;font-size:11px;letter-spacing:.12em;color:var(--gold-pale);text-transform:uppercase}
.pc-chip{width:36px;height:27px;background:linear-gradient(135deg,#c8a84b,#e8d4a0);border-radius:4px}
.pc-photo-row{display:flex;gap:1rem;align-items:flex-start;margin-bottom:1.25rem}
.pc-photo{width:64px;height:80px;background:rgba(255,255,255,0.06);border:1px solid rgba(201,168,76,0.2);border-radius:6px;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:28px;color:rgba(201,168,76,0.4)}
.pc-field{margin-bottom:8px}
.pc-field-lbl{font-size:9px;letter-spacing:.1em;color:rgba(255,255,255,0.35);text-transform:uppercase}
.pc-field-val{font-size:13px;color:rgba(255,255,255,0.9);font-weight:500}
.pc-mrz{background:rgba(0,0,0,0.25);border-radius:6px;padding:10px 12px;font-family:'Courier New',monospace;font-size:10px;color:rgba(255,255,255,0.3);letter-spacing:.08em;line-height:1.6}
.smc{background:var(--white);border:1px solid var(--cream-dark);border-radius:var(--r-lg);padding:1rem 1.25rem;display:flex;align-items:center;gap:12px;animation:fadeUp .7s .5s both}
.smc-icon{width:40px;height:40px;border-radius:var(--r-md);display:flex;align-items:center;justify-content:center;font-size:18px;flex-shrink:0}
.smc-lbl{font-size:12px;color:var(--text-dim)}
.smc-val{font-size:14px;font-weight:600;color:var(--text)}
.smc-badge{margin-left:auto;font-size:11px;font-weight:500;padding:3px 10px;border-radius:99px}

/* SECTION */
.section{padding:5rem 2.5rem;max-width:1100px;margin:0 auto}
.stag{font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--gold-dim);font-weight:600;margin-bottom:10px}
.stitle{font-family:'Cormorant Garamond',serif;font-size:clamp(28px,3.5vw,42px);font-weight:500;color:var(--navy);line-height:1.2;margin-bottom:1rem}
.ssub{font-size:15px;color:var(--text-dim);line-height:1.7;max-width:520px;margin-bottom:3rem}
.feat-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.25rem}
.feat-card{background:var(--white);border:1px solid var(--cream-dark);border-radius:var(--r-lg);padding:1.75rem;transition:all .25s;cursor:default}
.feat-card:hover{border-color:rgba(201,168,76,0.35);box-shadow:var(--shadow-md);transform:translateY(-3px)}
.feat-icon{width:44px;height:44px;border-radius:var(--r-md);background:var(--cream);display:flex;align-items:center;justify-content:center;font-size:20px;margin-bottom:1rem;border:1px solid var(--cream-dark)}
.feat-title{font-size:15px;font-weight:600;color:var(--navy);margin-bottom:6px}
.feat-desc{font-size:13.5px;color:var(--text-dim);line-height:1.65}

/* PAGE HERO BAR */
.phb{background:var(--navy);padding:3rem 2.5rem;text-align:center}
.phb h1{font-family:'Cormorant Garamond',serif;font-size:38px;font-weight:500;color:var(--white);margin-bottom:6px}
.phb p{font-size:15px;color:rgba(255,255,255,0.55)}

/* STEPPER */
.stepper{display:flex;align-items:center;background:var(--white);border-bottom:1px solid var(--cream-dark);padding:1.5rem 2.5rem;gap:0;overflow-x:auto}
.step-item{display:flex;align-items:center;gap:10px;flex-shrink:0}
.step-num{width:32px;height:32px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:600;transition:all .3s;flex-shrink:0}
.step-item.done .step-num{background:var(--green);color:var(--white)}
.step-item.active .step-num{background:var(--navy);color:var(--white)}
.step-item.idle .step-num{background:var(--cream-dark);color:var(--text-dim)}
.step-text{font-size:13px;font-weight:500}
.step-item.active .step-text{color:var(--navy)}
.step-item.done .step-text{color:var(--green)}
.step-item.idle .step-text{color:var(--text-dim)}
.step-connector{flex:1;height:2px;background:var(--cream-dark);margin:0 12px;min-width:32px;border-radius:99px;transition:background .4s}
.step-connector.done{background:var(--green)}

/* FORM */
.app-wrap{max-width:1100px;margin:0 auto;padding:3rem 2.5rem}
.form-container{background:var(--white);border:1px solid var(--cream-dark);border-radius:var(--r-xl);margin:2.5rem auto;max-width:860px;overflow:hidden;box-shadow:var(--shadow-sm)}
.form-body{padding:2.5rem}
.fshead{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:500;color:var(--navy);margin-bottom:1.5rem;padding-bottom:.75rem;border-bottom:1px solid var(--cream-dark);display:flex;align-items:center;gap:10px}
.fshead span{font-family:'Outfit',sans-serif;font-size:11px;font-weight:500;background:var(--cream);color:var(--text-dim);padding:2px 9px;border-radius:99px;border:1px solid var(--cream-dark);letter-spacing:.04em}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:1.25rem;margin-bottom:1.5rem}
.fg{display:flex;flex-direction:column;gap:6px}
.fg.full{grid-column:1/-1}
label{font-size:13px;font-weight:500;color:var(--text)}
label .req{color:var(--red);margin-left:2px}
input[type=text],input[type=email],input[type=tel],input[type=date],input[type=number],select,textarea{font-family:'Outfit',sans-serif;font-size:14px;color:var(--text);background:var(--white);border:1.5px solid var(--cream-dark);border-radius:var(--r-md);padding:10px 14px;outline:none;transition:border-color .18s,box-shadow .18s;width:100%}
input:focus,select:focus,textarea:focus{border-color:var(--navy-light);box-shadow:0 0 0 3px rgba(26,45,66,0.08)}
select{cursor:pointer;appearance:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6' fill='none'%3E%3Cpath d='M1 1l4 4 4-4' stroke='%23718096' stroke-width='1.5' stroke-linecap='round'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 14px center;padding-right:36px}
textarea{resize:vertical;min-height:88px}
.upload-area{border:2px dashed var(--cream-dark);border-radius:var(--r-lg);padding:2rem;text-align:center;cursor:pointer;transition:all .22s;background:var(--cream)}
.upload-area:hover{border-color:rgba(201,168,76,0.6);background:rgba(201,168,76,0.03)}
.upload-area.uploaded{border-color:var(--green);background:var(--green-pale)}
.upload-icon{font-size:28px;margin-bottom:8px}
.upload-label{font-size:14px;color:var(--text-mid)}
.upload-label strong{color:var(--navy)}
.upload-hint{font-size:12px;color:var(--text-dim);margin-top:4px}
.form-actions{display:flex;align-items:center;justify-content:space-between;padding:1.5rem 2.5rem;background:var(--cream);border-top:1px solid var(--cream-dark)}
.btn{font-family:'Outfit',sans-serif;font-size:14px;font-weight:500;padding:11px 24px;border-radius:var(--r-md);border:none;cursor:pointer;transition:all .2s;display:inline-flex;align-items:center;gap:7px}
.btn-primary{background:var(--navy);color:var(--white)}
.btn-primary:hover{background:var(--navy-mid);transform:translateY(-1px)}
.btn-gold{background:var(--gold);color:var(--navy);font-weight:600}
.btn-gold:hover{background:var(--gold-pale);transform:translateY(-1px)}
.btn-outline{background:transparent;color:var(--text-mid);border:1.5px solid var(--cream-dark)}
.btn-outline:hover{background:var(--cream-dark);color:var(--text)}
.radio-group{display:flex;gap:10px;flex-wrap:wrap}
.radio-opt{flex:1;min-width:120px;border:1.5px solid var(--cream-dark);border-radius:var(--r-md);padding:12px 14px;cursor:pointer;transition:all .18s;display:flex;align-items:center;gap:10px}
.radio-opt:hover{border-color:rgba(201,168,76,0.5)}
.radio-opt.selected{border-color:var(--navy);background:rgba(13,27,42,0.03)}
.radio-opt input{display:none}
.radio-text{font-size:13px;font-weight:500}
.radio-sub{font-size:11px;color:var(--text-dim)}

/* CONFIRM */
.confirm-box{text-align:center;padding:3rem 2rem}
.confirm-icon{width:72px;height:72px;background:var(--green-pale);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;margin:0 auto 1.25rem}
.confirm-id{display:inline-block;background:var(--cream);border:1px solid var(--cream-dark);border-radius:var(--r-md);padding:8px 20px;font-family:'Courier New',monospace;font-size:18px;font-weight:700;color:var(--navy);letter-spacing:.1em;margin:.75rem 0 1.25rem}

/* DASHBOARD */
.dash-layout{display:flex;min-height:calc(100vh - 60px)}
.dash-sidebar{width:220px;background:var(--white);border-right:1px solid var(--cream-dark);padding:1.5rem .75rem;flex-shrink:0;position:sticky;top:60px;height:calc(100vh - 60px);overflow-y:auto}
.ds-gl{font-size:10px;letter-spacing:.1em;text-transform:uppercase;color:var(--text-dim);padding:0 .75rem;margin:1rem 0 .4rem}
.ds-gl:first-child{margin-top:0}
.ds-item{display:flex;align-items:center;gap:9px;padding:9px 12px;border-radius:var(--r-md);font-size:13.5px;color:var(--text-mid);cursor:pointer;margin-bottom:2px;transition:all .15s;text-decoration:none}
.ds-item:hover{background:var(--cream);color:var(--text)}
.ds-item.active{background:rgba(13,27,42,0.07);color:var(--navy);font-weight:500}
.ds-icon{font-size:15px;width:18px;text-align:center}
.ds-badge{margin-left:auto;background:var(--amber-pale);color:var(--amber);font-size:10px;font-weight:600;padding:1px 7px;border-radius:99px}
.dash-main{flex:1;padding:2rem 2.5rem;overflow-y:auto}
.dash-topbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:1.75rem}
.dash-title{font-family:'Cormorant Garamond',serif;font-size:26px;font-weight:500;color:var(--navy)}
.dash-sub{font-size:13px;color:var(--text-dim);margin-top:2px}
.kpi-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;margin-bottom:1.75rem}
.kpi{background:var(--white);border:1px solid var(--cream-dark);border-radius:var(--r-lg);padding:1.25rem;transition:box-shadow .2s}
.kpi:hover{box-shadow:var(--shadow-sm)}
.kpi-l{font-size:11px;text-transform:uppercase;letter-spacing:.07em;color:var(--text-dim);margin-bottom:8px}
.kpi-v{font-family:'Cormorant Garamond',serif;font-size:34px;font-weight:600;color:var(--navy);line-height:1}
.kpi-d{font-size:12px;margin-top:6px}
.kpi-d.up{color:var(--green)}.kpi-d.dn{color:var(--red)}
.dash-row{display:grid;grid-template-columns:5fr 4fr;gap:1.25rem;margin-bottom:1.25rem}
.panel{background:var(--white);border:1px solid var(--cream-dark);border-radius:var(--r-lg);padding:1.5rem}
.panel-title{font-size:14px;font-weight:600;color:var(--navy);margin-bottom:1.25rem;display:flex;align-items:center;justify-content:space-between}
.panel-link{font-size:12px;font-weight:400;color:var(--blue);cursor:pointer}
.pb-row{margin-bottom:14px}
.pb-top{display:flex;justify-content:space-between;font-size:13px;margin-bottom:5px}
.pb-top span:last-child{color:var(--text-dim)}
.pb-track{height:6px;background:var(--cream-dark);border-radius:99px;overflow:hidden}
.pb-fill{height:100%;border-radius:99px;transform-origin:left;animation:slideRight .9s ease both}
table{width:100%;border-collapse:collapse;font-size:13.5px}
thead th{text-align:left;font-size:10.5px;text-transform:uppercase;letter-spacing:.08em;color:var(--text-dim);padding:0 14px 10px;border-bottom:1px solid var(--cream-dark);white-space:nowrap}
tbody td{padding:12px 14px;border-bottom:1px solid rgba(232,224,208,0.6);vertical-align:middle}
tbody tr:last-child td{border-bottom:none}
tbody tr:hover td{background:rgba(245,240,232,0.5)}
.badge{display:inline-flex;align-items:center;font-size:11px;font-weight:500;padding:3px 10px;border-radius:99px;gap:5px;white-space:nowrap}
.badge::before{content:'';width:5px;height:5px;border-radius:50%}
.b-approved{background:var(--green-pale);color:var(--green)}.b-approved::before{background:var(--green)}
.b-pending{background:var(--amber-pale);color:var(--amber)}.b-pending::before{background:var(--amber)}
.b-review{background:var(--blue-pale);color:var(--blue)}.b-review::before{background:var(--blue)}
.b-rejected{background:var(--red-pale);color:var(--red)}.b-rejected::before{background:var(--red)}
.tbl-btn{background:none;border:1px solid var(--cream-dark);border-radius:var(--r-sm);font-family:'Outfit',sans-serif;font-size:12px;color:var(--text-mid);padding:4px 10px;cursor:pointer;transition:all .15s}
.tbl-btn:hover{background:var(--navy);color:var(--white);border-color:var(--navy)}

/* TRACK */
.track-wrap{max-width:720px;margin:0 auto;padding:3rem 2.5rem}
.track-box{background:var(--navy);border-radius:var(--r-xl);padding:2.5rem;margin-bottom:2rem;position:relative;overflow:hidden}
.track-box::before{content:'';position:absolute;right:-60px;top:-60px;width:250px;height:250px;border-radius:50%;background:rgba(201,168,76,0.06);pointer-events:none}
.track-box h2{font-family:'Cormorant Garamond',serif;font-size:26px;color:var(--white);margin-bottom:5px}
.track-box p{font-size:13.5px;color:rgba(255,255,255,0.5);margin-bottom:1.5rem}
.track-row{display:flex;gap:10px}
.track-row input{background:rgba(255,255,255,0.08);border:1px solid rgba(255,255,255,0.15);color:var(--white);border-radius:var(--r-md);flex:1;font-family:'Outfit',sans-serif;font-size:14px;padding:11px 16px;outline:none;transition:border-color .18s}
.track-row input::placeholder{color:rgba(255,255,255,0.3)}
.track-row input:focus{border-color:var(--gold)}
.track-result{display:none}
.track-result.visible{display:block;animation:fadeUp .4s ease}
.trcard{background:var(--white);border:1px solid var(--cream-dark);border-radius:var(--r-xl);overflow:hidden;box-shadow:var(--shadow-sm)}
.trcard-hd{padding:1.5rem 1.75rem;border-bottom:1px solid var(--cream-dark);display:flex;align-items:flex-start;justify-content:space-between;gap:1rem}
.tr-name{font-size:17px;font-weight:600;color:var(--navy)}
.tr-meta{font-size:12px;color:var(--text-dim);margin-top:4px}
.tl-wrap{padding:1.75rem}
.tl{position:relative;padding-left:32px}
.tl::before{content:'';position:absolute;left:11px;top:12px;bottom:12px;width:1.5px;background:var(--cream-dark)}
.tl-e{position:relative;padding-bottom:1.75rem}
.tl-e:last-child{padding-bottom:0}
.tl-dot{position:absolute;left:-27px;top:4px;width:14px;height:14px;border-radius:50%;background:var(--white);border:2px solid var(--cream-dark);transition:all .3s}
.tl-e.done .tl-dot{background:var(--green);border-color:var(--green)}
.tl-e.active .tl-dot{background:var(--gold);border-color:var(--gold);box-shadow:0 0 0 4px rgba(201,168,76,0.15)}
.tl-time{font-size:11px;color:var(--text-dim);margin-bottom:3px}
.tl-title{font-size:14px;font-weight:600;color:var(--text)}
.tl-desc{font-size:13px;color:var(--text-dim);margin-top:3px;line-height:1.5}

/* ABOUT */
.proc-steps{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-top:2rem;position:relative}
.proc-steps::before{content:'';position:absolute;top:28px;left:calc(12.5% + 28px);right:calc(12.5% + 28px);height:1px;background:repeating-linear-gradient(90deg,var(--gold-dim) 0,var(--gold-dim) 8px,transparent 8px,transparent 16px)}
.proc-step{text-align:center;position:relative}
.ps-num{width:56px;height:56px;border-radius:50%;background:var(--navy);color:var(--gold);font-family:'Cormorant Garamond',serif;font-size:22px;font-weight:600;display:flex;align-items:center;justify-content:center;margin:0 auto 1rem;border:2px solid rgba(201,168,76,0.3);position:relative;z-index:1}
.ps-title{font-size:14px;font-weight:600;color:var(--navy);margin-bottom:5px}
.ps-desc{font-size:13px;color:var(--text-dim);line-height:1.55}

/* TOAST */
.toast-ct{position:fixed;bottom:28px;right:28px;z-index:999;display:flex;flex-direction:column;gap:10px}
.toast{background:var(--navy);color:var(--white);font-size:14px;padding:13px 18px;border-radius:var(--r-lg);display:flex;align-items:center;gap:10px;box-shadow:var(--shadow-md);border-left:3px solid var(--gold);animation:fadeUp .35s cubic-bezier(0.34,1.4,0.64,1);max-width:340px}

/* FOOTER */
footer{background:var(--navy);color:rgba(255,255,255,0.5);text-align:center;padding:2rem;font-size:13px;border-top:1px solid rgba(201,168,76,0.15)}
footer strong{color:var(--gold);font-weight:500}

/* RESPONSIVE */
@media(max-width:900px){.hero-content{grid-template-columns:1fr}.hero-visual{display:none}.kpi-grid{grid-template-columns:1fr 1fr}.dash-row{grid-template-columns:1fr}.feat-grid{grid-template-columns:1fr 1fr}.proc-steps{grid-template-columns:1fr 1fr}.proc-steps::before{display:none}.form-grid{grid-template-columns:1fr}.fg.full{grid-column:1}}
@media(max-width:640px){.navbar{padding:0 1rem}.nav-links{display:none}.hero{padding:2.5rem 1.25rem}.kpi-grid{grid-template-columns:1fr 1fr}.feat-grid{grid-template-columns:1fr}.dash-sidebar{display:none}.section{padding:3rem 1.25rem}.app-wrap{padding:1.5rem 1rem}.track-wrap{padding:2rem 1rem}}
.mono{font-family:'Courier New',monospace;font-size:12px}
</style>
</head>
<body>

<nav class="navbar">
  <div class="nav-brand" onclick="showPage('home')">
    <div class="nav-emblem">⊛</div>
    <span class="nav-name">Passport<em>Seva</em></span>
  </div>
  <ul class="nav-links">
    <li><a id="nav-home" class="active" onclick="showPage('home')">Home</a></li>
    <li><a id="nav-apply" onclick="showPage('apply')">Apply</a></li>
    <li><a id="nav-track" onclick="showPage('track')">Track Application</a></li>
    <li><a id="nav-dash" onclick="showPage('dash')">Dashboard</a></li>
    <li><a id="nav-about" onclick="showPage('about')">How It Works</a></li>
    <li><a class="nav-cta" onclick="showPage('apply')">Apply Now →</a></li>
  </ul>
</nav>

<!-- ══ HOME ══ -->
<div class="page active" id="page-home">
  <section class="hero">
    <div class="hero-pattern"></div>
    <div class="hero-orb orb-1"></div>
    <div class="hero-orb orb-2"></div>
    <div class="hero-content">
      <div>
        <div class="hero-badge fade-up">
          <div class="hero-badge-dot"></div>
          Government of India · Ministry of External Affairs
        </div>
        <h1 class="hero-h1 fade-up fade-up-1">Your Passport,<br><span>Automated &amp;</span><br>Effortless</h1>
        <p class="hero-sub fade-up fade-up-2">Apply, track, and manage your Indian passport entirely online. Streamlined verification, real-time status updates, and faster processing — all in one secure platform.</p>
        <div class="hero-actions fade-up fade-up-3">
          <button class="btn-hp" onclick="showPage('apply')">Apply for Passport</button>
          <button class="btn-hs" onclick="showPage('track')">Track My Application</button>
        </div>
        <div class="hero-stats fade-up fade-up-4">
          <div><div class="hs-val">1.2M+</div><div class="hs-lbl">Applications Processed</div></div>
          <div><div class="hs-val">3.2</div><div class="hs-lbl">Avg. Days to Process</div></div>
          <div><div class="hs-val">98.4%</div><div class="hs-lbl">Approval Rate</div></div>
        </div>
      </div>
      <div class="hero-visual">
        <div class="passport-card">
          <div class="pc-header">
            <div>
              <div class="pc-title">Republic of India</div>
              <div class="pc-title" style="font-size:8px;opacity:.6;letter-spacing:.08em">भारत गणराज्य · Passport</div>
            </div>
            <div style="display:flex;align-items:center;gap:8px">
              <div class="pc-flag">
                <div class="pc-flag-bar" style="background:#FF9933"></div>
                <div class="pc-flag-bar" style="background:#fff"></div>
                <div class="pc-flag-bar" style="background:#138808"></div>
              </div>
              <div class="pc-chip"></div>
            </div>
          </div>
          <div class="pc-photo-row">
            <div class="pc-photo">◉</div>
            <div style="flex:1">
              <div class="pc-field"><div class="pc-field-lbl">Surname</div><div class="pc-field-val">SHARMA</div></div>
              <div class="pc-field"><div class="pc-field-lbl">Given Names</div><div class="pc-field-val">ANIKA PRIYA</div></div>
              <div class="pc-field"><div class="pc-field-lbl">Date of Birth</div><div class="pc-field-val">15 AUG 1998</div></div>
              <div class="pc-field"><div class="pc-field-lbl">Passport No.</div><div class="pc-field-val">P4829163A</div></div>
            </div>
          </div>
          <div class="pc-mrz">P&lt;INDSHARMA&lt;&lt;ANIKA&lt;PRIYA&lt;&lt;&lt;&lt;&lt;&lt;&lt;&lt;&lt;&lt;&lt;&lt;&lt;&lt;<br>P4829163A5IND9808154F2908291&lt;&lt;&lt;&lt;&lt;&lt;4</div>
        </div>
        <div class="smc">
          <div class="smc-icon" style="background:var(--amber-pale)">⏳</div>
          <div><div class="smc-lbl">PP-2024-1102 · Sneha Kapoor</div><div class="smc-val">Police Verification in Progress</div></div>
          <span class="smc-badge b-pending">Pending</span>
        </div>
        <div class="smc">
          <div class="smc-icon" style="background:var(--green-pale)">✓</div>
          <div><div class="smc-lbl">PP-2024-1101 · Arjun Mehta</div><div class="smc-val">Passport dispatched via Speed Post</div></div>
          <span class="smc-badge b-approved">Approved</span>
        </div>
      </div>
    </div>
  </section>

  <div style="background:var(--white);padding:5rem 2.5rem">
    <div style="max-width:1100px;margin:0 auto">
      <div class="stag">Why PassportSeva</div>
      <h2 class="stitle">Designed for speed.<br>Built for trust.</h2>
      <p class="ssub">A modern, end-to-end passport automation system for applicants and processing officers alike.</p>
      <div class="feat-grid">
        <div class="feat-card"><div class="feat-icon">🔒</div><div class="feat-title">Secure Document Upload</div><div class="feat-desc">AES-256 encrypted document storage with OCR-based auto-extraction. Your data never leaves our secured servers.</div></div>
        <div class="feat-card"><div class="feat-icon">📍</div><div class="feat-title">Real-Time Tracking</div><div class="feat-desc">Live status updates from submission through police verification, printing, and dispatch — with SMS & email alerts.</div></div>
        <div class="feat-card"><div class="feat-icon">⚡</div><div class="feat-title">Tatkal Fast-Track</div><div class="feat-desc">Emergency passport processing in 1–3 business days. Priority queue with dedicated officer assignment.</div></div>
        <div class="feat-card"><div class="feat-icon">🧠</div><div class="feat-title">AI-Powered Verification</div><div class="feat-desc">Automated Aadhaar cross-referencing, photo biometric checks, and document authenticity scoring.</div></div>
        <div class="feat-card"><div class="feat-icon">📋</div><div class="feat-title">Officer Dashboard</div><div class="feat-desc">Centralised application management for processing officers with priority queues, bulk actions, and audit trails.</div></div>
        <div class="feat-card"><div class="feat-icon">🌐</div><div class="feat-title">Multilingual Support</div><div class="feat-desc">Available in English, Hindi, Tamil, Telugu, Kannada, and Marathi for maximum accessibility across India.</div></div>
      </div>
    </div>
  </div>

  <div style="background:var(--navy);padding:4rem 2.5rem;text-align:center">
    <div style="font-family:'Cormorant Garamond',serif;font-size:36px;color:var(--white);margin-bottom:10px;font-weight:500">Ready to apply?</div>
    <div style="font-size:15px;color:rgba(255,255,255,0.5);margin-bottom:2rem">Start your application in under 10 minutes.</div>
    <div style="display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
      <button class="btn-hp" onclick="showPage('apply')">Apply for Passport</button>
      <button class="btn-hs" onclick="showPage('track')">Track Existing Application</button>
    </div>
  </div>
  <footer><strong>PassportSeva</strong> — OOSE Mini Project · Passport Automation System<br><span style="font-size:12px;opacity:.6">Government of India · Ministry of External Affairs · Not an official government website</span></footer>
</div>

<!-- ══ APPLY ══ -->
<div class="page" id="page-apply">
  <div class="phb"><h1>Apply for Passport</h1><p>Complete all steps. Application typically processed in 3–5 working days.</p></div>
  <div class="stepper" id="stepper">
    <div class="step-item done" id="stp-1"><div class="step-num">✓</div><span class="step-text">Application Type</span></div>
    <div class="step-connector done" id="sc-1"></div>
    <div class="step-item active" id="stp-2"><div class="step-num">2</div><span class="step-text">Personal Details</span></div>
    <div class="step-connector" id="sc-2"></div>
    <div class="step-item idle" id="stp-3"><div class="step-num">3</div><span class="step-text">Documents</span></div>
    <div class="step-connector" id="sc-3"></div>
    <div class="step-item idle" id="stp-4"><div class="step-num">4</div><span class="step-text">Review & Submit</span></div>
  </div>
  <div class="app-wrap">

    <!-- S1 -->
    <div id="form-s1" style="display:none">
      <div class="form-container">
        <div class="form-body">
          <div class="fshead">Application Type <span>Step 1</span></div>
          <div style="margin-bottom:1.5rem">
            <label style="display:block;margin-bottom:10px">Type of application <span class="req">*</span></label>
            <div class="radio-group">
              <label class="radio-opt selected" id="rt-fresh" onclick="selRad('rt-fresh','rt-renew','rt-lost')">
                <input type="radio" name="app-type" value="fresh" checked>
                <span style="font-size:20px">🆕</span>
                <div><div class="radio-text">Fresh Passport</div><div class="radio-sub">First-time applicant</div></div>
              </label>
              <label class="radio-opt" id="rt-renew" onclick="selRad('rt-renew','rt-fresh','rt-lost')">
                <input type="radio" name="app-type" value="renewal">
                <span style="font-size:20px">🔄</span>
                <div><div class="radio-text">Renewal</div><div class="radio-sub">Existing passport expired</div></div>
              </label>
              <label class="radio-opt" id="rt-lost" onclick="selRad('rt-lost','rt-fresh','rt-renew')">
                <input type="radio" name="app-type" value="lost">
                <span style="font-size:20px">❓</span>
                <div><div class="radio-text">Lost / Damaged</div><div class="radio-sub">Requires police report</div></div>
              </label>
            </div>
          </div>
          <div class="form-grid" style="margin-bottom:0">
            <div class="fg"><label>Passport booklet type <span class="req">*</span></label><select id="f-booklet"><option value="36">Standard — 36 pages</option><option value="60">Jumbo — 60 pages</option></select></div>
            <div class="fg"><label>Processing scheme <span class="req">*</span></label><select id="f-scheme"><option value="normal">Normal (7–10 working days)</option><option value="tatkal">Tatkal — Emergency (1–3 days)</option></select></div>
            <div class="fg"><label>Purpose of travel</label><select><option>Tourism / Leisure</option><option>Education</option><option>Employment</option><option>Business</option><option>Medical</option><option>Official / Government</option></select></div>
            <div class="fg"><label>Preferred appointment date</label><input type="date" id="f-appt"></div>
          </div>
        </div>
        <div class="form-actions">
          <button class="btn btn-outline" onclick="showPage('home')">← Back to Home</button>
          <button class="btn btn-gold" onclick="gotoStep(2)">Continue: Personal Details →</button>
        </div>
      </div>
    </div>

    <!-- S2 -->
    <div id="form-s2">
      <div class="form-container">
        <div class="form-body">
          <div class="fshead">Personal Information <span>Step 2</span></div>
          <div class="form-grid">
            <div class="fg"><label>First name <span class="req">*</span></label><input type="text" id="f-fname" placeholder="As per Aadhaar card"></div>
            <div class="fg"><label>Last name <span class="req">*</span></label><input type="text" id="f-lname" placeholder="As per Aadhaar card"></div>
            <div class="fg"><label>Date of birth <span class="req">*</span></label><input type="date" id="f-dob"></div>
            <div class="fg"><label>Gender <span class="req">*</span></label><select id="f-gender"><option value="">Select gender</option><option>Male</option><option>Female</option><option>Transgender</option></select></div>
            <div class="fg"><label>Place of birth <span class="req">*</span></label><input type="text" placeholder="City, State"></div>
            <div class="fg"><label>Nationality</label><input type="text" value="Indian" readonly style="background:var(--cream)"></div>
            <div class="fg full"><label>Aadhaar number <span class="req">*</span></label><input type="text" id="f-aadhar" placeholder="XXXX XXXX XXXX" maxlength="14"></div>
          </div>
          <div class="fshead" style="margin-top:1rem">Contact Details <span>required</span></div>
          <div class="form-grid">
            <div class="fg"><label>Mobile number <span class="req">*</span></label><input type="tel" id="f-mob" placeholder="+91 XXXXX XXXXX"></div>
            <div class="fg"><label>Email address <span class="req">*</span></label><input type="email" id="f-email" placeholder="you@example.com"></div>
            <div class="fg full"><label>Permanent address <span class="req">*</span></label><textarea id="f-addr" placeholder="House No., Street, Locality, City, State, PIN Code"></textarea></div>
            <div class="fg"><label>State</label><select><option>Tamil Nadu</option><option>Maharashtra</option><option>Karnataka</option><option>Kerala</option><option>Telangana</option><option>Andhra Pradesh</option><option>Gujarat</option><option>Rajasthan</option><option>Uttar Pradesh</option><option>Delhi</option><option>West Bengal</option><option>Other</option></select></div>
            <div class="fg"><label>PIN code</label><input type="text" placeholder="6-digit PIN" maxlength="6"></div>
          </div>
        </div>
        <div class="form-actions">
          <button class="btn btn-outline" onclick="gotoStep(1)">← Back</button>
          <div style="display:flex;gap:10px">
            <button class="btn btn-outline" onclick="showToast('💾 Draft saved successfully')">Save Draft</button>
            <button class="btn btn-gold" onclick="gotoStep(3)">Continue: Documents →</button>
          </div>
        </div>
      </div>
    </div>

    <!-- S3 -->
    <div id="form-s3" style="display:none">
      <div class="form-container">
        <div class="form-body">
          <div class="fshead">Document Upload <span>Step 3</span></div>
          <div class="form-grid">
            <div class="fg"><label>Passport-size photograph <span class="req">*</span></label><div class="upload-area" id="up-photo" onclick="fakeUpload('up-photo','Photo uploaded','p-ok')"><div class="upload-icon">📸</div><div class="upload-label"><strong>Click to upload</strong> or drag & drop</div><div class="upload-hint">JPG, PNG · White background · Max 5 MB</div></div><div id="p-ok" style="display:none;font-size:12px;color:var(--green);margin-top:4px;font-weight:500">✓ Uploaded</div></div>
            <div class="fg"><label>Proof of identity <span class="req">*</span></label><div class="upload-area" id="up-id" onclick="fakeUpload('up-id','Identity uploaded','i-ok')"><div class="upload-icon">🪪</div><div class="upload-label"><strong>Click to upload</strong> Aadhaar / PAN</div><div class="upload-hint">PDF, JPG · Both sides · Max 10 MB</div></div><div id="i-ok" style="display:none;font-size:12px;color:var(--green);margin-top:4px;font-weight:500">✓ Uploaded</div></div>
            <div class="fg"><label>Proof of address <span class="req">*</span></label><div class="upload-area" id="up-addr" onclick="fakeUpload('up-addr','Address proof uploaded','a-ok')"><div class="upload-icon">🏠</div><div class="upload-label"><strong>Click to upload</strong></div><div class="upload-hint">Utility bill / Bank statement · Max 10 MB</div></div><div id="a-ok" style="display:none;font-size:12px;color:var(--green);margin-top:4px;font-weight:500">✓ Uploaded</div></div>
            <div class="fg"><label>Birth certificate <span class="req">*</span></label><div class="upload-area" id="up-birth" onclick="fakeUpload('up-birth','Birth certificate uploaded','b-ok')"><div class="upload-icon">📄</div><div class="upload-label"><strong>Click to upload</strong></div><div class="upload-hint">Municipal / Hospital · PDF · Max 10 MB</div></div><div id="b-ok" style="display:none;font-size:12px;color:var(--green);margin-top:4px;font-weight:500">✓ Uploaded</div></div>
          </div>
          <div style="background:var(--amber-pale);border-radius:var(--r-md);padding:14px 16px;font-size:13px;color:var(--amber);margin-top:1rem;border:1px solid rgba(146,89,10,0.15)">⚠️ All documents must be self-attested. Originals may be requested during biometric appointment.</div>
        </div>
        <div class="form-actions">
          <button class="btn btn-outline" onclick="gotoStep(2)">← Back</button>
          <button class="btn btn-gold" onclick="gotoStep(4)">Review Application →</button>
        </div>
      </div>
    </div>

    <!-- S4 -->
    <div id="form-s4" style="display:none">
      <div class="form-container">
        <div class="form-body">
          <div class="fshead">Review & Submit <span>Step 4</span></div>
          <div style="background:var(--cream);border-radius:var(--r-lg);padding:1.5rem;margin-bottom:1.5rem">
            <div style="font-size:11px;color:var(--text-dim);margin-bottom:12px;text-transform:uppercase;letter-spacing:.06em">Application Summary</div>
            <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px">
              <div><div style="font-size:11px;color:var(--text-dim);text-transform:uppercase;letter-spacing:.06em">Applicant</div><div style="font-weight:500;margin-top:2px" id="rv-name">—</div></div>
              <div><div style="font-size:11px;color:var(--text-dim);text-transform:uppercase;letter-spacing:.06em">Application Type</div><div style="font-weight:500;margin-top:2px">Fresh Passport</div></div>
              <div><div style="font-size:11px;color:var(--text-dim);text-transform:uppercase;letter-spacing:.06em">Booklet</div><div style="font-weight:500;margin-top:2px">Standard — 36 pages</div></div>
              <div><div style="font-size:11px;color:var(--text-dim);text-transform:uppercase;letter-spacing:.06em">Scheme</div><div style="font-weight:500;margin-top:2px">Normal Processing</div></div>
              <div><div style="font-size:11px;color:var(--text-dim);text-transform:uppercase;letter-spacing:.06em">Mobile</div><div style="font-weight:500;margin-top:2px" id="rv-mob">—</div></div>
              <div><div style="font-size:11px;color:var(--text-dim);text-transform:uppercase;letter-spacing:.06em">Email</div><div style="font-weight:500;margin-top:2px" id="rv-email">—</div></div>
            </div>
          </div>
          <div style="background:var(--blue-pale);border-radius:var(--r-md);padding:14px 16px;font-size:13px;color:var(--blue);border:1px solid rgba(26,79,138,0.15);margin-bottom:1.5rem">ℹ️ By submitting, you confirm all information is accurate. Providing false information is punishable under the Passport Act, 1967.</div>
          <div style="display:flex;align-items:center;gap:10px;padding:12px 0;border-top:1px solid var(--cream-dark)">
            <input type="checkbox" id="declaration" style="width:16px;height:16px;cursor:pointer;accent-color:var(--navy)">
            <label for="declaration" style="font-size:13.5px;cursor:pointer;font-weight:400">I declare that all information is true and correct to the best of my knowledge.</label>
          </div>
        </div>
        <div class="form-actions">
          <button class="btn btn-outline" onclick="gotoStep(3)">← Back</button>
          <button class="btn btn-gold" onclick="submitApp()" style="padding:11px 32px">Submit Application ✓</button>
        </div>
      </div>
    </div>

    <!-- SUCCESS -->
    <div id="form-success" style="display:none">
      <div class="form-container">
        <div class="confirm-box">
          <div class="confirm-icon">✓</div>
          <div style="font-family:'Cormorant Garamond',serif;font-size:28px;color:var(--navy);font-weight:500;margin-bottom:6px">Application Submitted!</div>
          <div style="font-size:14px;color:var(--text-dim);margin-bottom:8px">Your application reference number is:</div>
          <div class="confirm-id" id="success-id">PP-2024-XXXX</div>
          <div style="font-size:13.5px;color:var(--text-dim);max-width:400px;margin:0 auto 1.75rem;line-height:1.65">A confirmation has been sent to your registered email and mobile. Use this reference number to track your application at any time.</div>
          <div style="display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
            <button class="btn btn-primary" onclick="goTrack()">Track This Application</button>
            <button class="btn btn-outline" onclick="showPage('home')">Back to Home</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══ TRACK ══ -->
<div class="page" id="page-track">
  <div class="phb"><h1>Track Application</h1><p>Enter your application ID to see real-time processing status</p></div>
  <div class="track-wrap">
    <div class="track-box">
      <h2>Application Status Tracker</h2>
      <p>Enter the reference number from your confirmation SMS or email</p>
      <div class="track-row">
        <input type="text" id="track-inp" placeholder="e.g. PP-2024-1102" onkeydown="if(event.key==='Enter')doTrack()">
        <button class="btn btn-gold" onclick="doTrack()">Track →</button>
      </div>
      <div style="margin-top:1rem;font-size:12px;color:rgba(255,255,255,0.35)">Try: PP-2024-1101 (Approved) · PP-2024-1102 (Pending) · PP-2024-1103 (Review)</div>
    </div>
    <div class="track-result" id="track-result">
      <div class="trcard">
        <div class="trcard-hd">
          <div><div class="tr-name" id="tr-name">—</div><div class="tr-meta" id="tr-meta">—</div></div>
          <span class="badge" id="tr-badge">—</span>
        </div>
        <div class="tl-wrap"><div class="tl" id="tl-ct"></div></div>
      </div>
    </div>
    <div id="track-empty" style="display:none;text-align:center;padding:3rem;color:var(--text-dim)">
      <div style="font-size:32px;margin-bottom:1rem">🔍</div>
      <div style="font-weight:500;margin-bottom:6px">No application found</div>
      <div style="font-size:13px">Check the reference number and try again.</div>
    </div>
  </div>
</div>

<!-- ══ DASHBOARD ══ -->
<div class="page" id="page-dash">
  <div class="dash-layout">
    <aside class="dash-sidebar">
      <div class="ds-gl">Overview</div>
      <div class="ds-item active" onclick="setDsA(this)"><span class="ds-icon">⊞</span> Dashboard</div>
      <div class="ds-item" onclick="setDsA(this);filterDash('')"><span class="ds-icon">≡</span> All Applications <span class="ds-badge">12</span></div>
      <div class="ds-gl">By Status</div>
      <div class="ds-item" onclick="setDsA(this);filterDash('Pending')"><span class="ds-icon">⏳</span> Pending <span class="ds-badge">4</span></div>
      <div class="ds-item" onclick="setDsA(this);filterDash('Under Review')"><span class="ds-icon">🔍</span> Under Review</div>
      <div class="ds-item" onclick="setDsA(this);filterDash('Approved')"><span class="ds-icon">✓</span> Approved</div>
      <div class="ds-item" onclick="setDsA(this);filterDash('Rejected')"><span class="ds-icon">✕</span> Rejected</div>
      <div class="ds-gl">Tools</div>
      <div class="ds-item" onclick="setDsA(this)"><span class="ds-icon">📊</span> Analytics</div>
      <div class="ds-item" onclick="setDsA(this)"><span class="ds-icon">⚙</span> Settings</div>
    </aside>
    <div class="dash-main">
      <div class="dash-topbar">
        <div>
          <div class="dash-title">Good morning, Officer Priya</div>
          <div class="dash-sub">Monday, 13 April 2026 · Chennai Passport Seva Kendra</div>
        </div>
        <div style="display:flex;gap:10px">
          <button class="btn btn-outline" style="font-size:13px;padding:8px 16px" onclick="showToast('📊 Report exported to PDF')">Export Report</button>
          <button class="btn btn-primary" style="font-size:13px;padding:8px 16px" onclick="showPage('apply')">+ New Application</button>
        </div>
      </div>
      <div class="kpi-grid">
        <div class="kpi"><div class="kpi-l">Total Applications</div><div class="kpi-v">1,248</div><div class="kpi-d up">↑ 12% this month</div></div>
        <div class="kpi"><div class="kpi-l">Approved</div><div class="kpi-v">934</div><div class="kpi-d up">↑ 8.2% vs last month</div></div>
        <div class="kpi"><div class="kpi-l">Pending Review</div><div class="kpi-v">214</div><div class="kpi-d dn">4 new today</div></div>
        <div class="kpi"><div class="kpi-l">Avg. Processing Days</div><div class="kpi-v">3.2</div><div class="kpi-d up">↓ 0.5 vs last week</div></div>
      </div>
      <div class="dash-row">
        <div class="panel">
          <div class="panel-title">Applications by status <span class="panel-link" onclick="filterDash('')">View all</span></div>
          <div class="pb-row"><div class="pb-top"><span>Approved</span><span>934 · 74%</span></div><div class="pb-track"><div class="pb-fill" style="width:74%;background:var(--green)"></div></div></div>
          <div class="pb-row"><div class="pb-top"><span>Pending</span><span>214 · 17%</span></div><div class="pb-track"><div class="pb-fill" style="width:17%;background:var(--amber)"></div></div></div>
          <div class="pb-row"><div class="pb-top"><span>Under Review</span><span>60 · 5%</span></div><div class="pb-track"><div class="pb-fill" style="width:5%;background:var(--blue)"></div></div></div>
          <div class="pb-row" style="margin-bottom:0"><div class="pb-top"><span>Rejected</span><span>40 · 3%</span></div><div class="pb-track"><div class="pb-fill" style="width:3%;background:var(--red)"></div></div></div>
        </div>
        <div class="panel">
          <div class="panel-title">Passport type split</div>
          <div class="pb-row"><div class="pb-top"><span>Standard (36-page)</span><span>58%</span></div><div class="pb-track"><div class="pb-fill" style="width:58%;background:var(--blue)"></div></div></div>
          <div class="pb-row"><div class="pb-top"><span>Jumbo (60-page)</span><span>28%</span></div><div class="pb-track"><div class="pb-fill" style="width:28%;background:var(--navy)"></div></div></div>
          <div class="pb-row" style="margin-bottom:0"><div class="pb-top"><span>Tatkal / Emergency</span><span>14%</span></div><div class="pb-track"><div class="pb-fill" style="width:14%;background:var(--gold)"></div></div></div>
        </div>
      </div>
      <div class="panel">
        <div class="panel-title">
          Applications
          <div style="display:flex;gap:8px">
            <input type="text" placeholder="Search..." id="dash-search" oninput="searchDash(this.value)" style="border:1px solid var(--cream-dark);border-radius:var(--r-sm);padding:5px 10px;font-size:13px;width:180px;outline:none">
            <select id="dash-filter" onchange="filterDash(this.value)" style="border:1px solid var(--cream-dark);border-radius:var(--r-sm);padding:5px 10px;font-size:13px;outline:none;cursor:pointer">
              <option value="">All Statuses</option>
              <option>Approved</option><option>Pending</option><option>Under Review</option><option>Rejected</option>
            </select>
          </div>
        </div>
        <div style="overflow-x:auto">
          <table>
            <thead><tr><th>App ID</th><th>Applicant</th><th>Type</th><th>Scheme</th><th>Submitted</th><th>Officer</th><th>Status</th><th>Action</th></tr></thead>
            <tbody id="dash-tbody"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══ ABOUT ══ -->
<div class="page" id="page-about">
  <div class="phb"><h1>How It Works</h1><p>From application to passport in your hands — here's the full journey</p></div>
  <div class="section" style="padding-top:4rem">
    <div class="stag">The Process</div>
    <h2 class="stitle">Four simple steps to<br>your new passport</h2>
    <div class="proc-steps">
      <div class="proc-step"><div class="ps-num">1</div><div class="ps-title">Apply Online</div><div class="ps-desc">Fill the form with personal details, upload documents, and choose your passport type and scheme.</div></div>
      <div class="proc-step"><div class="ps-num">2</div><div class="ps-title">Document Verification</div><div class="ps-desc">Our system cross-references your Aadhaar, runs biometric checks, and validates all uploaded documents.</div></div>
      <div class="proc-step"><div class="ps-num">3</div><div class="ps-title">Police Verification</div><div class="ps-desc">A local officer visits your address. Tatkal applications are prioritised and resolved within 48 hours.</div></div>
      <div class="proc-step"><div class="ps-num">4</div><div class="ps-title">Print & Dispatch</div><div class="ps-desc">Your approved passport is printed and dispatched via Speed Post to your registered address.</div></div>
    </div>
  </div>
  <div style="background:var(--white)">
    <div class="section" style="padding-top:3rem;padding-bottom:3rem">
      <div class="stag">Documents Required</div>
      <h2 class="stitle">What you need to apply</h2>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:1.5rem">
        <div style="display:flex;gap:12px;align-items:flex-start;background:var(--cream);border-radius:var(--r-lg);padding:1.25rem;border:1px solid var(--cream-dark)"><span style="font-size:22px">🪪</span><div><div style="font-weight:600;margin-bottom:3px">Proof of Identity</div><div style="font-size:13px;color:var(--text-dim)">Aadhaar Card, PAN Card, Voter ID, or Driving Licence</div></div></div>
        <div style="display:flex;gap:12px;align-items:flex-start;background:var(--cream);border-radius:var(--r-lg);padding:1.25rem;border:1px solid var(--cream-dark)"><span style="font-size:22px">🏠</span><div><div style="font-weight:600;margin-bottom:3px">Proof of Address</div><div style="font-size:13px;color:var(--text-dim)">Utility bill, Bank statement, or Aadhaar Card with current address</div></div></div>
        <div style="display:flex;gap:12px;align-items:flex-start;background:var(--cream);border-radius:var(--r-lg);padding:1.25rem;border:1px solid var(--cream-dark)"><span style="font-size:22px">📅</span><div><div style="font-weight:600;margin-bottom:3px">Date of Birth Proof</div><div style="font-size:13px;color:var(--text-dim)">Birth certificate, School leaving certificate, or Aadhaar Card</div></div></div>
        <div style="display:flex;gap:12px;align-items:flex-start;background:var(--cream);border-radius:var(--r-lg);padding:1.25rem;border:1px solid var(--cream-dark)"><span style="font-size:22px">📸</span><div><div style="font-weight:600;margin-bottom:3px">Photograph</div><div style="font-size:13px;color:var(--text-dim)">Recent passport-size photo, white background, no glasses</div></div></div>
      </div>
    </div>
  </div>
  <div style="background:var(--navy);padding:4rem 2.5rem;text-align:center">
    <div style="font-family:'Cormorant Garamond',serif;font-size:34px;color:var(--white);margin-bottom:8px;font-weight:500">Ready to get started?</div>
    <div style="font-size:15px;color:rgba(255,255,255,0.5);margin-bottom:1.75rem">Apply now and track every step in real time.</div>
    <button class="btn-hp" onclick="showPage('apply')">Begin Application →</button>
  </div>
  <footer><strong>PassportSeva</strong> — OOSE Mini Project · Passport Automation System<br><span style="font-size:12px;opacity:.6">Government of India · Ministry of External Affairs · Not an official government website</span></footer>
</div>

<div class="toast-ct" id="toast-ct"></div>

<script>
const apps=[
  {id:'PP-2024-1101',name:'Arjun Mehta',type:'Standard',scheme:'Normal',date:'10 Apr 2026',officer:'Priya R.',status:'Approved'},
  {id:'PP-2024-1102',name:'Sneha Kapoor',type:'Tatkal',scheme:'Tatkal',date:'11 Apr 2026',officer:'Kumar S.',status:'Pending'},
  {id:'PP-2024-1103',name:'Rahul Verma',type:'Jumbo',scheme:'Normal',date:'11 Apr 2026',officer:'Priya R.',status:'Under Review'},
  {id:'PP-2024-1104',name:'Meera Singh',type:'Standard',scheme:'Normal',date:'12 Apr 2026',officer:'Anil T.',status:'Approved'},
  {id:'PP-2024-1105',name:'Dev Sharma',type:'Standard',scheme:'Normal',date:'13 Apr 2026',officer:'Kumar S.',status:'Rejected'},
  {id:'PP-2024-1106',name:'Anita Joshi',type:'Jumbo',scheme:'Tatkal',date:'13 Apr 2026',officer:'Priya R.',status:'Pending'},
  {id:'PP-2024-1107',name:'Rohan Pillai',type:'Standard',scheme:'Normal',date:'12 Apr 2026',officer:'Anil T.',status:'Approved'},
  {id:'PP-2024-1108',name:'Kavya Nair',type:'Standard',scheme:'Normal',date:'11 Apr 2026',officer:'Priya R.',status:'Approved'},
  {id:'PP-2024-1109',name:'Suresh Babu',type:'Tatkal',scheme:'Tatkal',date:'10 Apr 2026',officer:'Kumar S.',status:'Under Review'},
  {id:'PP-2024-1110',name:'Lakshmi Rao',type:'Standard',scheme:'Normal',date:'09 Apr 2026',officer:'Anil T.',status:'Approved'},
  {id:'PP-2024-1111',name:'Kiran Kumar',type:'Jumbo',scheme:'Normal',date:'08 Apr 2026',officer:'Priya R.',status:'Pending'},
  {id:'PP-2024-1112',name:'Preethi Iyer',type:'Standard',scheme:'Normal',date:'07 Apr 2026',officer:'Kumar S.',status:'Rejected'},
];
const trackDB={
  'PP-2024-1101':{name:'Arjun Mehta',meta:'PP-2024-1101 · Standard · Normal · Submitted 10 Apr 2026',status:'Approved',cls:'b-approved',tl:[
    {s:'done',t:'10 Apr 2026, 09:12 AM',ti:'Application submitted',d:'Application received and registration confirmed.'},
    {s:'done',t:'10 Apr 2026, 11:30 AM',ti:'Documents verified',d:'All documents verified by Officer Priya R.'},
    {s:'done',t:'11 Apr 2026, 02:00 PM',ti:'Police verification completed',d:'Field verification completed. No adverse findings.'},
    {s:'done',t:'12 Apr 2026, 08:00 AM',ti:'Passport printed',d:'Printed at Central Printing Facility, Hyderabad.'},
    {s:'done',t:'13 Apr 2026, 10:30 AM',ti:'Dispatched via Speed Post',d:'Tracking No. ED448273819IN. Expected: 15 Apr 2026.'},
  ]},
  'PP-2024-1102':{name:'Sneha Kapoor',meta:'PP-2024-1102 · Tatkal · Submitted 11 Apr 2026',status:'Pending',cls:'b-pending',tl:[
    {s:'done',t:'11 Apr 2026, 09:42 AM',ti:'Application submitted',d:'Application received and registration confirmed.'},
    {s:'done',t:'11 Apr 2026, 11:15 AM',ti:'Documents verified',d:'All documents verified by Officer Kumar S.'},
    {s:'active',t:'12 Apr 2026 (In Progress)',ti:'Police verification in progress',d:'Field verification initiated. Expected completion: 15 Apr 2026.'},
    {s:'idle',t:'Estimated: 16 Apr 2026',ti:'Passport printing',d:'Will be printed upon successful verification.'},
    {s:'idle',t:'Estimated: 18 Apr 2026',ti:'Dispatch via Speed Post',d:'To registered permanent address.'},
  ]},
  'PP-2024-1103':{name:'Rahul Verma',meta:'PP-2024-1103 · Jumbo · Normal · Submitted 11 Apr 2026',status:'Under Review',cls:'b-review',tl:[
    {s:'done',t:'11 Apr 2026, 10:05 AM',ti:'Application submitted',d:'Application received and registration confirmed.'},
    {s:'active',t:'11 Apr 2026, 02:30 PM',ti:'Document review in progress',d:'Additional documents requested. Please upload supporting address proof.'},
    {s:'idle',t:'Pending',ti:'Police verification',d:'Will begin after document review is complete.'},
    {s:'idle',t:'Pending',ti:'Passport printing',d:'Pending prior steps.'},
    {s:'idle',t:'Pending',ti:'Dispatch',d:'Pending prior steps.'},
  ]},
};

function showPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  document.querySelectorAll('.nav-links a').forEach(a=>a.classList.remove('active'));
  const n=document.getElementById('nav-'+id);
  if(n)n.classList.add('active');
  window.scrollTo(0,0);
  if(id==='dash')renderDash(apps);
}

function gotoStep(n){
  [1,2,3,4].forEach(i=>{
    const el=document.getElementById('form-s'+i);
    if(el)el.style.display=i===n?'block':'none';
    const stp=document.getElementById('stp-'+i);
    if(i<n){stp.className='step-item done';stp.querySelector('.step-num').textContent='✓';}
    else if(i===n){stp.className='step-item active';stp.querySelector('.step-num').textContent=i;}
    else{stp.className='step-item idle';stp.querySelector('.step-num').textContent=i;}
    const sc=document.getElementById('sc-'+i);
    if(sc)sc.className='step-connector'+(i<n?' done':'');
  });
  if(n===4)populateReview();
}

function populateReview(){
  const fn=document.getElementById('f-fname').value||'Not provided';
  const ln=document.getElementById('f-lname').value||'';
  document.getElementById('rv-name').textContent=fn+' '+ln;
  document.getElementById('rv-mob').textContent=document.getElementById('f-mob').value||'—';
  document.getElementById('rv-email').textContent=document.getElementById('f-email').value||'—';
}

function selRad(sel,...others){
  document.getElementById(sel).classList.add('selected');
  others.forEach(id=>document.getElementById(id).classList.remove('selected'));
}

function fakeUpload(zoneId,msg,statusId){
  const z=document.getElementById(zoneId);
  z.classList.add('uploaded');
  z.innerHTML='<div style="font-size:14px;font-weight:500;color:var(--green)">✓ '+msg+'</div>';
  const s=document.getElementById(statusId);
  if(s)s.style.display='block';
  showToast('📎 '+msg);
}

function submitApp(){
  const decl=document.getElementById('declaration');
  if(!decl.checked){showToast('⚠️ Please accept the declaration to proceed');return;}
  const fn=document.getElementById('f-fname').value.trim();
  if(!fn){showToast('⚠️ Please enter your first name in Step 2');return;}
  const ln=document.getElementById('f-lname').value.trim();
  const newId='PP-2024-'+(1112+apps.length+1);
  apps.unshift({id:newId,name:fn+' '+ln,type:'Standard',scheme:'Normal',date:'13 Apr 2026',officer:'Priya R.',status:'Pending'});
  [1,2,3,4].forEach(i=>{const el=document.getElementById('form-s'+i);if(el)el.style.display='none';});
  document.getElementById('form-success').style.display='block';
  document.getElementById('success-id').textContent=newId;
  window._lastId=newId;
  showToast('✅ Application submitted successfully!');
}

function goTrack(){
  showPage('track');
  if(window._lastId)document.getElementById('track-inp').value=window._lastId;
}

function doTrack(){
  const val=document.getElementById('track-inp').value.trim().toUpperCase();
  const res=document.getElementById('track-result');
  const empty=document.getElementById('track-empty');
  const d=trackDB[val];
  if(!d){res.classList.remove('visible');empty.style.display='block';return;}
  empty.style.display='none';
  document.getElementById('tr-name').textContent=d.name;
  document.getElementById('tr-meta').textContent=d.meta;
  const badge=document.getElementById('tr-badge');
  badge.textContent=d.status;badge.className='badge '+d.cls;
  document.getElementById('tl-ct').innerHTML=d.tl.map(e=>`<div class="tl-e ${e.s}"><div class="tl-dot"></div><div class="tl-time">${e.t}</div><div class="tl-title">${e.ti}</div><div class="tl-desc">${e.d}</div></div>`).join('');
  res.classList.add('visible');
}

function badgeCls(s){return{Approved:'b-approved',Pending:'b-pending','Under Review':'b-review',Rejected:'b-rejected'}[s]||'b-pending'}

function renderDash(data){
  const tb=document.getElementById('dash-tbody');
  if(!data.length){tb.innerHTML='<tr><td colspan="8" style="text-align:center;padding:2rem;color:var(--text-dim)">No applications found</td></tr>';return;}
  tb.innerHTML=data.map(a=>`<tr>
    <td class="mono">${a.id}</td>
    <td style="font-weight:500">${a.name}</td>
    <td>${a.type}</td><td>${a.scheme}</td><td>${a.date}</td><td>${a.officer}</td>
    <td><span class="badge ${badgeCls(a.status)}">${a.status}</span></td>
    <td><button class="tbl-btn" onclick="showToast('👁 Viewing ${a.id}')">View</button></td>
  </tr>`).join('');
}

function filterDash(status){
  document.getElementById('dash-filter').value=status;
  const q=document.getElementById('dash-search').value.toLowerCase();
  let f=status?apps.filter(a=>a.status===status):[...apps];
  if(q)f=f.filter(a=>a.name.toLowerCase().includes(q)||a.id.toLowerCase().includes(q));
  renderDash(f);
}

function searchDash(q){
  const status=document.getElementById('dash-filter').value;
  let f=status?apps.filter(a=>a.status===status):[...apps];
  if(q)f=f.filter(a=>a.name.toLowerCase().includes(q.toLowerCase())||a.id.toLowerCase().includes(q.toLowerCase()));
  renderDash(f);
}

function setDsA(el){document.querySelectorAll('.ds-item').forEach(i=>i.classList.remove('active'));el.classList.add('active')}

function showToast(msg){
  const tc=document.getElementById('toast-ct');
  const t=document.createElement('div');
  t.className='toast';
  const em=msg.match(/^[\u{1F300}-\u{1FFFF}⚠️ℹ️✅📊💾📎✓👁]/u)?.[0]||'ℹ️';
  t.innerHTML=`<span style="font-size:16px">${em}</span><span>${msg.replace(/^.{1,2}\s?/,'')}</span>`;
  tc.appendChild(t);setTimeout(()=>t.remove(),3500);
}

renderDash(apps);
gotoStep(2);
</script>
</body>
</html>
