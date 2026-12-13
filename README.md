<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>地球吸能賽車：守護任務</title>
<style>
  :root{
    --ink:#10243d;--green:#16a95d;--blue:#147dcc;--danger:#e84d4b;
    --gold:#ffd84f;--panel:rgba(255,255,255,.94);
  }
  *{box-sizing:border-box}
  html,body{margin:0;height:100%;overflow:hidden;background:#70d8fa;font-family:"Microsoft JhengHei",system-ui,sans-serif;color:var(--ink)}
  body{touch-action:none;user-select:none}
  #gameWrap{position:relative;width:min(100vw,820px);height:100vh;margin:auto;overflow:hidden;background:#70d8fa;box-shadow:0 0 45px rgba(0,30,75,.35)}
  canvas{display:block;width:100%;height:100%}

  #hud{
    position:absolute;z-index:5;top:max(9px,env(safe-area-inset-top));left:9px;right:9px;
    display:flex;justify-content:space-between;gap:6px;pointer-events:none
  }
  .stat{
    min-width:88px;padding:6px 8px;border:2px solid rgba(255,255,255,.92);border-radius:15px;
    background:var(--panel);box-shadow:0 3px 0 rgba(10,43,75,.15);font-size:11px;font-weight:900;text-align:center
  }
  .stat strong{display:block;font-size:18px;line-height:1.1}
  #shieldState{display:flex;justify-content:center;gap:3px;margin-top:3px;font-size:17px;line-height:19px}
  .shield.off{filter:grayscale(1);opacity:.28}
  #mission{
    position:absolute;z-index:5;top:88px;left:50%;width:min(calc(100% - 22px),620px);padding:8px 14px;
    transform:translateX(-50%);border:2px solid rgba(255,255,255,.4);border-radius:999px;
    background:rgba(7,35,67,.79);color:#fff;font-size:13px;font-weight:900;text-align:center;pointer-events:none
  }
  #feedback{
    position:absolute;z-index:8;top:142px;left:50%;padding:10px 18px;transform:translate(-50%,-12px) scale(.8);
    border-radius:18px;background:rgba(255,255,255,.96);box-shadow:0 7px 18px rgba(0,25,55,.25);
    color:#147644;font-size:clamp(21px,6vw,31px);font-weight:1000;white-space:nowrap;opacity:0;pointer-events:none;
    transition:opacity .12s,transform .12s
  }
  #feedback.show{opacity:1;transform:translate(-50%,0) scale(1)}
  #feedback.bad{color:#c33438;background:#fff1ef}

  #quiz{
    position:absolute;z-index:7;left:50%;bottom:95px;width:min(calc(100% - 24px),530px);padding:11px;
    transform:translateX(-50%);border:3px solid #fff;border-radius:18px;background:rgba(255,255,255,.97);
    box-shadow:0 8px 25px rgba(0,25,55,.28);text-align:center
  }
  #quizTitle{color:#743cc0;font-size:14px;font-weight:1000}
  #quizQuestion{margin:5px 0 9px;font-size:16px;font-weight:1000}
  #answers{display:flex;gap:7px}
  .answer{flex:1;min-height:39px;border:0;border-radius:11px;background:linear-gradient(135deg,#247fc8,#5a4bc7);color:#fff;font-size:14px;font-weight:1000;cursor:pointer}
  .answer:active{transform:scale(.97)}
  .hidden{display:none!important}

  #controls{
    position:absolute;z-index:10;bottom:max(15px,env(safe-area-inset-bottom));left:17px;right:17px;
    display:flex;justify-content:space-between
  }
  .controlBtn{
    width:78px;height:64px;border:3px solid rgba(255,255,255,.88);border-radius:22px;
    background:linear-gradient(145deg,rgba(29,98,149,.87),rgba(7,29,65,.84));color:#fff;
    box-shadow:0 5px 0 rgba(0,0,0,.2);font-size:30px;font-weight:1000;cursor:pointer;-webkit-tap-highlight-color:transparent
