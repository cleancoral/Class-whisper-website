#   
<!DOCTYPE html>  
  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>ClassWhisper — IYKYK 🤫</title>  
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Syne:wght@400;500;600;700;800&family=IBM+Plex+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">  
<style>  
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}  
:root{  
  --bg:#030303;--s1:#0a0a0a;--s2:#111;--s3:#1a1a1a;--s4:#252525;--s5:#333;  
  --t1:#fff;--t2:#e0e0e0;--t3:#999;--t4:#666;--t5:#444;  
  --acid:#D4FF00;--pink:#FF2D7B;--blue:#00D4FF;--lav:#B490FF;  
  --acid-g:rgba(212,255,0,.15);--pink-g:rgba(255,45,123,.12);  
}  
html{scroll-behavior:smooth}  
body{font-family:'Syne',sans-serif;background:var(--bg);color:var(--t1);overflow-x:hidden;-webkit-font-smoothing:antialiased}  
::selection{background:var(--acid);color:#000}  
  
/* ═══ LOADER ═══ */  
.loader{position:fixed;inset:0;background:#000;z-index:99999;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:24px;transition:opacity .6s,visibility .6s}  
.loader.done{opacity:0;visibility:hidden;pointer-events:none}  
.loader-text{font-family:‘Instrument Serif’,serif;font-size:clamp(2rem,5vw,4rem);font-style:italic;color:var(–acid);opacity:0;animation:loaderFade 2s ease forwards}  
.loader-sub{font-family:‘IBM Plex Mono’,monospace;font-size:.7rem;letter-spacing:.3em;text-transform:uppercase;color:var(–t4);opacity:0;animation:loaderFade 1.5s ease .5s forwards}  
.loader-bar{width:200px;height:2px;background:var(–s3);border-radius:2px;overflow:hidden;opacity:0;animation:loaderFade 1s ease .3s forwards}  
.loader-bar-fill{height:100%;background:var(–acid);animation:loaderProgress 2.2s cubic-bezier(.4,0,.2,1) forwards}  
@keyframes loaderFade{to{opacity:1}}  
@keyframes loaderProgress{from{width:0}to{width:100%}}  
  
/* ═══ GRAIN ═══ */  
body::before{content:’’;position:fixed;inset:0;background-image:url(“data:image/svg+xml,%3Csvg viewBox=‘0 0 512 512’ xmlns=‘http://www.w3.org/2000/svg’%3E%3Cfilter id=‘n’%3E%3CfeTurbulence type=‘fractalNoise’ baseFrequency=’.75’ numOctaves=‘4’ stitchTiles=‘stitch’/%3E%3C/filter%3E%3Crect width=‘100%25’ height=‘100%25’ filter=‘url(%23n)’ opacity=’.035’/%3E%3C/svg%3E”);pointer-events:none;z-index:10000}  
  
/* ═══ CANVAS ═══ */  
#particleCanvas{position:fixed;inset:0;z-index:0;pointer-events:none}  
  
/* ═══ NAV ═══ */  
nav{position:fixed;top:0;left:0;right:0;height:68px;padding:0 40px;display:flex;align-items:center;justify-content:space-between;z-index:1000;backdrop-filter:blur(24px) saturate(1.4);background:rgba(3,3,3,.6);border-bottom:1px solid rgba(255,255,255,.03);opacity:0;animation:fadeIn .8s ease 2.5s forwards}  
@keyframes fadeIn{to{opacity:1}}  
  
.logo{display:flex;align-items:center;gap:10px;text-decoration:none;color:var(–t1)}  
.logo-mark{width:32px;height:32px;background:var(–acid);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.85rem;transition:all .4s cubic-bezier(.34,1.56,.64,1)}  
.logo:hover .logo-mark{transform:scale(1.15) rotate(-10deg);box-shadow:0 0 30px var(–acid-g)}  
.logo-word{font-family:‘Instrument Serif’,serif;font-size:1.25rem;font-weight:400;letter-spacing:-.01em}  
  
.nav-links{display:flex;gap:32px;list-style:none}  
.nav-links a{color:var(–t4);text-decoration:none;font-size:.72rem;font-weight:600;letter-spacing:.12em;text-transform:uppercase;transition:color .3s}  
.nav-links a:hover{color:var(–t1)}  
  
.nav-right{display:flex;align-items:center;gap:14px}  
.nav-pill{font-family:‘IBM Plex Mono’,monospace;font-size:.65rem;letter-spacing:.1em;text-transform:uppercase;padding:6px 16px;border:1px solid var(–s4);border-radius:100px;color:var(–t3);display:flex;align-items:center;gap:8px}  
.nav-pill .live{width:6px;height:6px;background:var(–acid);border-radius:50%;animation:pulse 2s infinite}  
@keyframes pulse{0%,100%{opacity:1;box-shadow:0 0 0 0 var(–acid-g)}50%{opacity:.7;box-shadow:0 0 0 6px transparent}}  
  
.btn-nav{background:var(–acid);color:#000;border:none;padding:9px 24px;font-family:‘Syne’,sans-serif;font-size:.72rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;border-radius:100px;cursor:pointer;transition:all .3s cubic-bezier(.34,1.56,.64,1)}  
.btn-nav:hover{transform:translateY(-1px) scale(1.04);box-shadow:0 6px 24px var(–acid-g)}  
  
/* ═══ HERO ═══ */  
.hero{min-height:100vh;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;padding:100px 40px 60px;position:relative;z-index:1}  
  
.hero-badge{display:inline-flex;align-items:center;gap:10px;background:rgba(212,255,0,.06);border:1px solid rgba(212,255,0,.15);padding:8px 22px;border-radius:100px;font-family:‘IBM Plex Mono’,monospace;font-size:.65rem;font-weight:600;letter-spacing:.15em;text-transform:uppercase;color:var(–acid);margin-bottom:40px;opacity:0;animation:heroUp .8s cubic-bezier(.16,1,.3,1) 2.4s both}  
  
.hero h1{font-family:‘Instrument Serif’,serif;font-size:clamp(3.8rem,11vw,10.5rem);font-weight:400;line-height:.88;letter-spacing:-.04em;margin-bottom:32px}  
.hero h1 .line{display:block;overflow:hidden}  
.hero h1 .line span{display:block;transform:translateY(115%);animation:heroSlide 1.3s cubic-bezier(.16,1,.3,1) both}  
.hero h1 .line:nth-child(1) span{animation-delay:2.5s}  
.hero h1 .line:nth-child(2) span{animation-delay:2.65s}  
.hero h1 .line:nth-child(3) span{animation-delay:2.8s}  
@keyframes heroSlide{to{transform:translateY(0)}}  
@keyframes heroUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:none}}  
  
.hero h1 i{font-style:italic;color:var(–acid)}  
.hero h1 .pink{color:var(–pink)}  
  
.hero-sub{font-family:‘Instrument Serif’,serif;font-size:clamp(1.1rem,2vw,1.5rem);font-style:italic;color:var(–t3);margin-bottom:48px;opacity:0;animation:heroUp .8s ease 3.1s both;max-width:500px}  
  
.hero-ctas{display:flex;gap:16px;align-items:center;opacity:0;animation:heroUp .8s ease 3.3s both}  
  
.btn-hero{background:var(–acid);color:#000;border:none;padding:18px 48px;font-family:‘Syne’,sans-serif;font-size:.88rem;font-weight:700;letter-spacing:.06em;text-transform:uppercase;border-radius:100px;cursor:pointer;position:relative;overflow:hidden;transition:all .4s cubic-bezier(.34,1.56,.64,1)}  
.btn-hero:hover{transform:translateY(-3px) scale(1.03);box-shadow:0 12px 40px var(–acid-g),0 0 100px rgba(212,255,0,.08)}  
.btn-hero::after{content:’’;position:absolute;inset:0;background:linear-gradient(90deg,transparent 30%,rgba(255,255,255,.25) 50%,transparent 70%);transform:translateX(-100%);transition:transform .6s}  
.btn-hero:hover::after{transform:translateX(100%)}  
  
.btn-ghost{background:transparent;color:var(–t2);border:1px solid var(–s4);padding:18px 40px;font-family:‘Syne’,sans-serif;font-size:.88rem;font-weight:500;letter-spacing:.04em;text-transform:uppercase;border-radius:100px;cursor:pointer;transition:all .3s}  
.btn-ghost:hover{border-color:var(–t2);background:rgba(255,255,255,.03)}  
  
.hero-scroll{position:absolute;bottom:28px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:8px;opacity:0;animation:heroUp 1s ease 3.8s both}  
.hero-scroll-txt{font-family:‘IBM Plex Mono’,monospace;font-size:.55rem;letter-spacing:.3em;text-transform:uppercase;color:var(–t5)}  
.hero-scroll-line{width:1px;height:44px;position:relative;overflow:hidden}  
.hero-scroll-line::before{content:’’;position:absolute;top:0;width:100%;height:100%;background:var(–acid);animation:scrollLine 2s ease-in-out infinite}  
@keyframes scrollLine{0%{top:-100%;height:100%}50%{top:0;height:100%}100%{top:100%;height:100%}}  
  
/* ═══ LIVE FEED TICKER ═══ */  
.ticker-wrap{overflow:hidden;border-top:1px solid rgba(255,255,255,.04);border-bottom:1px solid rgba(255,255,255,.04);background:var(–s1);position:relative;z-index:1}  
.ticker{display:flex;width:max-content;animation:tick 60s linear infinite}  
.ticker:hover{animation-play-state:paused}  
@keyframes tick{to{transform:translateX(-50%)}}  
.ticker-item{display:flex;align-items:center;gap:12px;padding:16px 40px;white-space:nowrap;border-right:1px solid rgba(255,255,255,.04)}  
.ticker-avatar{width:28px;height:28px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.6rem;font-weight:700;flex-shrink:0}  
.ticker-avatar.g1{background:var(–acid);color:#000}  
.ticker-avatar.g2{background:var(–pink);color:#fff}  
.ticker-avatar.g3{background:var(–blue);color:#000}  
.ticker-avatar.g4{background:var(–lav);color:#000}  
.ticker-content{display:flex;flex-direction:column}  
.ticker-who{font-size:.72rem;font-weight:600;color:var(–t2)}  
.ticker-what{font-size:.68rem;color:var(–t4);font-weight:400}  
.ticker-what strong{color:var(–acid);font-weight:600}  
.ticker-time{font-family:‘IBM Plex Mono’,monospace;font-size:.58rem;color:var(–t5);margin-left:8px;flex-shrink:0}  
  
/* ═══ STATS STRIP ═══ */  
.stats{display:grid;grid-template-columns:repeat(4,1fr);position:relative;z-index:1}  
.stat{padding:52px 32px;text-align:center;border-right:1px solid rgba(255,255,255,.04);background:var(–bg);position:relative;overflow:hidden;transition:background .4s}  
.stat:last-child{border-right:none}  
.stat:hover{background:var(–s1)}  
.stat:hover .stat-val{transform:scale(1.08)}  
.stat-val{font-family:‘IBM Plex Mono’,monospace;font-size:clamp(2rem,4vw,3.2rem);font-weight:700;color:var(–acid);transition:transform .4s cubic-bezier(.34,1.56,.64,1);line-height:1}  
.stat-lbl{font-size:.68rem;color:var(–t4);margin-top:8px;letter-spacing:.1em;text-transform:uppercase;font-weight:500}  
  
/* ═══ SECTION BASE ═══ */  
.sec{padding:140px 48px;position:relative;z-index:1}  
.sec-tag{font-family:‘IBM Plex Mono’,monospace;font-size:.6rem;letter-spacing:.25em;text-transform:uppercase;color:var(–acid);margin-bottom:20px;display:flex;align-items:center;gap:12px}  
.sec-tag::before{content:’’;width:20px;height:1px;background:var(–acid)}  
.sec-h{font-family:‘Instrument Serif’,serif;font-size:clamp(2.4rem,5vw,4.2rem);font-weight:400;line-height:1.05;letter-spacing:-.03em;margin-bottom:20px}  
.sec-h i{font-style:italic;color:var(–acid)}  
.sec-h .pink{color:var(–pink)}  
.sec-p{font-size:1.05rem;line-height:1.7;color:var(–t3);max-width:520px;font-weight:400}  
  
/* ═══ PROBLEM — ANIMATED IMESSAGE ═══ */  
.problem{background:var(–s1)}  
.problem-grid{max-width:1400px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:100px;align-items:center}  
  
.imessage{background:var(–s2);border-radius:24px;padding:32px 24px;max-width:420px;display:flex;flex-direction:column;gap:12px;border:1px solid rgba(255,255,255,.05);box-shadow:0 40px 80px rgba(0,0,0,.4)}  
.imessage-header{text-align:center;padding-bottom:16px;border-bottom:1px solid rgba(255,255,255,.05);margin-bottom:8px}  
.imessage-header .name{font-size:.85rem;font-weight:600}  
.imessage-header .status{font-size:.65rem;color:var(–t4)}  
  
.msg{max-width:85%;padding:12px 18px;border-radius:20px;font-size:.88rem;line-height:1.45;opacity:0;transform:translateY(10px) scale(.95)}  
.msg.in{background:var(–s4);align-self:flex-start;border-bottom-left-radius:4px;color:var(–t2)}  
.msg.out{background:#0B84FE;align-self:flex-end;border-bottom-right-radius:4px;color:#fff}  
.msg.show{opacity:1;transform:none;transition:all .4s cubic-bezier(.16,1,.3,1)}  
  
.typing{display:flex;gap:5px;padding:12px 18px;background:var(–s4);border-radius:20px;border-bottom-left-radius:4px;align-self:flex-start;opacity:0;transform:translateY(10px);max-width:70px}  
.typing.show{opacity:1;transform:none;transition:all .3s ease}  
.typing.hide{opacity:0;transition:opacity .2s}  
.typing-dot{width:7px;height:7px;background:var(–t4);border-radius:50%;animation:typingBounce 1.4s ease-in-out infinite}  
.typing-dot:nth-child(2){animation-delay:.2s}  
.typing-dot:nth-child(3){animation-delay:.4s}  
@keyframes typingBounce{0%,60%,100%{transform:translateY(0)}30%{transform:translateY(-6px)}}  
  
.msg-result{background:linear-gradient(135deg,var(–s3),var(–s2));border:1px solid var(–pink);border-radius:16px;padding:24px;text-align:center;opacity:0;transform:scale(.9)}  
.msg-result.show{opacity:1;transform:none;transition:all .5s cubic-bezier(.16,1,.3,1)}  
.msg-result p{color:var(–pink);font-weight:700;font-size:1rem}  
.msg-result .sub{color:var(–t3);font-weight:400;font-size:.82rem;margin-top:4px}  
.msg-result .price{font-family:‘IBM Plex Mono’,monospace;color:var(–pink);font-size:1.5rem;font-weight:700;margin-top:8px}  
  
/* ═══ REVIEW SHOWCASE ═══ */  
.showcase{background:var(–bg);overflow:hidden}  
.showcase-head{max-width:1400px;margin:0 auto 80px;display:flex;justify-content:space-between;align-items:flex-end}  
.showcase-scroll{max-width:1400px;margin:0 auto;display:grid;grid-template-columns:1.2fr .8fr 1fr;gap:20px}  
  
.rcard{background:var(–s1);border:1px solid rgba(255,255,255,.05);border-radius:16px;padding:36px;transition:all .5s cubic-bezier(.16,1,.3,1);position:relative;overflow:hidden}  
.rcard::before{content:’’;position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(–acid),var(–pink),var(–blue));opacity:0;transition:opacity .4s}  
.rcard:hover{border-color:rgba(255,255,255,.1);transform:translateY(-8px);box-shadow:0 30px 80px rgba(0,0,0,.5)}  
.rcard:hover::before{opacity:1}  
  
.rcard.hero-card{background:linear-gradient(170deg,var(–s1) 0%,rgba(212,255,0,.03) 100%);border-color:rgba(212,255,0,.12);grid-row:span 2}  
  
.rcard-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:20px}  
.rcard-studio{font-size:.68rem;font-weight:700;letter-spacing:.15em;text-transform:uppercase;color:var(–t2)}  
.rcard-class{font-family:‘Instrument Serif’,serif;font-size:1.3rem;margin-top:4px;line-height:1.2}  
.rcard-class .ins{color:var(–acid)}  
.rcard-time{font-family:‘IBM Plex Mono’,monospace;font-size:.62rem;color:var(–t4);margin-top:6px;letter-spacing:.03em}  
.rcard-badge{font-size:.58rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:5px 14px;border-radius:100px;white-space:nowrap;flex-shrink:0}  
.rcard-badge.top{background:var(–acid-g);color:var(–acid);border:1px solid rgba(212,255,0,.2)}  
.rcard-badge.brutal{background:var(–pink-g);color:var(–pink);border:1px solid rgba(255,45,123,.2)}  
.rcard-badge.hype{background:rgba(0,212,255,.08);color:var(–blue);border:1px solid rgba(0,212,255,.2)}  
  
.rcard-tags{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:24px}  
.rcard-tag{font-size:.66rem;font-weight:500;background:var(–s3);padding:5px 14px;border-radius:100px;color:var(–t2);border:1px solid rgba(255,255,255,.04);transition:all .3s}  
.rcard-tag:hover{border-color:rgba(255,255,255,.15);background:var(–s4)}  
  
.rcard-dims{display:flex;flex-direction:column;gap:12px;margin-bottom:28px}  
.rdim{display:flex;align-items:center;gap:12px}  
.rdim-lbl{font-size:.65rem;color:var(–t4);width:85px;flex-shrink:0;letter-spacing:.06em;text-transform:uppercase;font-weight:600}  
.rdim-track{flex:1;height:3px;background:var(–s3);border-radius:4px;overflow:visible;position:relative}  
.rdim-fill{height:100%;border-radius:4px;position:relative;transition:width 2s cubic-bezier(.16,1,.3,1)}  
.rdim-fill::after{content:’’;position:absolute;right:-3px;top:-3px;width:9px;height:9px;border-radius:50%;background:inherit;box-shadow:0 0 12px currentColor}  
.rdim-fill.c1{background:var(–acid);color:var(–acid)}  
.rdim-fill.c2{background:var(–pink);color:var(–pink)}  
.rdim-fill.c3{background:var(–lav);color:var(–lav)}  
.rdim-fill.c4{background:var(–blue);color:var(–blue)}  
.rdim-val{font-family:‘IBM Plex Mono’,monospace;font-size:.7rem;font-weight:700;color:var(–t2);width:26px;text-align:right}  
  
.rcard-quote{font-family:‘Instrument Serif’,serif;font-size:1.05rem;font-style:italic;line-height:1.6;color:var(–t2);margin-bottom:24px;padding-left:18px;border-left:2px solid var(–acid)}  
.rcard-author{display:flex;align-items:center;gap:12px}  
.rcard-av{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.7rem;font-weight:700;flex-shrink:0}  
.rcard-av.v1{background:var(–acid);color:#000}  
.rcard-av.v2{background:var(–pink);color:#fff}  
.rcard-av.v3{background:var(–blue);color:#000}  
.rcard-aname{font-size:.82rem;font-weight:600}  
.rcard-ameta{font-size:.65rem;color:var(–t4)}  
  
.rcard-it{margin-top:20px;padding:16px 20px;background:rgba(212,255,0,.04);border:1px solid rgba(212,255,0,.1);border-radius:10px;display:flex;align-items:center;gap:14px}  
.rcard-it-icon{font-size:1.3rem}  
.rcard-it-label{font-size:.78rem;font-weight:700;color:var(–acid)}  
.rcard-it-sub{font-size:.68rem;color:var(–t4)}  
  
/* ═══ DIMENSIONS ═══ */  
.dims{background:var(–s1)}  
.dims-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:2px;margin-top:72px;max-width:1400px;margin-left:auto;margin-right:auto;border-radius:16px;overflow:hidden}  
.dcard{background:var(–s2);padding:48px 36px;position:relative;transition:all .4s;overflow:hidden}  
.dcard::after{content:’’;position:absolute;bottom:0;left:0;right:0;height:3px;transform:scaleX(0);transition:transform .4s;transform-origin:left}  
.dcard:hover{background:var(–s3)}  
.dcard:hover::after{transform:scaleX(1)}  
.dcard:nth-child(1)::after{background:var(–acid)}  
.dcard:nth-child(2)::after{background:var(–pink)}  
.dcard:nth-child(3)::after{background:var(–lav)}  
.dcard:nth-child(4)::after{background:var(–blue)}  
.dcard:nth-child(5)::after{background:var(–pink)}  
.dcard:nth-child(6)::after{background:var(–acid)}  
.dcard-num{font-family:‘IBM Plex Mono’,monospace;font-size:4rem;font-weight:700;color:var(–s3);line-height:1;margin-bottom:16px;transition:color .4s}  
.dcard:hover .dcard-num{color:var(–s4)}  
.dcard h4{font-family:‘Syne’,sans-serif;font-size:1rem;font-weight:700;margin-bottom:10px;display:flex;align-items:center;gap:10px}  
.dcard p{font-size:.85rem;color:var(–t3);line-height:1.6;font-weight:400}  
  
/* ═══ HOW ═══ */  
.how{background:var(–bg)}  
.how-flow{display:grid;grid-template-columns:repeat(4,1fr);gap:0;margin-top:80px;max-width:1400px;margin-left:auto;margin-right:auto;position:relative}  
.how-flow::before{content:’’;position:absolute;top:44px;left:12%;right:12%;height:1px;background:repeating-linear-gradient(90deg,var(–s4) 0,var(–s4) 8px,transparent 8px,transparent 16px)}  
.how-step{text-align:center;padding:0 28px;position:relative}  
.how-n{width:56px;height:56px;margin:0 auto 24px;display:flex;align-items:center;justify-content:center;font-family:‘IBM Plex Mono’,monospace;font-size:1.1rem;font-weight:700;color:var(–acid);background:var(–s2);border:1px solid var(–s4);border-radius:50%;position:relative;z-index:2;transition:all .5s cubic-bezier(.34,1.56,.64,1)}  
.how-step:hover .how-n{background:var(–acid);color:#000;border-color:var(–acid);box-shadow:0 0 48px var(–acid-g);transform:scale(1.15)}  
.how-step h3{font-family:‘Instrument Serif’,serif;font-size:1.2rem;margin-bottom:10px}  
.how-step p{font-size:.85rem;color:var(–t3);line-height:1.6}  
  
/* ═══ MARKET (VC SECTION) ═══ */  
.market{background:var(–s1);overflow:hidden}  
.market-layout{max-width:1400px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:100px;align-items:center}  
.market-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}  
.mcard{background:var(–s2);border:1px solid rgba(255,255,255,.04);border-radius:14px;padding:32px 28px;transition:all .4s cubic-bezier(.16,1,.3,1)}  
.mcard:hover{border-color:rgba(212,255,0,.15);transform:translateY(-4px);box-shadow:0 16px 48px rgba(0,0,0,.3)}  
.mcard-val{font-family:‘IBM Plex Mono’,monospace;font-size:2.2rem;font-weight:700;line-height:1}  
.mcard-val.c1{color:var(–acid)}  
.mcard-val.c2{color:var(–pink)}  
.mcard-val.c3{color:var(–lav)}  
.mcard-val.c4{color:var(–blue)}  
.mcard-lbl{font-size:.78rem;color:var(–t3);margin-top:8px;line-height:1.4;font-weight:400}  
  
/* ═══ EXPANSION ═══ */  
.expansion{background:var(–bg);text-align:center}  
.cities{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;margin-top:60px;max-width:1000px;margin-left:auto;margin-right:auto}  
.city{padding:11px 26px;border-radius:100px;font-size:.82rem;font-weight:500;border:1px solid rgba(255,255,255,.06);color:var(–t3);transition:all .3s;cursor:default}  
.city.now{background:var(–acid);color:#000;font-weight:700;border-color:var(–acid);box-shadow:0 0 28px var(–acid-g)}  
.city.next{border-color:rgba(212,255,0,.2);color:var(–acid)}  
.city.next:hover{background:var(–acid-g);border-color:rgba(212,255,0,.3)}  
.city.later{opacity:.35}  
.exp-timeline{margin-top:32px;font-family:‘IBM Plex Mono’,monospace;font-size:.68rem;color:var(–t4);letter-spacing:.08em}  
.exp-timeline span{color:var(–acid);font-weight:700}  
  
/* ═══ SOCIAL PROOF WALL ═══ */  
.buzz{background:var(–s1);overflow:hidden}  
.buzz-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;max-width:1400px;margin:72px auto 0}  
.buzz-card{background:var(–s2);border:1px solid rgba(255,255,255,.04);border-radius:14px;padding:28px;transition:all .4s}  
.buzz-card:hover{border-color:rgba(255,255,255,.1);transform:translateY(-4px)}  
.buzz-card-top{display:flex;align-items:center;gap:10px;margin-bottom:14px}  
.buzz-card-av{width:36px;height:36px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.68rem;font-weight:700}  
.buzz-card-name{font-size:.82rem;font-weight:600}  
.buzz-card-handle{font-size:.7rem;color:var(–t4)}  
.buzz-card p{font-size:.9rem;line-height:1.55;color:var(–t2)}  
.buzz-card p strong{color:var(–acid);font-weight:700}  
.buzz-card-date{font-family:‘IBM Plex Mono’,monospace;font-size:.6rem;color:var(–t5);margin-top:14px;letter-spacing:.05em}  
  
/* ═══ FOUNDER ═══ */  
.founder{background:var(–bg);display:flex;justify-content:center}  
.founder-inner{max-width:740px;text-align:center;position:relative}  
.founder-mark{font-family:‘Instrument Serif’,serif;font-size:10rem;color:var(–acid);opacity:.08;position:absolute;top:-50px;left:-10px;line-height:1;pointer-events:none}  
.founder-text{font-family:‘Instrument Serif’,serif;font-size:clamp(1.3rem,2.5vw,1.7rem);font-style:italic;line-height:1.65;color:var(–t2);margin-bottom:36px;position:relative;z-index:2}  
.founder-text strong{color:var(–t1);font-weight:600;font-style:normal}  
.founder-text .highlight{background:linear-gradient(transparent 60%,rgba(212,255,0,.15) 60%);padding:0 4px}  
.founder-who{font-weight:700;font-size:1rem;letter-spacing:.02em}  
.founder-title{font-size:.8rem;color:var(–t4);margin-top:4px}  
  
/* ═══ CTA ═══ */  
.cta{background:var(–bg);text-align:center;padding:160px 48px;position:relative;overflow:hidden}  
.cta-orb{position:absolute;width:1000px;height:1000px;border-radius:50%;top:50%;left:50%;transform:translate(-50%,-50%);background:radial-gradient(circle,rgba(212,255,0,.05) 0%,transparent 50%);filter:blur(40px);pointer-events:none}  
.cta-orb2{position:absolute;width:600px;height:600px;border-radius:50%;top:60%;left:30%;transform:translate(-50%,-50%);background:radial-gradient(circle,rgba(255,45,123,.03) 0%,transparent 50%);filter:blur(60px);pointer-events:none}  
.cta-inner{position:relative;z-index:2}  
.cta .sec-tag{justify-content:center}  
.cta .sec-tag::before{display:none}  
.cta .sec-h{margin:0 auto 24px;text-align:center;max-width:800px;font-size:clamp(2.8rem,6vw,5.5rem)}  
.cta .sec-p{margin:0 auto 60px;text-align:center;max-width:480px}  
  
.cta-form{display:flex;max-width:540px;margin:0 auto;background:var(–s1);border:1px solid rgba(255,255,255,.08);border-radius:100px;padding:6px;transition:all .3s}  
.cta-form:focus-within{border-color:var(–acid);box-shadow:0 0 40px rgba(212,255,0,.08)}  
.cta-input{flex:1;background:transparent;border:none;padding:16px 28px;font-family:‘Syne’,sans-serif;font-size:.95rem;color:var(–t1);outline:none}  
.cta-input::placeholder{color:var(–t5)}  
.cta-btn{background:var(–acid);color:#000;border:none;padding:16px 36px;font-family:‘Syne’,sans-serif;font-size:.78rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;border-radius:100px;cursor:pointer;transition:all .3s;white-space:nowrap}  
.cta-btn:hover{box-shadow:0 4px 24px var(–acid-g);transform:scale(1.02)}  
  
.cta-note{margin-top:20px;font-size:.78rem;color:var(–t4)}  
.cta-note span{color:var(–acid);font-weight:700}  
  
.cta-badges{display:flex;justify-content:center;gap:28px;margin-top:48px}  
.cta-badge{display:flex;align-items:center;gap:8px;font-size:.72rem;color:var(–t4)}  
  
/* ═══ FOOTER ═══ */  
footer{background:var(–s1);border-top:1px solid rgba(255,255,255,.04);padding:72px 48px 36px;position:relative;z-index:1}  
.ft-inner{max-width:1400px;margin:0 auto}  
.ft-top{display:grid;grid-template-columns:2.5fr 1fr 1fr 1fr 1fr;gap:48px;margin-bottom:56px}  
.ft-desc{color:var(–t4);font-size:.88rem;line-height:1.6;margin-top:16px;max-width:300px}  
.ft-col h6{font-size:.65rem;letter-spacing:.18em;text-transform:uppercase;font-weight:700;margin-bottom:18px;color:var(–t2)}  
.ft-col a{display:block;color:var(–t4);text-decoration:none;font-size:.85rem;margin-bottom:11px;transition:color .3s}  
.ft-col a:hover{color:var(–acid)}  
.ft-bottom{border-top:1px solid rgba(255,255,255,.04);padding-top:24px;display:flex;justify-content:space-between;align-items:center}  
.ft-copy{font-size:.7rem;color:var(–t5)}  
.ft-socials{display:flex;gap:24px}  
.ft-socials a{color:var(–t4);text-decoration:none;font-size:.7rem;letter-spacing:.1em;text-transform:uppercase;font-weight:600;transition:color .3s}  
.ft-socials a:hover{color:var(–acid)}  
  
/* ═══ REVEALS ═══ */  
.reveal{opacity:0;transform:translateY(50px);transition:all 1s cubic-bezier(.16,1,.3,1)}  
.reveal.vis{opacity:1;transform:none}  
.stagger>*{opacity:0;transform:translateY(30px);transition:all .8s cubic-bezier(.16,1,.3,1)}  
.stagger.vis>*:nth-child(1){transition-delay:0s;opacity:1;transform:none}  
.stagger.vis>*:nth-child(2){transition-delay:.06s;opacity:1;transform:none}  
.stagger.vis>*:nth-child(3){transition-delay:.12s;opacity:1;transform:none}  
.stagger.vis>*:nth-child(4){transition-delay:.18s;opacity:1;transform:none}  
.stagger.vis>*:nth-child(5){transition-delay:.24s;opacity:1;transform:none}  
.stagger.vis>*:nth-child(6){transition-delay:.3s;opacity:1;transform:none}  
  
/* ═══ RESPONSIVE ═══ */  
@media(max-width:1024px){  
.showcase-scroll,.problem-grid,.market-layout{grid-template-columns:1fr}  
.rcard.hero-card{grid-row:auto}  
.ft-top{grid-template-columns:1fr 1fr;gap:32px}  
}  
@media(max-width:768px){  
nav{padding:0 20px}.nav-links{display:none}  
.sec{padding:80px 20px}  
.hero{padding:120px 20px 80px}  
.hero-ctas{flex-direction:column;width:100%}  
.btn-hero,.btn-ghost{width:100%;text-align:center}  
.stats{grid-template-columns:1fr 1fr}  
.dims-grid{grid-template-columns:1fr}  
.how-flow{grid-template-columns:1fr 1fr;gap:40px}.how-flow::before{display:none}  
.buzz-grid{grid-template-columns:1fr}  
.market-grid{grid-template-columns:1fr}  
.cta-form{flex-direction:column;border-radius:16px;gap:0}  
.cta-btn{border-radius:100px}  
.cta-badges{flex-direction:column;align-items:center;gap:14px}  
.cities{gap:6px}.city{padding:9px 18px;font-size:.75rem}  
.ft-top{grid-template-columns:1fr}  
}  
</style>  
  
</head>  
<body>  
  
<!-- LOADER -->  
  
<div class="loader" id="loader">  
  <div class="loader-text">🤫</div>  
  <div class="loader-bar"><div class="loader-bar-fill"></div></div>  
  <div class="loader-sub">If you know, you know</div>  
</div>  
  
<!-- PARTICLES -->  
  
<canvas id="particleCanvas"></canvas>  
  
<!-- NAV -->  
  
<nav>  
  <a href="#" class="logo">  
    <span class="logo-mark">🤫</span>  
    <span class="logo-word">ClassWhisper</span>  
  </a>  
  <ul class="nav-links">  
    <li><a href="#reviews">Reviews</a></li>  
    <li><a href="#system">Rating System</a></li>  
    <li><a href="#how">How It Works</a></li>  
    <li><a href="#market">Opportunity</a></li>  
  </ul>  
  <div class="nav-right">  
    <span class="nav-pill"><span class="live"></span> ATL Beta</span>  
    <button class="btn-nav" onclick="document.getElementById('waitlist').scrollIntoView({behavior:'smooth'})">Get Access</button>  
  </div>  
</nav>  
  
<!-- HERO -->  
  
<section class="hero">  
  <div class="hero-badge"><span class="live"></span> Invite Only · Atlanta Q3 2026</div>  
  <h1>  
    <span class="line"><span>Your studio has</span></span>  
    <span class="line"><span>five stars. <i>Your class</i></span></span>  
    <span class="line"><span>needs a <span class="pink">whisper.</span></span></span>  
  </h1>  
  <p class="hero-sub">The insider review platform for people who don't just go to class — they have a class, an instructor, a row, and a playlist opinion.</p>  
  <div class="hero-ctas">  
    <button class="btn-hero" onclick="document.getElementById('waitlist').scrollIntoView({behavior:'smooth'})">Request Early Access →</button>  
    <button class="btn-ghost" onclick="document.getElementById('how').scrollIntoView({behavior:'smooth'})">See How It Works</button>  
  </div>  
  <div class="hero-scroll">  
    <span class="hero-scroll-txt">Scroll</span>  
    <div class="hero-scroll-line"></div>  
  </div>  
</section>  
  
<!-- LIVE FEED TICKER -->  
  
<div class="ticker-wrap">  
  <div class="ticker" id="liveTicker">  
    <div class="ticker-item"><div class="ticker-avatar g1">JT</div><div class="ticker-content"><span class="ticker-who">Jasmine T.</span><span class="ticker-what">whispered about <strong>Sweat ATL · Rhythm Ride</strong></span></div><span class="ticker-time">2m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g2">MK</div><div class="ticker-content"><span class="ticker-who">Marcus K.</span><span class="ticker-what">whispered about <strong>Solidcore · [Full Body]</strong></span></div><span class="ticker-time">4m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g3">AL</div><div class="ticker-content"><span class="ticker-who">Aisha L.</span><span class="ticker-what">whispered about <strong>Barry's ATL · Arms & Abs</strong></span></div><span class="ticker-time">7m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g4">DP</div><div class="ticker-content"><span class="ticker-who">Devon P.</span><span class="ticker-what">whispered about <strong>Club Pilates · Reformer Flow</strong></span></div><span class="ticker-time">11m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g1">NR</div><div class="ticker-content"><span class="ticker-who">Nina R.</span><span class="ticker-what">whispered about <strong>Orange Theory · 2G</strong></span></div><span class="ticker-time">15m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g2">TW</div><div class="ticker-content"><span class="ticker-who">Tanya W.</span><span class="ticker-what">whispered about <strong>Fly Barre · Sculpt</strong></span></div><span class="ticker-time">18m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g3">CJ</div><div class="ticker-content"><span class="ticker-who">Chris J.</span><span class="ticker-what">whispered about <strong>Title Boxing · Power Hour</strong></span></div><span class="ticker-time">22m ago</span></div>  
    <!-- DUPLICATE FOR SEAMLESS LOOP -->  
    <div class="ticker-item"><div class="ticker-avatar g1">JT</div><div class="ticker-content"><span class="ticker-who">Jasmine T.</span><span class="ticker-what">whispered about <strong>Sweat ATL · Rhythm Ride</strong></span></div><span class="ticker-time">2m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g2">MK</div><div class="ticker-content"><span class="ticker-who">Marcus K.</span><span class="ticker-what">whispered about <strong>Solidcore · [Full Body]</strong></span></div><span class="ticker-time">4m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g3">AL</div><div class="ticker-content"><span class="ticker-who">Aisha L.</span><span class="ticker-what">whispered about <strong>Barry's ATL · Arms & Abs</strong></span></div><span class="ticker-time">7m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g4">DP</div><div class="ticker-content"><span class="ticker-who">Devon P.</span><span class="ticker-what">whispered about <strong>Club Pilates · Reformer Flow</strong></span></div><span class="ticker-time">11m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g1">NR</div><div class="ticker-content"><span class="ticker-who">Nina R.</span><span class="ticker-what">whispered about <strong>Orange Theory · 2G</strong></span></div><span class="ticker-time">15m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g2">TW</div><div class="ticker-content"><span class="ticker-who">Tanya W.</span><span class="ticker-what">whispered about <strong>Fly Barre · Sculpt</strong></span></div><span class="ticker-time">18m ago</span></div>  
    <div class="ticker-item"><div class="ticker-avatar g3">CJ</div><div class="ticker-content"><span class="ticker-who">Chris J.</span><span class="ticker-what">whispered about <strong>Title Boxing · Power Hour</strong></span></div><span class="ticker-time">22m ago</span></div>  
  </div>  
</div>  
  
<!-- STATS -->  
  
<div class="stats" id="statsBar">  
  <div class="stat"><div class="stat-val" data-target="2847">0</div><div class="stat-lbl">Waitlist members</div></div>  
  <div class="stat"><div class="stat-val" data-target="62">0</div><div class="stat-lbl">ATL Studios Mapped</div></div>  
  <div class="stat"><div class="stat-val" data-target="1240" data-suffix="+">0</div><div class="stat-lbl">Beta Reviews</div></div>  
  <div class="stat"><div class="stat-val" data-target="6">0</div><div class="stat-lbl">Rating Dimensions</div></div>  
</div>  
  
<!-- PROBLEM -->  
  
<section class="sec problem reveal">  
  <div class="problem-grid">  
    <div>  
      <div class="sec-tag">The Problem</div>  
      <h2 class="sec-h">"You have to try<br>this studio" is <i>not</i> a <span class="pink">recommendation.</span></h2>  
      <p class="sec-p" style="margin-top:24px">Studio-level reviews are useless. Your friend's experience was curated to a specific instructor at a specific time slot — she just forgot to mention that part. You walked in blind to a different class and paid the exact same $35. <strong style="color:var(--t1)">We're turning insider knowledge into everyone's advantage.</strong></p>  
    </div>  
    <div class="imessage" id="imessage">  
      <div class="imessage-header">  
        <div class="name">Group Chat: Gym Girlies 🏋️‍♀️</div>  
        <div class="status">4 members</div>  
      </div>  
      <div class="msg in" data-delay="500">omg you HAVE to try this studio on Peachtree. literally life-changing 🔥🔥🔥</div>  
      <div class="typing" data-delay="1800" data-typing-for="1200"></div>  
      <div class="msg out" data-delay="3200">ok but which class?? which instructor?? what time??</div>  
      <div class="typing" data-delay="4200" data-typing-for="1500"></div>  
      <div class="msg in" data-delay="5900">idk lol I just go to whoever is on the schedule 😂</div>  
      <div class="typing" data-delay="7000" data-typing-for="800"></div>  
      <div class="msg in" data-delay="8000">just go!! you'll love it trust me</div>  
      <div class="msg-result" data-delay="9200">  
        <p>You went. It was "fine." 🙃</p>  
        <p class="sub">Wrong class. Wrong instructor. Wrong vibe.</p>  
        <p class="price">— $35</p>  
      </div>  
    </div>  
  </div>  
</section>  
  
<!-- REVIEWS -->  
  
<section class="sec showcase" id="reviews">  
  <div class="showcase-head">  
    <div>  
      <div class="sec-tag">The Product</div>  
      <h2 class="sec-h">Not stars. <i>Dimensions.</i></h2>  
      <p class="sec-p">Every ClassWhisper review rates across 6 proprietary dimensions. Because "5 stars" never told anyone about the playlist.</p>  
    </div>  
  </div>  
  <div class="showcase-scroll stagger" id="reviewGrid">  
    <!-- FEATURED CARD -->  
    <div class="rcard hero-card">  
      <div class="rcard-top">  
        <div>  
          <div class="rcard-studio">SWEAT ATL</div>  
          <div class="rcard-class">Rhythm Ride · <span class="ins">Coach Dani</span></div>  
          <div class="rcard-time">Tue/Thu 6:15 AM · 45 min · Buckhead</div>  
        </div>  
        <span class="rcard-badge top">🔥 Top Whisper</span>  
      </div>  
      <div class="rcard-tags">  
        <span class="rcard-tag">🌑 Dark Room</span>  
        <span class="rcard-tag">🎵 Elite Playlist</span>  
        <span class="rcard-tag">⚡ High Intensity</span>  
        <span class="rcard-tag">💃 Rhythm-Based</span>  
      </div>  
      <div class="rcard-dims">  
        <div class="rdim"><span class="rdim-lbl">Instructor</span><div class="rdim-track"><div class="rdim-fill c1" data-w="96"></div></div><span class="rdim-val">9.6</span></div>  
        <div class="rdim"><span class="rdim-lbl">Playlist</span><div class="rdim-track"><div class="rdim-fill c2" data-w="100"></div></div><span class="rdim-val">10</span></div>  
        <div class="rdim"><span class="rdim-lbl">Lighting</span><div class="rdim-track"><div class="rdim-fill c3" data-w="92"></div></div><span class="rdim-val">9.2</span></div>  
        <div class="rdim"><span class="rdim-lbl">Difficulty</span><div class="rdim-track"><div class="rdim-fill c4" data-w="88"></div></div><span class="rdim-val">8.8</span></div>  
        <div class="rdim"><span class="rdim-lbl">Structure</span><div class="rdim-track"><div class="rdim-fill c1" data-w="94"></div></div><span class="rdim-val">9.4</span></div>  
        <div class="rdim"><span class="rdim-lbl">"It" Factor</span><div class="rdim-track"><div class="rdim-fill c2" data-w="98"></div></div><span class="rdim-val">9.8</span></div>  
      </div>  
      <div class="rcard-quote">Coach Dani had us riding like our Peloton PRs were on a jumbotron. The Beyoncé-to-house transition at minute 28 should be federally protected. I rearranged my entire Tuesday for this class.</div>  
      <div class="rcard-author">  
        <div class="rcard-av v1">JT</div>  
        <div><div class="rcard-aname">Jasmine T.</div><div class="rcard-ameta">42 reviews · Cycling devotee · Buckhead</div></div>  
      </div>  
      <div class="rcard-it">  
        <span class="rcard-it-icon">✨</span>  
        <div><div class="rcard-it-label">"Schedule-Rearranging" Class</div><div class="rcard-it-sub">87% of reviewers would change their routine for this class</div></div>  
      </div>  
    </div>  
  
```  
<!-- CARD 2 -->  
<div class="rcard">  
  <div class="rcard-top">  
    <div>  
      <div class="rcard-studio">SOLIDCORE</div>  
      <div class="rcard-class">[Full Body] · <span class="ins">Coach Bri</span></div>  
      <div class="rcard-time">Thu 5:30 PM · 50 min · Midtown</div>  
    </div>  
    <span class="rcard-badge brutal">💀 Brutal</span>  
  </div>  
  <div class="rcard-tags">  
    <span class="rcard-tag">💡 Dim Lighting</span>  
    <span class="rcard-tag">🎤 Motivational AF</span>  
    <span class="rcard-tag">🔥 Soul-Crushing</span>  
  </div>  
  <div class="rcard-dims">  
    <div class="rdim"><span class="rdim-lbl">Instructor</span><div class="rdim-track"><div class="rdim-fill c1" data-w="93"></div></div><span class="rdim-val">9.3</span></div>  
    <div class="rdim"><span class="rdim-lbl">Difficulty</span><div class="rdim-track"><div class="rdim-fill c2" data-w="100"></div></div><span class="rdim-val">10</span></div>  
    <div class="rdim"><span class="rdim-lbl">"It" Factor</span><div class="rdim-track"><div class="rdim-fill c3" data-w="91"></div></div><span class="rdim-val">9.1</span></div>  
  </div>  
  <div class="rcard-quote">I shook for 45 minutes straight. Bri whispered "you're almost there" and I genuinely teared up. 10/10 would tremble again.</div>  
  <div class="rcard-author">  
    <div class="rcard-av v2">MK</div>  
    <div><div class="rcard-aname">Marcus K.</div><div class="rcard-ameta">28 reviews · Pilates convert</div></div>  
  </div>  
</div>  
  
<!-- CARD 3 -->  
<div class="rcard">  
  <div class="rcard-top">  
    <div>  
      <div class="rcard-studio">BARRY'S ATL</div>  
      <div class="rcard-class">Arms & Abs · <span class="ins">Coach Terrance</span></div>  
      <div class="rcard-time">Mon/Wed/Fri 7:00 AM · Buckhead</div>  
    </div>  
    <span class="rcard-badge hype">⚡ Crowd Fav</span>  
  </div>  
  <div class="rcard-tags">  
    <span class="rcard-tag">🔴 Red Room</span>  
    <span class="rcard-tag">🏃 Tread Heavy</span>  
    <span class="rcard-tag">📣 Hype Machine</span>  
  </div>  
  <div class="rcard-dims">  
    <div class="rdim"><span class="rdim-lbl">Instructor</span><div class="rdim-track"><div class="rdim-fill c1" data-w="97"></div></div><span class="rdim-val">9.7</span></div>  
    <div class="rdim"><span class="rdim-lbl">Playlist</span><div class="rdim-track"><div class="rdim-fill c2" data-w="91"></div></div><span class="rdim-val">9.1</span></div>  
    <div class="rdim"><span class="rdim-lbl">"It" Factor</span><div class="rdim-track"><div class="rdim-fill c3" data-w="95"></div></div><span class="rdim-val">9.5</span></div>  
  </div>  
  <div class="rcard-quote">Terrance called me out by name on the tread. I've never run faster in my life. This man is a menace in the best way possible.</div>  
  <div class="rcard-author">  
    <div class="rcard-av v3">AL</div>  
    <div><div class="rcard-aname">Aisha L.</div><div class="rcard-ameta">56 reviews · Barry's regular</div></div>  
  </div>  
</div>  
```  
  
  </div>  
</section>  
  
<!-- DIMENSIONS -->  
  
<section class="sec dims" id="system">  
  <div style="text-align:center;max-width:1400px;margin:0 auto">  
    <div class="sec-tag" style="justify-content:center"><span></span>Our Rating System</div>  
    <h2 class="sec-h" style="margin:0 auto 16px;text-align:center;max-width:700px">Six dimensions. <i>Zero guessing.</i></h2>  
    <p class="sec-p" style="margin:0 auto;text-align:center">We killed the 5-star rating. Every ClassWhisper review rates on the 6 things that actually determine whether you rebook.</p>  
  </div>  
  <div class="dims-grid stagger" id="dimGrid">  
    <div class="dcard"><div class="dcard-num">01</div><h4>🎤 Instructor Energy</h4><p>Coaching style, hype level, form cues, personal connection. Are they a drill sergeant, a therapist, or a DJ who happens to teach?</p></div>  
    <div class="dcard"><div class="dcard-num">02</div><h4>🎵 Playlist & Sound</h4><p>Genre, transitions, volume, bass. The difference between "worked out" and "had a spiritual experience" is always the playlist.</p></div>  
    <div class="dcard"><div class="dcard-num">03</div><h4>💡 Lighting & Atmosphere</h4><p>Dark room with candles? Neon club energy? Bright and clinical? The room sets the mood before a single rep drops.</p></div>  
    <div class="dcard"><div class="dcard-num">04</div><h4>💀 Difficulty Level</h4><p>From "active recovery" to "calling out of work tomorrow." Calibrated by real humans so you know exactly what you're walking into.</p></div>  
    <div class="dcard"><div class="dcard-num">05</div><h4>⚡ Class Structure</h4><p>Warm-up quality, peak timing, cool-down, pacing. Does 45 minutes fly by or does every second feel like a hostage situation?</p></div>  
    <div class="dcard"><div class="dcard-num">06</div><h4>✨ The "It" Factor</h4><p>The intangible. Would you rearrange your whole schedule? That feeling when you walk out and immediately text 4 people about it.</p></div>  
  </div>  
</section>  
  
<!-- HOW IT WORKS -->  
  
<section class="sec how" id="how">  
  <div style="text-align:center;max-width:1400px;margin:0 auto">  
    <div class="sec-tag" style="justify-content:center">How It Works</div>  
    <h2 class="sec-h" style="margin:0 auto 16px;text-align:center">From <i>guessing</i> to <span class="pink">knowing.</span></h2>  
  </div>  
  <div class="how-flow stagger" id="howSteps">  
    <div class="how-step"><div class="how-n">01</div><h3>Find Your Studio</h3><p>Browse every studio in ATL. Filter by type, neighborhood, price, and vibe.</p></div>  
    <div class="how-step"><div class="how-n">02</div><h3>Read the Whispers</h3><p>Real reviews from real people. Filter by instructor, time, and all 6 dimensions.</p></div>  
    <div class="how-step"><div class="how-n">03</div><h3>Match Your Vibe</h3><p>Dark room + bass? Bright + motivational? Our algorithm learns what makes you rebook.</p></div>  
    <div class="how-step"><div class="how-n">04</div><h3>Leave a Whisper</h3><p>Share your experience. The more we whisper, the better we all sweat.</p></div>  
  </div>  
</section>  
  
<!-- BUZZ / SOCIAL PROOF -->  
  
<section class="sec buzz reveal">  
  <div style="text-align:center">  
    <div class="sec-tag" style="justify-content:center">Early Buzz</div>  
    <h2 class="sec-h" style="margin:0 auto 16px;text-align:center">They're already <i>talking.</i></h2>  
  </div>  
  <div class="buzz-grid stagger" id="buzzGrid">  
    <div class="buzz-card">  
      <div class="buzz-card-top"><div class="buzz-card-av" style="background:var(--acid);color:#000">SK</div><div><div class="buzz-card-name">Sarah K.</div><div class="buzz-card-handle">Buckhead · 31 reviews</div></div></div>  
      <p>I've been WAITING for something like this. I literally keep a Notes app list of which instructors to take at which studios. <strong>ClassWhisper is that list but for everyone.</strong></p>  
      <div class="buzz-card-date">Beta tester since Jan 2026</div>  
    </div>  
    <div class="buzz-card">  
      <div class="buzz-card-top"><div class="buzz-card-av" style="background:var(--pink);color:#fff">DR</div><div><div class="buzz-card-name">David R.</div><div class="buzz-card-handle">Midtown · 18 reviews</div></div></div>  
      <p>Moved to ATL 6 months ago and had zero idea where to go. <strong>Found my entire fitness routine through ClassWhisper beta.</strong> Coach Terrance at Barry's? Life-changing rec.</p>  
      <div class="buzz-card-date">Beta tester since Feb 2026</div>  
    </div>  
    <div class="buzz-card">  
      <div class="buzz-card-top"><div class="buzz-card-av" style="background:var(--blue);color:#000">MP</div><div><div class="buzz-card-name">Maya P.</div><div class="buzz-card-handle">Virginia-Highland · 44 reviews</div></div></div>  
      <p>The fact that I can filter by PLAYLIST QUALITY??? Finally someone understands that <strong>the music makes or breaks the class.</strong> This app is for people who get it.</p>  
      <div class="buzz-card-date">Beta tester since Dec 2025</div>  
    </div>  
  </div>  
</section>  
  
<!-- MARKET -->  
  
<section class="sec market" id="market">  
  <div class="market-layout">  
    <div>  
      <div class="sec-tag">The Opportunity</div>  
      <h2 class="sec-h">$36B market.<br>Zero class-level<br><i>intelligence.</i></h2>  
      <p class="sec-p" style="margin-top:24px">Boutique fitness members spend $150-300/mo on classes. Discovery still runs on group chats and Instagram stories. ClassWhisper builds the class-level review layer — the missing infrastructure of the entire fitness economy.</p>  
    </div>  
    <div class="market-grid stagger" id="marketGrid">  
      <div class="mcard"><div class="mcard-val c1">$36B</div><div class="mcard-lbl">U.S. boutique fitness market (2026)</div></div>  
      <div class="mcard"><div class="mcard-val c2">72%</div><div class="mcard-lbl">choose class based on word of mouth</div></div>  
      <div class="mcard"><div class="mcard-val c3">$200</div><div class="mcard-lbl">avg monthly spend per member</div></div>  
      <div class="mcard"><div class="mcard-val c4">0</div><div class="mcard-lbl">platforms reviewing at class + instructor level</div></div>  
    </div>  
  </div>  
</section>  
  
<!-- EXPANSION -->  
  
<section class="sec expansion reveal">  
  <div class="sec-tag" style="justify-content:center">Expansion Roadmap</div>  
  <h2 class="sec-h" style="margin:0 auto 12px;text-align:center;max-width:700px">Born in Atlanta. <i>Built for everywhere.</i></h2>  
  <p class="sec-p" style="margin:0 auto;text-align:center">Density-first. Each city launches only when every studio is mapped and seeded with founding reviewers.</p>  
  <div class="cities">  
    <span class="city now">🍑 Atlanta</span>  
    <span class="city next">Miami</span>  
    <span class="city next">Nashville</span>  
    <span class="city next">Austin</span>  
    <span class="city next">Charlotte</span>  
    <span class="city later">New York</span>  
    <span class="city later">Los Angeles</span>  
    <span class="city later">Chicago</span>  
    <span class="city later">Dallas</span>  
    <span class="city later">Denver</span>  
    <span class="city later">San Francisco</span>  
    <span class="city later">D.C.</span>  
  </div>  
  <p class="exp-timeline"><span>Q3 2026</span> Atlanta → <span>Q1 2027</span> Southeast → <span>2028</span> Top 25 Markets</p>  
</section>  
  
<!-- FOUNDER -->  
  
<section class="sec founder reveal">  
  <div class="founder-inner">  
    <div class="sec-tag" style="justify-content:center">The Origin Story</div>  
    <div class="founder-mark">"</div>  
    <p class="founder-text">A friend raved about a studio — said it changed her whole routine. What she didn't mention was that her experience was built around one specific instructor, one specific time slot, one specific vibe. I walked in blind, took a completely different class, and paid the exact same $35. It was… fine. And that word haunted me. <strong><span class="highlight">We're all paying premium prices for an experience that's a total coin flip</span></strong> unless you know the right person to ask. I realized we walk into workouts completely blind — but we don't have to. Every studio has a class that will change your life and a class that will waste your morning. The only difference is information. So I built the place where that information lives.</p>  
    <div class="founder-who">Coral</div>  
    <div class="founder-title">Founder & CEO · ClassWhisper · Atlanta, GA</div>  
  </div>  
</section>  
  
<!-- CTA -->  
  
<section class="sec cta" id="waitlist">  
  <div class="cta-orb"></div>  
  <div class="cta-orb2"></div>  
  <div class="cta-inner">  
    <div class="sec-tag">Join the Inner Circle</div>  
    <h2 class="sec-h">Stop guessing.<br><i>Start whispering.</i></h2>  
    <p class="sec-p">ATL founding members get lifetime perks, early access, and the power to shape the platform from day one. This isn't a newsletter — it's an invitation.</p>  
    <div class="cta-form">  
      <input type="email" class="cta-input" placeholder="your@email.com">  
      <button class="cta-btn">Request Access →</button>  
    </div>  
    <p class="cta-note">🤫 <span>2,847 people</span> are already whispering. Invite-only launch.</p>  
    <div class="cta-badges">  
      <div class="cta-badge"><span>🔒</span> No spam, ever</div>  
      <div class="cta-badge"><span>⚡</span> Founding member perks</div>  
      <div class="cta-badge"><span>🤫</span> Invite-only community</div>  
    </div>  
  </div>  
</section>  
  
<!-- FOOTER -->  
  
<footer>  
  <div class="ft-inner">  
    <div class="ft-top">  
      <div>  
        <a href="#" class="logo" style="text-decoration:none"><span class="logo-mark">🤫</span><span class="logo-word">ClassWhisper</span></a>  
        <p class="ft-desc">The insider review platform for studio fitness. Rate what matters — instructor, playlist, lighting, difficulty, structure, and the "it" factor. Born in Atlanta.</p>  
      </div>  
      <div class="ft-col"><h6>Platform</h6><a href="#">How It Works</a><a href="#">Rating System</a><a href="#">Browse Studios</a><a href="#">Top Whispers</a></div>  
      <div class="ft-col"><h6>For Business</h6><a href="#">For Studios</a><a href="#">For Instructors</a><a href="#">Partnerships</a><a href="#">Advertise</a></div>  
      <div class="ft-col"><h6>Company</h6><a href="#">About</a><a href="#">Blog</a><a href="#">Careers</a><a href="#">Press</a></div>  
      <div class="ft-col"><h6>Legal</h6><a href="#">Privacy</a><a href="#">Terms</a><a href="#">Guidelines</a><a href="#">Cookies</a></div>  
    </div>  
    <div class="ft-bottom">  
      <span class="ft-copy">&copy; 2026 ClassWhisper, Inc. All rights reserved.</span>  
      <div class="ft-socials"><a href="#">Instagram</a><a href="#">TikTok</a><a href="#">X</a><a href="#">LinkedIn</a></div>  
    </div>  
  </div>  
</footer>  
  
<script>  
// ═══ LOADER ═══  
setTimeout(()=>document.getElementById('loader').classList.add('done'),2400);  
  
// ═══ PARTICLES ═══  
const canvas=document.getElementById('particleCanvas'),ctx=canvas.getContext('2d');  
let W,H,mouse={x:W/2,y:H/2},particles=[];  
function resize(){W=canvas.width=innerWidth;H=canvas.height=innerHeight}  
resize();addEventListener('resize',resize);  
document.addEventListener('mousemove',e=>{mouse.x=e.clientX;mouse.y=e.clientY});  
  
class Particle{  
  constructor(){this.reset()}  
  reset(){this.x=Math.random()*W;this.y=Math.random()*H;this.r=Math.random()*1.5+.5;this.vx=(Math.random()-.5)*.3;this.vy=(Math.random()-.5)*.3;this.opacity=Math.random()*.3+.05;this.life=Math.random()*200+100}  
  update(){  
    const dx=mouse.x-this.x,dy=mouse.y-this.y,dist=Math.sqrt(dx*dx+dy*dy);  
    if(dist<200){this.vx+=dx/dist*.02;this.vy+=dy/dist*.02}  
    this.x+=this.vx;this.y+=this.vy;  
    this.vx*=.99;this.vy*=.99;  
    this.life--;  
    if(this.life<=0||this.x<-50||this.x>W+50||this.y<-50||this.y>H+50)this.reset();  
  }  
  draw(){  
    ctx.beginPath();  
    ctx.arc(this.x,this.y,this.r,0,Math.PI*2);  
    ctx.fillStyle=`rgba(212,255,0,${this.opacity})`;  
    ctx.fill();  
  }  
}  
for(let i=0;i<80;i++)particles.push(new Particle());  
function animateParticles(){  
  ctx.clearRect(0,0,W,H);  
  particles.forEach(p=>{p.update();p.draw()});  
  // Draw connections  
  for(let i=0;i<particles.length;i++){  
    for(let j=i+1;j<particles.length;j++){  
      const dx=particles[i].x-particles[j].x,dy=particles[i].y-particles[j].y,dist=Math.sqrt(dx*dx+dy*dy);  
      if(dist<120){  
        ctx.beginPath();  
        ctx.moveTo(particles[i].x,particles[i].y);  
        ctx.lineTo(particles[j].x,particles[j].y);  
        ctx.strokeStyle=`rgba(212,255,0,${.04*(1-dist/120)})`;  
        ctx.lineWidth=.5;  
        ctx.stroke();  
      }  
    }  
  }  
  requestAnimationFrame(animateParticles);  
}  
animateParticles();  
  
// ═══ SCROLL REVEALS ═══  
const revealEls=document.querySelectorAll('.reveal,.stagger');  
const rObs=new IntersectionObserver(entries=>{  
  entries.forEach(e=>{if(e.isIntersecting){e.target.classList.add('vis');rObs.unobserve(e.target)}});  
},{threshold:.12});  
revealEls.forEach(el=>rObs.observe(el));  
  
// ═══ COUNTER ═══  
const cObs=new IntersectionObserver(entries=>{  
  entries.forEach(entry=>{  
    if(entry.isIntersecting){  
      entry.target.querySelectorAll('.stat-val').forEach(el=>{  
        const target=+el.dataset.target,suffix=el.dataset.suffix||'',dur=2000,start=performance.now();  
        (function tick(now){  
          const p=Math.min((now-start)/dur,1),ease=1-Math.pow(1-p,4);  
          el.textContent=Math.floor(ease*target).toLocaleString()+suffix;  
          if(p<1)requestAnimationFrame(tick);  
        })(start);  
      });  
      cObs.unobserve(entry.target);  
    }  
  });  
},{threshold:.3});  
cObs.observe(document.getElementById('statsBar'));  
  
// ═══ ANIMATED IMESSAGE ═══  
const imsg=document.getElementById('imessage');  
const msgObs=new IntersectionObserver(entries=>{  
  entries.forEach(entry=>{  
    if(entry.isIntersecting){  
      const items=imsg.querySelectorAll('.msg,.typing,.msg-result');  
      items.forEach(el=>{  
        const delay=+el.dataset.delay||0;  
        if(el.classList.contains('typing')){  
          const typingDur=+el.dataset.typingFor||1000;  
          setTimeout(()=>el.classList.add('show'),delay);  
          setTimeout(()=>el.classList.add('hide'),delay+typingDur);  
        }else{  
          setTimeout(()=>el.classList.add('show'),delay);  
        }  
      });  
      msgObs.unobserve(entry.target);  
    }  
  });  
},{threshold:.3});  
msgObs.observe(imsg);  
  
// ═══ ANIMATED BARS ═══  
const barObs=new IntersectionObserver(entries=>{  
  entries.forEach(entry=>{  
    if(entry.isIntersecting){  
      entry.target.querySelectorAll('.rdim-fill').forEach(bar=>{  
        const w=bar.dataset.w;  
        bar.style.width='0%';  
        setTimeout(()=>{bar.style.width=w+'%'},400);  
      });  
      barObs.unobserve(entry.target);  
    }  
  });  
},{threshold:.15});  
barObs.observe(document.getElementById('reviewGrid'));  
</script>  
  
</body>  
</html>  
