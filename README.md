## Summary
# AI-Powered Marine Equipment Manual Assistant

Building AI course project

## Summary

This project aims to develop an AI-powered system for searching and understanding marine equipment operation manuals. Using the FURUNO GP-170 GNSS Navigator as an example, the system combines document processing, Optical Character Recognition (OCR), machine translation, and Natural Language Processing (NLP) to help ship officers and marine engineers quickly find operating procedures, alarm descriptions, and troubleshooting information.

The system provides Traditional Chinese summaries of English technical manuals, reducing language barriers and improving information accessibility, equipment management efficiency, and operational safety.


## 摘要

# AI 航海設備操作手冊智慧查詢系統

Building AI course project

## 摘要

本專案旨在利用人工智慧技術，建立航海設備操作手冊的智慧查詢與繁體中文導覽系統。以 FURUNO GP-170 衛星導航儀為例，透過文件解析、OCR 文字辨識、機器翻譯及自然語言處理，協助船員與輪機工程師快速查找設備操作程序、警報說明及故障排除資訊，減少閱讀英文技術手冊的困難，提高船舶設備管理效率與操作安全性。

## 背景

船舶導航設備的操作手冊通常以英文編寫，
內容龐大且包含大量專業術語。

本專案希望透過 AI 技術，改善查詢效率，
並提供繁體中文操作重點。

## AI 技術

1. OCR 光學文字辨識
2. 自然語言處理（NLP）
3. AI 機器翻譯
4. 文件搜尋與重點摘要

## 使用方式

使用者選擇設備型號與操作章節，
系統提供繁體中文重點說明。

## 限制

AI 翻譯可能產生錯誤，
重要操作仍應以原廠英文手冊為準。

## 未來發展

擴充支援更多船舶導航與輪機設備，
建立完整的 AI 航海技術資料查詢平台。

# -
翻譯採用免費線上翻譯服務,品質為機器翻譯等級,專業術語建議交叉比對原廠術語或人工複核。掃描版(圖片)頁面會自動以 OCR 辨識文字後再翻譯,辨識品質視掃描解析度而定,標有 [OCR] 的頁面建議人工核對原文。首次使用 OCR 需下載辨識引擎,速度取決於頁數與網路狀況。
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GP-170 Operator's Manual — 中文操作導覽</title>
<style>
  :root{
    --navy-950:#0a1628;
    --navy-900:#0f2036;
    --navy-800:#15304f;
    --navy-700:#1c3f66;
    --navy-600:#2a5789;
    --cyan-400:#4fd1c5;
    --cyan-300:#7fe3d8;
    --amber-400:#f0a848;
    --paper:#f6f3ea;
    --ink:#1b2430;
    --ink-soft:#5b6b7d;
    --line:#e4ddc9;
    --mono: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  }
  *{box-sizing:border-box;}
  html,body{height:100%;}
  body{
    margin:0;
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI","PingFang TC","Noto Sans TC","Microsoft JhengHei",sans-serif;
    background:var(--paper);
    color:var(--ink);
    display:flex;
    height:100vh;
    overflow:hidden;
  }

  /* ---------- Sidebar ---------- */
  #sidebar{
    width:328px;
    min-width:328px;
    background:linear-gradient(180deg,var(--navy-950),var(--navy-900) 60%,var(--navy-800));
    color:#dce8ee;
    display:flex;
    flex-direction:column;
    height:100%;
    position:relative;
    z-index:5;
    transition:margin-left .28s ease;
  }
  #sidebar.collapsed{margin-left:-328px;}

  #brand{
    padding:20px 20px 16px 20px;
    border-bottom:1px solid rgba(255,255,255,.08);
    flex-shrink:0;
  }
  #brand .model{
    font-family:var(--mono);
    letter-spacing:.14em;
    color:var(--cyan-300);
    font-size:11px;
    text-transform:uppercase;
    margin-bottom:4px;
  }
  #brand h1{
    margin:0;
    font-size:19px;
    font-weight:700;
    line-height:1.3;
    color:#fff;
  }
  #brand .sub{
    margin-top:6px;
    font-size:12.5px;
    color:#8fa8bd;
  }

  #search-box{
    margin:14px 16px 6px 16px;
    position:relative;
    flex-shrink:0;
  }
  #search-box input{
    width:100%;
    padding:9px 12px 9px 32px;
    border-radius:8px;
    border:1px solid rgba(255,255,255,.14);
    background:rgba(255,255,255,.06);
    color:#eaf2f6;
    font-size:13px;
    outline:none;
  }
  #search-box input::placeholder{color:#7f93a5;}
  #search-box input:focus{border-color:var(--cyan-400);background:rgba(255,255,255,.09);}
  #search-box::before{
    content:"⌕";
    position:absolute;
    left:11px; top:50%; transform:translateY(-50%);
    color:#7f93a5;
    font-size:14px;
  }

  #toc{
    flex:1;
    overflow-y:auto;
    padding:8px 8px 24px 8px;
  }
  #toc::-webkit-scrollbar{width:7px;}
  #toc::-webkit-scrollbar-thumb{background:rgba(255,255,255,.15);border-radius:4px;}

  .chapter{margin-bottom:2px;}
  .chapter-head{
    display:flex;
    align-items:center;
    gap:10px;
    padding:9px 10px;
    border-radius:7px;
    cursor:pointer;
    user-select:none;
  }
  .chapter-head:hover{background:rgba(255,255,255,.06);}
  .chapter-head .num{
    font-family:var(--mono);
    font-size:11px;
    color:var(--navy-950);
    background:var(--cyan-300);
    width:22px;height:22px;
    border-radius:5px;
    display:flex;align-items:center;justify-content:center;
    flex-shrink:0;
    font-weight:700;
  }
  .chapter.is-appx .chapter-head .num{
    background:var(--amber-400);
    font-size:9px;
  }
  .chapter-head .titles{flex:1; min-width:0;}
  .chapter-head .cn{
    font-size:14px;
    font-weight:600;
    color:#f1f6f8;
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
  }
  .chapter-head .en{
    font-family:var(--mono);
    font-size:9.5px;
    letter-spacing:.04em;
    color:#7f93a5;
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
  }
  .chapter-head .caret{
    color:#7f93a5;
    font-size:10px;
    transition:transform .18s ease;
    flex-shrink:0;
  }
  .chapter.open .chapter-head .caret{transform:rotate(90deg);}

  .section-list{
    list-style:none;
    margin:0; padding:2px 0 8px 0;
    max-height:0;
    overflow:hidden;
    transition:max-height .25s ease;
  }
  .chapter.open .section-list{max-height:900px;}

  .section-item{
    display:flex;
    align-items:baseline;
    gap:8px;
    padding:7px 10px 7px 40px;
    border-radius:6px;
    cursor:pointer;
    font-size:13px;
    color:#c3d2dd;
    line-height:1.4;
  }
  .section-item:hover{background:rgba(255,255,255,.05); color:#fff;}
  .section-item.active{
    background:rgba(79,209,197,.16);
    color:#fff;
    box-shadow: inset 3px 0 0 var(--cyan-400);
  }
  .section-item .sid{
    font-family:var(--mono);
    font-size:10.5px;
    color:var(--cyan-300);
    flex-shrink:0;
  }

  #sidebar-foot{
    padding:12px 18px 16px 18px;
    border-top:1px solid rgba(255,255,255,.08);
    font-size:10.5px;
    color:#6c8296;
    flex-shrink:0;
    line-height:1.6;
  }

  /* ---------- Main ---------- */
  #main{
    flex:1;
    display:flex;
    flex-direction:column;
    height:100%;
    min-width:0;
  }
  #topbar{
    height:56px;
    flex-shrink:0;
    display:flex;
    align-items:center;
    gap:14px;
    padding:0 22px;
    border-bottom:1px solid var(--line);
    background:#fffdf7;
  }
  #toggle-btn{
    width:34px;height:34px;
    border-radius:8px;
    border:1px solid var(--line);
    background:#fff;
    cursor:pointer;
    display:flex;align-items:center;justify-content:center;
    color:var(--navy-800);
    font-size:15px;
    flex-shrink:0;
  }
  #toggle-btn:hover{background:var(--paper);}
  #crumb{
    font-size:13px;
    color:var(--ink-soft);
    overflow:hidden;
    white-space:nowrap;
    text-overflow:ellipsis;
  }
  #crumb b{color:var(--ink); font-weight:600;}
  #topbar .lang-badge{
    margin-left:auto;
    font-family:var(--mono);
    font-size:10.5px;
    letter-spacing:.08em;
    color:var(--navy-700);
    background:var(--paper);
    border:1px solid var(--line);
    padding:4px 9px;
    border-radius:20px;
    flex-shrink:0;
  }

  #content{
    flex:1;
    overflow-y:auto;
    padding:40px 48px 80px 48px;
  }
  #content::-webkit-scrollbar{width:9px;}
  #content::-webkit-scrollbar-thumb{background:#ddd4bb;border-radius:5px;}

  .content-inner{max-width:760px; margin:0 auto;}

  /* Welcome state */
  #welcome .hero-num{
    font-family:var(--mono);
    color:var(--cyan-400);
    font-size:12px;
    letter-spacing:.16em;
    text-transform:uppercase;
  }
  #welcome h2{
    font-size:30px;
    margin:8px 0 14px 0;
    color:var(--navy-950);
    line-height:1.3;
  }
  #welcome p{
    color:var(--ink-soft);
    font-size:15px;
    line-height:1.8;
    max-width:560px;
  }
  #welcome .hint-cards{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:14px;
    margin-top:28px;
  }
  .hint-card{
    border:1px solid var(--line);
    background:#fffdf7;
    border-radius:10px;
    padding:16px 18px;
  }
  .hint-card .h-num{
    font-family:var(--mono);
    color:var(--navy-600);
    font-size:11px;
    margin-bottom:6px;
  }
  .hint-card .h-cn{font-weight:600; font-size:14.5px; color:var(--navy-950);}
  .hint-card .h-en{font-family:var(--mono); font-size:10.5px; color:var(--ink-soft); margin-top:2px;}

  /* Loading state */
  #loading{
    display:none;
    padding-top:60px;
  }
  #loading .step{
    display:flex;
    align-items:center;
    gap:12px;
    font-family:var(--mono);
    font-size:13px;
    color:var(--ink-soft);
    padding:8px 0;
    opacity:0;
    animation:fadeStep .4s ease forwards;
  }
  #loading .step .dot{
    width:8px;height:8px;border-radius:50%;
    background:var(--line);
    flex-shrink:0;
    position:relative;
  }
  #loading .step.active .dot{background:var(--cyan-400);}
  #loading .step.active .dot::after{
    content:"";
    position:absolute; inset:-4px;
    border-radius:50%;
    border:2px solid var(--cyan-400);
    animation:pulse 1s ease infinite;
  }
  #loading .step.done .dot{background:var(--navy-700);}
  #loading .step.done{color:var(--navy-800);}
  @keyframes pulse{
    0%{transform:scale(.6);opacity:1;}
    100%{transform:scale(1.6);opacity:0;}
  }
  @keyframes fadeStep{
    from{opacity:0; transform:translateY(4px);}
    to{opacity:1; transform:translateY(0);}
  }
  #loading .bar-track{
    margin-top:18px;
    height:4px;
    background:var(--line);
    border-radius:3px;
    overflow:hidden;
  }
  #loading .bar-fill{
    height:100%;
    width:0%;
    background:linear-gradient(90deg,var(--navy-700),var(--cyan-400));
    transition:width .35s ease;
  }

  /* Section detail */
  #detail{display:none;}
  #detail .eyebrow{
    display:flex;
    align-items:center;
    gap:10px;
    font-family:var(--mono);
    font-size:11px;
    color:var(--navy-600);
    letter-spacing:.08em;
    margin-bottom:10px;
  }
  #detail .eyebrow .src-tag{
    background:var(--navy-900);
    color:var(--cyan-300);
    padding:3px 8px;
    border-radius:4px;
    font-size:10px;
  }
  #detail h2.cn-title{
    font-size:27px;
    margin:0 0 4px 0;
    color:var(--navy-950);
    line-height:1.35;
  }
  #detail .en-title{
    font-family:var(--mono);
    font-size:12.5px;
    color:var(--ink-soft);
    margin-bottom:26px;
  }
  #detail .divider{
    height:1px;
    background:var(--line);
    margin:22px 0;
  }
  #detail .keypoints-label{
    font-size:11px;
    letter-spacing:.1em;
    color:var(--navy-600);
    font-weight:700;
    margin-bottom:14px;
  }
  #detail ul.bullets{
    list-style:none;
    margin:0; padding:0;
  }
  #detail ul.bullets li{
    position:relative;
    padding:12px 0 12px 26px;
    font-size:15.5px;
    line-height:1.85;
    color:var(--ink);
    border-bottom:1px dashed var(--line);
  }
  #detail ul.bullets li:last-child{border-bottom:none;}
  #detail ul.bullets li::before{
    content:"";
    position:absolute;
    left:2px; top:21px;
    width:7px;height:7px;
    border-radius:50%;
    background:var(--cyan-400);
  }
  #detail .chapter-intro{
    background:var(--paper);
    border:1px solid var(--line);
    border-left:3px solid var(--navy-700);
    padding:16px 18px;
    border-radius:0 8px 8px 0;
    font-size:14px;
    line-height:1.8;
    color:var(--navy-900);
    margin-bottom:8px;
  }
  #detail .footnote{
    margin-top:32px;
    font-size:12px;
    color:#9aa7b3;
    line-height:1.7;
    border-top:1px solid var(--line);
    padding-top:16px;
  }
  #detail .nav-buttons{
    display:flex;
    justify-content:space-between;
    margin-top:36px;
    gap:12px;
  }
  #detail .nav-btn{
    flex:1;
    border:1px solid var(--line);
    background:#fff;
    border-radius:9px;
    padding:12px 16px;
    cursor:pointer;
    text-align:left;
    font-size:13px;
    color:var(--ink-soft);
  }
  #detail .nav-btn:hover{border-color:var(--navy-600); background:var(--paper);}
  #detail .nav-btn .lbl{font-size:10.5px; font-family:var(--mono); color:#9aa7b3;}
  #detail .nav-btn .val{font-weight:600; color:var(--navy-950); margin-top:2px;}
  #detail .nav-btn.next{text-align:right;}

  @media (max-width:860px){
    #sidebar{position:fixed; left:0; top:0; bottom:0; box-shadow:0 0 0 2000px rgba(0,0,0,.35);}
    #sidebar.collapsed{margin-left:-328px; box-shadow:none;}
    #content{padding:26px 20px 60px 20px;}
    #welcome .hint-cards{grid-template-columns:1fr;}
  }
</style>
</head>
<body>

<aside id="sidebar">
  <div id="brand">
    <div class="model">FURUNO · GP-170</div>
    <h1>操作手冊導覽</h1>
    <div class="sub">介面英文 / 內容繁體中文重點摘要</div>
  </div>
  <div id="search-box">
    <input id="search-input" type="text" placeholder="搜尋章節關鍵字…">
  </div>
  <nav id="toc"></nav>
  <div id="sidebar-foot">
    來源:GP-170 Operator's Manual (OME-44820-P)<br>
    點選左側目錄項目查看中文重點摘要
  </div>
</aside>

<main id="main">
  <div id="topbar">
    <button id="toggle-btn" title="收合／展開選單">☰</button>
    <div id="crumb">GP-170 操作手冊 &nbsp;›&nbsp; <b id="crumb-current">總覽</b></div>
    <div class="lang-badge">UI: EN · CONTENT: 繁中</div>
  </div>

  <div id="content">
    <div class="content-inner">

      <div id="welcome">
        <div class="hero-num">GNSS NAVIGATOR · OPERATOR'S MANUAL</div>
        <h2>GP-170 中文操作重點導覽</h2>
        <p>
          左側目錄以繁體中文列出原廠英文操作手冊的完整章節架構。點選任一章節或小節,
          系統會自動於英文原文中定位對應內容,萃取重點並以繁體中文摘要顯示,
          方便快速查閱操作邏輯,不需逐頁翻譯全文。
        </p>
        <div class="hint-cards">
          <div class="hint-card"><div class="h-num">01</div><div class="h-cn">操作總覽</div><div class="h-en">OPERATIONAL OVERVIEW</div></div>
          <div class="hint-card"><div class="h-num">04</div><div class="h-cn">航線</div><div class="h-en">ROUTES</div></div>
          <div class="hint-card"><div class="h-num">06</div><div class="h-cn">通知</div><div class="h-en">NOTICES</div></div>
          <div class="hint-card"><div class="h-num">09</div><div class="h-cn">其他功能</div><div class="h-en">OTHER FUNCTIONS</div></div>
        </div>
      </div>

      <div id="loading">
        <div class="step" data-i="0"><div class="dot"></div><div>定位英文原文段落…</div></div>
        <div class="step" data-i="1"><div class="dot"></div><div>擷取操作步驟與關鍵設定值…</div></div>
        <div class="step" data-i="2"><div class="dot"></div><div>翻譯並整理為繁體中文重點…</div></div>
        <div class="bar-track"><div class="bar-fill" id="bar-fill"></div></div>
      </div>

      <div id="detail">
        <div class="eyebrow"><span class="src-tag">EN SOURCE</span><span id="detail-path"></span></div>
        <h2 class="cn-title" id="detail-cn"></h2>
        <div class="en-title" id="detail-en"></div>
        <div id="detail-intro-wrap"></div>
        <div class="divider"></div>
        <div class="keypoints-label">重點摘要 KEY POINTS</div>
        <ul class="bullets" id="detail-bullets"></ul>
        <div class="footnote">摘要由英文原文操作手冊翻譯整理,若需完整精確步驟,請對照原廠英文手冊 (OME-44820-P) 或線上版 Operator's Guide。</div>
        <div class="nav-buttons" id="nav-buttons"></div>
      </div>

    </div>
  </div>
</main>

<script>
const DATA = [{"id": "ch1", "num": "1", "en": "OPERATIONAL OVERVIEW", "cn": "操作總覽", "intro": "介紹 GP-170 的按鍵配置、電源開關、亮度調整、五種顯示模式,以及主選單、清單、快捷選單的基本操作邏輯。", "sections": [{"id": "1.1", "en": "Controls", "cn": "按鍵控制", "bullets": ["面板分為操作鍵(MENU/ESC、NU/CU ENT、方向鍵、LIST)與功能鍵(DISPLAY、ROUTE、GO TO、MOB、MARK EVENT、PLOT ON/OFF、ZOOM IN/OUT、CENTER、CURSOR ON/OFF、ACK/DELETE、BRILL、電源鍵、USB埠)。", "MENU/ESC:短按開啟/關閉選單;長按開啟警報清單。", "方向鍵(cursorpad):在選單中選擇項目,或在繪圖畫面中移動游標/畫面;右鍵(點按)可開啟快捷選單。", "LIST 鍵可依序切換標記清單、航線清單、電台清單(需內建信標接收機);長按可反向切換。", "按鍵操作時會發出提示音,如不需要可於 1.5 節選單中關閉(選單設定→通知設定→音效→按鍵音效→關閉)。"]}, {"id": "1.2", "en": "How to Turn the Power On/Off", "cn": "電源開關", "bullets": ["按電源鍵開機,開機畫面顯示 30 秒後自動進入上次使用的畫面。", "GP-170 有含內建 DGPS/DGLONASS 信標接收機與不含兩種規格,狀態列會顯示對應的定位狀態代碼(如 GP-2D、GP-D3D 等)。", "2D 定位使用 3 顆衛星,3D 定位使用 4 顆以上衛星;環境溫度過低時畫面更新會變慢。", "再次按電源鍵即可關機。"]}, {"id": "1.3", "en": "How to Adjust the Brilliance of the Display and Panel", "cn": "顯示與面板亮度調整", "bullets": ["按 BRILL 鍵開啟亮度設定視窗,可切換日間/夜間模式(長按可恢復日間模式預設值)。", "顯示器亮度範圍 0–15(日間預設 14、夜間預設 6);面板亮度範圍 0–9(日夜皆預設 7)。", "調整亮度時,背景顏色也會一併套用對應的預設值(見 2.1.1 節)。"]}, {"id": "1.4", "en": "How to Select the Display Mode", "cn": "顯示模式選擇", "bullets": ["共有五種顯示模式:繪圖(PLOTTER)、衛星視圖(SAT VIEW)、公路顯示(HIGHWAY)、航向顯示(COURSE)、資料顯示(DATA)。", "按 DISPLAY 鍵依序切換,長按則反向切換;可於選單中個別關閉 Highway/Course/Data 顯示(繪圖與衛星視圖無法關閉)。", "各畫面依資料類型分區顯示:共同資訊、主要資訊、導航或警報資訊。"]}, {"id": "1.5", "en": "Main Menu Overview", "cn": "主選單總覽", "bullets": ["按 MENU/ESC 開啟主選單,用方向鍵或數字鍵選擇項目並以 NU/CU ENT 確認,選單項目旁若有標記代表還有子選單。", "選單最深可達三層(第一層、第二層、第三層)。", "選擇完成後再按 MENU/ESC 關閉選單。"]}, {"id": "1.6", "en": "List Overview", "cn": "清單總覽", "bullets": ["LIST 鍵依序顯示標記清單、航線清單、電台清單(電台清單需內建信標接收機)。", "可設定清單編號是否保留(系統設定→繪圖→清單編號→保留/不保存)。", "可設定清單顯示格式為經緯度(L/L)或方位/距離(Range/Bearing)。"]}, {"id": "1.7", "en": "Context Menu Overview", "cn": "快捷選單總覽", "bullets": ["在畫面上以游標選取物件(航跡、標記、航線、航點或 MOB)後按右鍵鍵(圖示鍵)即可開啟快捷選單,顯示該物件可用的操作。", "例如:開啟游標→選取標記→按右鍵鍵即可開啟該標記的快捷選單。"]}]}, {"id": "ch2", "num": "2", "en": "PLOTTER DISPLAY OVERVIEW, TRACK", "cn": "繪圖顯示與航跡", "intro": "說明繪圖畫面的顯示設定(背景色、縮放、方位模式、游標、格線等)、方位基準設定,以及船跡的記錄、顯示與清除。", "sections": [{"id": "2.1", "en": "How to Set the Display", "cn": "顯示設定", "bullets": ["背景色可選白色或黑色;水平範圍可於 0.125 NM 至 1024 NM 間縮放(ZOOM IN/OUT 鍵)。", "顯示方位可切換北向上(North-up,真北固定於畫面上方)或船艏向上(Course-up,設定目的地時目的地在上方,未設定時當下船艏方向在上方)。", "可開關游標並調整游標大小(大/小);游標開啟時可用方向鍵移動,畫面會在游標到達邊緣時自動平移。", "可設定/隱藏格線、XTL(偏航限制線)、船艏線、COG(對地航向)向量與其顯示時間、整點時標、標記與航點名稱顯示,以及氣象資料(需信標接收機)疊加顯示。", "CENTER 鍵可將游標位置或本船位置置中顯示。"]}, {"id": "2.2", "en": "Bearing Reference", "cn": "方位基準", "bullets": ["航向與往航點的方位可用真方位或磁方位顯示,預設為真方位。", "選擇磁方位時需設定磁偏角(自動或手動輸入),因真北與磁北位置不同會產生磁偏差。"]}, {"id": "2.3", "en": "About Tracks", "cn": "航跡功能", "bullets": ["GP-170 最多可儲存 1,000 個航跡點;記憶體滿時會自動覆寫最舊的資料。", "按 PLOT ON/OFF 鍵可開始/停止航跡記錄與繪製,停止時畫面左下角會顯示對應圖示。", "航跡記錄間隔可依時間(1 秒–60 分)或距離(0.01–99.99 浬)設定,間隔越短軌跡越精細但可儲存時間越短。", "可設定航跡顏色(含個別航跡變更顏色),並可從主選單或快捷選單清除全部航跡。"]}]}, {"id": "ch3", "num": "3", "en": "MARKS", "cn": "標記", "intro": "說明如何在繪圖畫面上建立、編輯與刪除一般標記、事件標記與 MOB(落水)標記,標記共有 16 種形狀與 7 種顏色可選。", "sections": [{"id": "3.1", "en": "How to Enter a Mark on the Plotter Display", "cn": "輸入標記", "bullets": ["可預先設定標記的形狀(16 種)、顏色(7 種)及連接線型式(無/實線/虛線/交替虛線)與線色。", "游標開啟時移到目標位置,按 MARK EVENT 鍵即可輸入標記,系統自動以未使用的最小編號命名(如 POINT0001)並存入標記清單。", "也可從主選單「導航→標記登錄」以游標選點、輸入經緯度,或從標記清單方式新增標記,並選擇是否以連接線相連。"]}, {"id": "3.2", "en": "How to Enter an Event Mark", "cn": "事件標記", "bullets": ["事件標記用於標示重要的目前位置,可預先設定其形狀與顏色。", "游標關閉時按 MARK EVENT 鍵,即在本船目前位置建立事件標記,亦可從標記清單的「本船位置」選項建立。"]}, {"id": "3.3", "en": "How to Enter a MOB Mark", "cn": "MOB(落水)標記", "bullets": ["按 MOB 鍵可在任一畫面標示落水位置,作為救援輔助;啟用 ECDIS 同步時無法從 GP-170 輸入 MOB 標記。", "確認後該位置成為目的地,並顯示本船到 MOB 位置的最短航線、方位與距離。", "同一時間僅能有一個 MOB 標記,再次按 MOB 鍵會覆寫先前的標記與資料。"]}, {"id": "3.4", "en": "How to Edit a Mark or an Event Mark", "cn": "編輯標記", "bullets": ["可在繪圖畫面上選取標記後按右鍵鍵開啟快捷選單編輯,或從標記清單選取編輯(可直接輸入標記編號快速尋找)。", "可編輯項目包含名稱、位置、形狀與顏色。"]}, {"id": "3.5", "en": "How to Erase Marks", "cn": "刪除標記", "bullets": ["可透過快捷選單(選取標記→按右鍵鍵→刪除)、ACK/DELETE 鍵(選取後按刪除鍵並確認),或從標記清單刪除。", "亦可一次清除所有標記(主選單→航跡/標記→清除航跡→清除標記);正作為目前目的地的標記無法刪除(MOB 標記除外)。"]}]}, {"id": "ch4", "num": "4", "en": "ROUTES", "cn": "航線", "intro": "航線是由多個航點(轉向點)組成、通往最終目的地的路徑,GP-170 最多可建立 99 條航線,每條航線最多 1,000 個航點。", "sections": [{"id": "4.1", "en": "How to Create a Route", "cn": "建立航線", "bullets": ["可預先設定航線相關參數:XTL 偏航限制範圍(0.001–9.999 浬)、到達半徑、停留時間、對地航速(SOG)、出發時間,以及航線顏色。", "距離與方位計算方式可選恆向線(Rhumb Line,適合短程,方位固定)或大圓航線(Great Circle,兩點間最短路徑,長程需分段搭配恆向線導航)。", "建立方式有三種:游標+ROUTE 鍵直接於畫面上點選各航點;從航線清單以游標、輸入經緯度或從標記清單方式逐一新增航點。"]}, {"id": "4.2", "en": "How to Edit a Route", "cn": "編輯航線", "bullets": ["可從航線清單或繪圖畫面(選取航線後按右鍵鍵)變更航線名稱與顏色,或編輯個別航點的名稱、位置、XTL、到達半徑、停留時間、SOG、出發時間。", "可暫時停用(skip)某航點而不刪除,之後可再恢復;可刪除或在指定航點前後插入新航點。", "可切換航線行進方向(順向/反向),反向航線會以圖示標示;可將現有航線複製為新編號航線以便修改利用。"]}, {"id": "4.3", "en": "How to Erase a Route", "cn": "刪除航線", "bullets": ["可從快捷選單(選取航線→按右鍵鍵→刪除)或航線清單中選取後刪除。"]}]}, {"id": "ch5", "num": "5", "en": "DESTINATION", "cn": "目的地", "intro": "說明如何以游標位置、航點、標記、航線或 MOB 位置設定目的地,並計算兩點間距離、方位、預估到達時間與航程距離。", "sections": [{"id": "5.1", "en": "How to Set a Destination", "cn": "設定目的地", "bullets": ["可用游標位置(按 GO TO 鍵)、既有航點、已登錄標記或已登錄航線設定為目的地,設定後本船與目的地間會顯示最短航線。", "啟用 ECDIS 同步時無法在 GP-170 上設定目的地(見 9.8 節)。", "以標記或航線編號設定目的地時,可直接於主選單輸入編號,或於畫面上以快捷選單「GoTo/Cancel」設定。"]}, {"id": "5.2", "en": "How to Cancel a Destination", "cn": "取消目的地", "bullets": ["可用游標選取目的地後按 GO TO 鍵取消;或從主選單「導航→取消目的地」取消。", "亦可於畫面上選取航線、航點或 MOB 標記後,透過快捷選單取消目的地設定(MOB 標記的取消方式略有不同)。"]}, {"id": "5.3", "en": "How to Calculate the Distance, Bearing and TTG Between Two Points", "cn": "兩點間距離、方位與預估航行時間計算", "bullets": ["於「顯示→手動計算」輸入起點與終點經緯度,系統即顯示兩點間距離、方位與預估到達時間(TTG)。", "TTG(手動)以設定的 SOG 計算,TTG(估計)以實際 SOG 計算。"]}, {"id": "5.4", "en": "How to Display the ETA and TTG", "cn": "顯示 ETA 與 TTG", "bullets": ["可在畫面上顯示各航點的預估到達時間(ETA,依設定 SOG 計算)與剩餘航行時間(TTG,依實際 SOG 計算,船速需達 0.4 節以上才顯示)。", "可選擇關閉、僅顯示 ETA,或同時顯示 ETA 與 TTG。"]}, {"id": "5.5", "en": "How to Calculate the Trip Distance", "cn": "航程距離計算", "bullets": ["於「通知設定→航程」選擇狀態:停止、開始/重新開始或清除,以計算本次航行的累計距離。", "達到預設航程距離時可觸發航程通知(見 6.5 節)。"]}, {"id": "5.6", "en": "How to Set the Drift", "cn": "偏流設定", "bullets": ["可設定偏流值的平均時間,設定時間越長,顯示的偏流值越穩定;關閉時則顯示即時偏流值。"]}]}, {"id": "ch6", "num": "6", "en": "NOTICES", "cn": "通知", "intro": "GP-170 提供到達、錨泊、偏航(XTE)、船速、航程與 DC 報告(災害危機管理衛星報告)六種聲光通知,條件成立時圖示會由灰轉藍並可發出提示音。", "sections": [{"id": "6.1", "en": "Audio Notice Type", "cn": "音效通知類型", "bullets": ["可選擇關閉(僅圖示變色)、開啟(三聲長嗶+圖示變色)或持續(持續鳴響直到按 ACK/DELETE 確認)三種音效通知模式。"]}, {"id": "6.2", "en": "Arrival/Anchor Notice", "cn": "到達/錨泊通知", "bullets": ["到達通知:船隻進入目的地航點設定半徑範圍內時發出提醒,需先設定到達半徑。", "錨泊通知:用於提醒船隻在應靜止時發生移動,同樣需先設定到達半徑;到達與錨泊通知不可同時啟用。"]}, {"id": "6.3", "en": "XTE Notice", "cn": "偏航(XTE)通知", "bullets": ["當船隻偏離預定航線(起點到目的地航點的連線)超過設定的 XTL 範圍時發出提醒,需先設定 XTL 範圍。"]}, {"id": "6.4", "en": "Ship Speed Notice", "cn": "船速通知", "bullets": ["當船速低於/高於設定值,或在/超出設定範圍內時發出提醒,可設定「範圍內(In)」或「範圍外(Out)」兩種觸發條件與速度上下限。"]}, {"id": "6.5", "en": "Trip Notice", "cn": "航程通知", "bullets": ["當本次航程累計距離達到設定值時發出提醒,需先設定航程距離並啟動航程計算(開始/重新開始)。"]}, {"id": "6.6", "en": "DC Report (Satellite Report for Disaster and Crisis Management)", "cn": "DC 報告(災害危機管理衛星報告)", "bullets": ["提供地震速報、震源、震度、南海海槽地震、海嘯、西北太平洋海嘯、火山、降灰、氣象、洪水、颱風、海上等 12 類災害資訊(報告內容以日文顯示)。", "需先於系統設定啟用 QZSS 修正功能才能接收 DC 報告;報告記錄最多保留 100 筆,可查閱、清除、依優先等級(最高/優先/一般/訓練測試)個別或統一設定各類別是否顯示。", "可設定是否顯示彈出視窗提示,以及 DC 報告使用的通報者(Talker)代碼(GQ 或 QZ)。"]}]}, {"id": "ch7", "num": "7", "en": "DISPLAYS", "cn": "其他顯示模式", "intro": "說明繪圖畫面以外的四種顯示模式:衛星視圖、公路顯示、航向顯示與資料顯示,以及 LORAN 相關設定。", "sections": [{"id": "7.1", "en": "Sat view Display", "cn": "衛星視圖顯示", "bullets": ["顯示 GPS/GLONASS 衛星位置、DGPS/DGLONASS 信標電台資訊與訊號品質,共有 GNSS圖、信標圖、訊號雜訊比圖與衛星仰角圖四種畫面可切換。", "GNSS 圖可切換 GPS、GLONASS、QZSS、ALL(全部)、SBAS 等定位系統顯示;可設定仰角遮蔽(Elevation Mask)角度。", "信標(Beacon)畫面顯示目前接收、次接收、第三接收電台資訊及 Type16/36 電文內容;圖表畫面顯示過去六小時的訊號雜訊比與衛星仰角,並以三角形標示警報發生點。"]}, {"id": "7.2", "en": "Highway Display", "cn": "公路顯示", "bullets": ["以 3D 視角呈現本船朝目的地前進的狀態,右側可切換顯示北向標記、航點、氣象資料(風向風速)或姿態儀(橫搖/縱搖/垂直搖晃資料)。"]}, {"id": "7.3", "en": "Course Display", "cn": "航向顯示", "bullets": ["顯示航向相關資訊,包括往目的地方位、對地航向、對地航速、往目的地速度、航程距離與偏航距離指示。", "若有連接自動駕駛儀,右側會額外顯示自動駕駛模式、設定航向與舵角等資訊;未連接則顯示預估到達時間、所需航行時間等。"]}, {"id": "7.4", "en": "Data Display", "cn": "資料顯示", "bullets": ["以數據方式顯示本船位置、對地航速、距離、船艏向、對地航向等導航資料,可用方向鍵切換不同資料畫面。", "可透過「系統設定→繪圖→自訂顯示」自行配置 8 組自訂資料欄位(Custom 1–8),可選項目包含 TTG、航程距離、航程時間、航線總 TTG、往目的地速度、ETA 等,實際可選資料視所連接的感測器而定。", "可用游標選取特定資訊後按 ZOOM IN 放大該項目顯示。"]}, {"id": "7.5", "en": "LORAN Settings", "cn": "LORAN 設定", "bullets": ["可將 LORAN A 或 LORAN C 資料設定顯示於資料畫面的自訂欄位中。", "可設定 LORAN 電台代碼(A:00–22,C:00–30)與時間偏移值。"]}]}, {"id": "ch8", "num": "8", "en": "ALERTS", "cn": "警報", "intro": "「警報」泛指系統偵測到異常或潛在危險狀況時發出的通知,分為「警告(Warning)」與「注意(Caution)」兩個等級。", "sections": [{"id": "8.1", "en": "Overview", "cn": "警報概觀", "bullets": ["警報依安裝時設定的模式分為 Alert I/F 1、Alert I/F 2 或 Legacy 三種,各模式對應的警報清單詳見附錄「ALERT LIST」。", "警告以圓形圖示表示(已確認為橘黃色、未確認為橘黃色閃爍),注意以黃色方形圖示表示;警告若未於時限內確認會重複發出提示音。", "多筆警報同時發生時,畫面右下角會顯示警報數量與對應圖示(W=警告、C=注意);同優先等級的第二筆警報會以「背景警報」圖示呈現。"]}, {"id": "8.2", "en": "Alert List", "cn": "警報清單", "bullets": ["顯示目前所有未解除的警報及其確認狀態,長按 MENU/ESC 鍵可快速開啟,或由「警報→現行警報」進入。", "未確認的警報會閃爍顯示(注意等級除外);無警報時顯示「No Active Alerts」。"]}, {"id": "8.3", "en": "Alert Log", "cn": "警報記錄", "bullets": ["保留最新 50 筆警報記錄,記錄滿時自動覆寫最舊資料;顯示警報編號、名稱、優先等級、發生/確認/解除時間與發生位置。"]}, {"id": "8.4", "en": "How to Acknowledge Alerts", "cn": "確認警報", "bullets": ["警報發生時按 ACK/DELETE 鍵即可確認,警告的提示音會停止;多筆警報時依優先順序逐一確認。", "亦可從警報清單選取後以 NU/CU ENT 鍵確認。"]}, {"id": "8.5", "en": "How to Silence Alerts", "cn": "靜音警報", "bullets": ["同一網路上的其他設備可遠端靜音本機警報(需參考該設備手冊操作)。", "若警報狀況未排除或未確認,30 秒後提示音會再次響起。"]}, {"id": "8.6", "en": "Responsibility Transfer Alert", "cn": "責任轉移警報", "bullets": ["符合 MSC302(87) 規範,用於多感測器/多設備系統中:當某一感測器或設備故障但不影響系統整體運作時,會自動將「責任轉移警報」傳送給發出警報的來源設備。", "若來源設備拒絕轉移或逾時未收到心跳訊號(HBT),則警報會重新啟用或再次產生。"]}, {"id": "8.7", "en": "Alert Continuation", "cn": "警報延續", "bullets": ["在特定情況下(如變更 GNSS 定位方式、警報模式,或啟用/停用展示模式)現行警報狀態會被終止並恢復為正常。"]}, {"id": "8.8", "en": "UTC De-synchronization and Alert Output", "cn": "UTC 不同步與警報輸出", "bullets": ["俄羅斯型式核可模式下,系統啟動中或無法取得定位時,部分警報訊息的時間/日期欄位可能輸出為 null(空值)。"]}]}, {"id": "ch9", "num": "9", "en": "OTHER FUNCTIONS", "cn": "其他功能", "intro": "涵蓋單位設定、位置修正/偏移、GNSS 相關參數、信標/SBAS、語言、I/O 資料輸出入、雙重配置、ECDIS 同步、密碼保護與展示模式等系統設定選單。", "sections": [{"id": "9.1", "en": "Unit Setup Menu", "cn": "單位設定選單", "bullets": ["可設定距離、水深、水溫的顯示單位;變更單位後,原有通知設定的數值可能超出新單位的設定範圍,需重新設定。"]}, {"id": "9.2", "en": "Correction, Offset Menu", "cn": "修正/偏移選單", "bullets": ["位置偏移:可手動輸入經緯度誤差值以修正定位精度,設定後基準面(Datum)會自動變更為「999(自訂)」。", "時差設定:可選擇顯示 UTC 或本地時間(需手動輸入與 UTC 的時差)。", "船體尺寸與天線位置:輸入船寬、船長及天線相對於參考點的 X(橫向)、Y(縱向)、Z(高度)座標,影響 POS 輸出語句的準確性。", "姿態儀顯示:當有橫搖/縱搖/垂直搖晃資料時,可選擇在公路顯示上以姿態儀取代船隻圖示。", "低速對地航向保持(COG Hold):可設定船速低於 1.1 節或 0.2 節時不更新 COG,避免低速時航向資料跳動。"]}, {"id": "9.3", "en": "GNSS Menu", "cn": "GNSS 選單", "bullets": ["定位方式:可選 GPS、GLONASS 或 Multi(混合),變更後設備會重新啟動;選擇 GLONASS 或 Multi 時僅輸出 GNS/GLL 語句、不輸出 GGA 語句,需事先確認下游設備相容。", "位置、速度與平均速度可設定平滑化時間,數值越高越平穩但反應變慢,適合訊號不穩定時使用。", "可設定衛星仰角遮蔽角度、停用特定異常衛星編號(最多3顆)、核心濾波器(Core Filter)開關等定位條件。", "RAIM(接收機自主完整性監測)可設定信賴半徑,依此顯示定位精度等級:安全(Safe)、注意(Caution,訊號不足5顆衛星無法計算)或不安全(Unsafe);僅適用於 GPS 模式。", "基準面(Datum)可選 WGS84(預設)、WGS72 或其他自訂編號,需與所用海圖一致。", "可設定重開機後使用的初始位置(加快首次定位)、定位更新頻率(1Hz/5Hz/10Hz,高頻適合高速船但精度略降),以及多路徑防護(Anti-Multipath)濾波開關。"]}, {"id": "9.4", "en": "Beacon/SBAS Menu", "cn": "信標/SBAS 選單", "bullets": ["可選擇差分修正來源:僅 GNSS、GNSS+SBAS、GNSS+內建信標、GNSS+外接信標,或信標+SBAS(依「信標優先於SBAS優先於不使用」的順序自動切換);GLONASS 模式下無法使用 SBAS。", "可自動或手動選擇 SBAS 衛星編號、信標電台(自動最近站、輸入頻率/位元速率,或從電台清單選擇);內建信標接收機可查詢 1,020 筆電台資料庫,並可登錄最多 20 個常用電台。", "可停用最多三顆異常的 SBAS 或 QZSS 衛星。", "QZSS 設定分為「定位」(是否使用 QZSS 衛星定位)與「修正」(是否使用 QZSS 修正資料,啟用後會自動變更信標模式、定位頻率與核心濾波器等相關設定並重新啟動)。"]}, {"id": "9.5", "en": "Language", "cn": "語言設定", "bullets": ["可選擇介面語言為英文或日文。"]}, {"id": "9.6", "en": "I/O Menu", "cn": "I/O(輸出入)選單", "bullets": ["可設定 4 組輸出埠(Output Data1–4)的格式(IEC/NMEA 或 RTCM)、電文版本、通報者代碼(Talker)、傳輸速率(BPS)及各語句的傳送間隔。", "可設定乙太網路(Ethernet)輸出語句、IP位址/連接埠,以及雙重配置(Dual)相關的 MP/ND/SGW 位址設定。", "可設定船艏向、船速、水溫、水深等外部輸入資料來源與優先順序;可監看並將 Data1–4 埠資料記錄存至 USB 隨身碟,亦可查看乙太網路流量與錯誤計數。", "可設定距離與速度輸出語句小數點後顯示位數。"]}, {"id": "9.7", "en": "How to Set Dual Configuration", "cn": "雙重配置設定", "bullets": ["可透過介面單元(IF-2550)設定兩台雙差分 GNSS 導航儀共享目的地、標記、航點、航線及多項通知/警報設定,確保雙主機資料同步。", "可選擇不啟用、以序列埠(Data2)或以乙太網路方式同步。"]}, {"id": "9.8", "en": "How to Set ECDIS Sync Configuration", "cn": "ECDIS 同步設定", "bullets": ["連接 ECDIS(FMD-3x00 系列)後,可透過區域網路在 GP-170 上同步顯示 ECDIS 設定的監控航線,需設定 ECDIS 的 IP 位址與 SFI 識別碼。", "啟用同步後無法在 GP-170 上自行設定目的地;關閉同步時,GP-170 上的目的地設定會被取消。", "航線清單第 100 號固定保留給 ECDIS 傳來的監控航線,每次接收新航線會自動覆寫。"]}, {"id": "9.9", "en": "User Password Settings", "cn": "使用者密碼設定", "bullets": ["可設定密碼以限制存取特定選單,預設無密碼,建議由船長等管理者首次設定並妥善保管。", "可變更密碼、透過與經銷商聯繫產生一次性驗證碼來重設密碼(挑戰碼超過12小時或連續輸入錯誤10次會失效),以及啟用/停用密碼驗證機制。"]}, {"id": "9.10", "en": "How to Set the Demo Mode", "cn": "展示模式設定", "bullets": ["可設定內部模擬導航資料(起始日期、位置、移動方向與速度、旋轉方向、半徑與角速度)以體驗設備功能,啟用後畫面左上角會顯示模擬圖示。", "關閉展示模式需重新開關機。"]}]}, {"id": "ch10", "num": "10", "en": "MAINTENANCE", "cn": "維護保養", "intro": "說明日常保養重點、保險絲更換、故障排除、設備資訊查詢、自我測試、稽核記錄、備份還原、記憶體清除,以及資安相關的安全檢查與事件應對。", "sections": [{"id": "10.1", "en": "Maintenance", "cn": "日常保養", "bullets": ["定期檢查:後面板接頭是否鎖緊且無鏽蝕、接地系統與接地線是否完好、電池端子是否清潔無鏽蝕、天線單元是否受損。", "外殼可用柔軟布料及中性清潔劑擦拭,嚴禁使用化學清潔劑;LCD 螢幕應以專用清潔液與拭鏡紙輕擦,避免使用稀釋劑、丙酮、去油劑等會破壞塗層的溶劑。", "LCD 面板壽命約 60,000–70,000 小時(依型號而異),實際壽命受環境溫濕度影響;亮度無法再提升時應洽詢經銷商更換。"]}, {"id": "10.2", "en": "Fuse Replacement", "cn": "保險絲更換", "bullets": ["電源線內建保險絲(型號 FGBO-A 250V 2A PBF)用於防止過電壓與設備故障;無法開機時應先檢查保險絲,更換時務必使用相同規格,若再次熔斷應聯絡經銷商。"]}, {"id": "10.3", "en": "Troubleshooting", "cn": "故障排除", "bullets": ["無法開機:檢查電源線與接頭是否受損、是否鎖緊、電池電壓是否正常、保險絲是否熔斷。", "無畫面:用 BRILL 鍵調整亮度;按鍵無反應:重新開關機,若無改善需聯絡經銷商。", "定位失敗:檢查天線接頭、可用衛星數(2顆以下需檢查天線周圍遮蔽物),必要時可於「系統設定→清除記憶體→清除GPS」重置。", "位置或方位錯誤:分別檢查基準面(Datum)設定與磁偏角設定;無法接收DC報告:確認QZSS修正已啟用且船位在QZSS覆蓋範圍內。", "資料無法輸出至外部設備:檢查 I/O 格式設定、傳送間隔是否為關閉,以及接線是否正確(TD/RD 對應)。"]}, {"id": "10.4", "en": "Equipment Information", "cn": "設備資訊查詢", "bullets": ["可於「維護→資訊」查看主機、面板、GPS、信標(需內建接收機)及資料庫的版本資訊(板卡版本、程式版本等)。"]}, {"id": "10.5", "en": "Self Test", "cn": "自我測試", "bullets": ["記憶體測試:檢測結果顯示 OK、NG(異常)或 --(出廠專用埠測試,一般顯示為 --);出現 NG 需聯絡經銷商。", "鍵盤測試:逐一按鍵,對應畫面位置變藍色表示正常。", "LCD 測試:依序顯示黑、白、紅、綠、藍、棋盤格、RGB 漸層等測試畫面,檢查面板顯示是否正常。", "自動測試:依序自動執行資訊畫面、記憶體、鍵盤、LCD 測試,可隨時按 MENU/ESC 中止。"]}, {"id": "10.6", "en": "Audit Log", "cn": "稽核記錄", "bullets": ["使用者或管理員(維修技師)輸入密碼後可查看稽核記錄清單與詳細內容,記錄可匯出至 USB 隨身碟或外部設備。"]}, {"id": "10.7", "en": "Backup", "cn": "備份與還原", "bullets": ["可將使用者設定備份至 USB 隨身碟,或載入先前備份的設定;可匯入/匯出 GPX 格式資料(標記、航點、航線),匯入方式分為「覆蓋」或「附加」。", "最多可儲存 2,000 個標記、100 條航線、1,000 個航點;亦可匯出稽核記錄(需使用者密碼),或透過 FurunoLink 匯出至外部設備。", "航線第100號保留給 ECDIS 監控航線使用,自 USB 匯入的航線若編號為第100個也會被監控航線覆寫。"]}, {"id": "10.8", "en": "How to Clear the Memory", "cn": "清除記憶體", "bullets": ["可清除顯示設定、GPS 記憶體、全部資料,或僅清除標記與航線,重新啟動後生效。"]}, {"id": "10.9", "en": "Checking the Operation of Security Functions", "cn": "安全功能檢查", "bullets": ["定期檢查項目:確認乙太網路線正確連接、未使用埠已加裝阻擋器;確認軟體版本為最新(需登入服務選單);確認密碼驗證機制正常運作;確認記錄檔匯出的 IP/連接埠設定正確。", "安裝時的安全檢查(限維修技師執行):驗證錯誤密碼無法登入服務選單、正確密碼可登入;確認網路連線與密碼原則設定符合安裝手冊建議。"]}, {"id": "10.10", "en": "Remedy for Cyber Incidents", "cn": "資安事件應對", "bullets": ["網路異常(疑似阻斷服務攻擊):系統偵測到網路壅塞會發出「NETWORK OVERLOAD」警報,暫時性壅塞會自動解除,否則應聯絡經銷商;技術人員可斷開乙太網路線並排查異常設備。", "密碼外洩:應檢查稽核記錄是否有未授權存取紀錄,若懷疑管理者密碼外洩應立即依 9.9 節變更密碼。", "資料損毀:因系統故障或惡意軟體導致無法運作時應聯絡經銷商;建議定期依 10.7 節備份資料至 USB 隨身碟以防資料損毀。"]}]}, {"id": "appx", "num": "附錄", "en": "APPENDICES & SPECIFICATIONS", "cn": "附錄與規格", "intro": "手冊附錄與規格總覽,收錄選單樹狀圖、術語圖示符號表、時差表、基準面清單、SBAS/QZSS(SLAS)/DC報告說明、零件清單/位置圖、完整警報清單,以及設備硬體規格。此部分為參考資料,內容較技術性,建議需要時再查閱英文原文對照。", "sections": [{"id": "appx1", "en": "APPX. 1 Menu Tree", "cn": "附錄1:選單樹狀圖", "bullets": ["以樹狀圖列出主選單所有層級與項目的完整對照,方便快速查找特定設定所在位置。"]}, {"id": "appx2", "en": "APPX. 2 List of Terms / Icons / Symbols", "cn": "附錄2:術語、圖示與符號表", "bullets": ["列出手冊與畫面中出現的專有名詞、圖示與符號的說明對照,包含警報圖示等。"]}, {"id": "appx3", "en": "APPX. 3 Time Differences", "cn": "附錄3:世界時差表", "bullets": ["列出各地區與 UTC(世界協調時間)的時差,供設定本地時間時參考。"]}, {"id": "appx4", "en": "APPX. 4 Geodetic Chart List", "cn": "附錄4:基準面(大地基準)清單", "bullets": ["列出可於「GNSS→基準面(Datum)」選單中選擇的各國海圖基準面對照編號,需與所用紙本海圖一致以確保定位準確。"]}, {"id": "appx5", "en": "APPX. 5 What is SBAS/QZSS (SLAS)/DC Report?", "cn": "附錄5:SBAS/QZSS(SLAS)/DC報告說明", "bullets": ["說明 SBAS(星基增強系統)、QZSS 的 SLAS 子米級修正服務,以及 DC 報告(災害危機管理報告)的原理、涵蓋範圍與運作方式。"]}, {"id": "appx6", "en": "APPX. 6 Parts List/Location", "cn": "附錄6:零件清單與位置圖", "bullets": ["列出主機、面板、天線單元、電纜等零組件的品名、型號與安裝位置示意圖。"]}, {"id": "appx7", "en": "APPX. 7 Alert List", "cn": "附錄7:完整警報清單", "bullets": ["列出 Alert I/F 1、Alert I/F 2、Legacy 三種警報模式下所有警報編號、說明文字與優先等級(警告/注意)的完整對照表。"]}, {"id": "spec", "en": "SPECIFICATIONS", "cn": "設備規格", "bullets": ["列出 GP-170 的硬體規格,包含顯示器規格、定位性能、電源需求、介面連接埠、環境耐受度(溫度、防水等級)等技術參數。"]}]}];

// Flatten for prev/next + search
const flat = [];
DATA.forEach((ch, ci) => {
  ch.sections.forEach((s, si) => {
    flat.push({chKey: ch.id, ch, s});
  });
});

const tocEl = document.getElementById('toc');
const sidebar = document.getElementById('sidebar');
const toggleBtn = document.getElementById('toggle-btn');
const crumbCurrent = document.getElementById('crumb-current');
const welcomeEl = document.getElementById('welcome');
const loadingEl = document.getElementById('loading');
const detailEl = document.getElementById('detail');

function renderTOC(filter){
  tocEl.innerHTML = '';
  DATA.forEach(ch => {
    const chDiv = document.createElement('div');
    chDiv.className = 'chapter' + (ch.id === 'appx' ? ' is-appx' : '');
    chDiv.dataset.ch = ch.id;

    const head = document.createElement('div');
    head.className = 'chapter-head';
    head.innerHTML = `
      <div class="num">${ch.num}</div>
      <div class="titles">
        <div class="cn">${ch.cn}</div>
        <div class="en">${ch.en}</div>
      </div>
      <div class="caret">▶</div>`;
    head.addEventListener('click', () => {
      const willOpen = !chDiv.classList.contains('open');
      chDiv.classList.toggle('open', willOpen);
      if(willOpen){ showChapterIntro(ch); }
    });
    chDiv.appendChild(head);

    const ul = document.createElement('ul');
    ul.className = 'section-list';
    ch.sections.forEach(s => {
      const matches = !filter ||
        s.cn.includes(filter) || s.en.toLowerCase().includes(filter.toLowerCase()) ||
        ch.cn.includes(filter) || ch.en.toLowerCase().includes(filter.toLowerCase());
      const li = document.createElement('li');
      li.className = 'section-item';
      li.dataset.ch = ch.id;
      li.dataset.sec = s.id;
      li.style.display = matches ? 'flex' : 'none';
      li.innerHTML = `<span class="sid">${s.id}</span><span>${s.cn}</span>`;
      li.addEventListener('click', (e) => {
        e.stopPropagation();
        selectSection(ch.id, s.id);
      });
      ul.appendChild(li);
    });
    chDiv.appendChild(ul);

    if(filter){
      const anyMatch = ch.sections.some(s =>
        s.cn.includes(filter) || s.en.toLowerCase().includes(filter.toLowerCase())
      ) || ch.cn.includes(filter) || ch.en.toLowerCase().includes(filter.toLowerCase());
      if(anyMatch){ chDiv.classList.add('open'); }
      chDiv.style.display = anyMatch ? 'block' : 'none';
    }

    tocEl.appendChild(chDiv);
  });
}
renderTOC('');

document.getElementById('search-input').addEventListener('input', (e) => {
  renderTOC(e.target.value.trim());
});

toggleBtn.addEventListener('click', () => sidebar.classList.toggle('collapsed'));

function setActive(chId, secId){
  document.querySelectorAll('.section-item').forEach(el => {
    el.classList.toggle('active', el.dataset.ch === chId && el.dataset.sec === secId);
  });
}

function showChapterIntro(ch){
  welcomeEl.style.display = 'none';
  loadingEl.style.display = 'none';
  detailEl.style.display = 'block';
  document.getElementById('detail-path').textContent = `Chapter ${ch.num} — ${ch.en}`;
  document.getElementById('detail-cn').textContent = ch.cn;
  document.getElementById('detail-en').textContent = ch.en;
  document.getElementById('detail-intro-wrap').innerHTML =
    `<div class="chapter-intro">${ch.intro}</div>`;
  document.getElementById('detail-bullets').innerHTML = '';
  document.querySelector('.keypoints-label').style.display = 'none';
  document.getElementById('nav-buttons').innerHTML = '';
  crumbCurrent.textContent = ch.cn;
  setActive(ch.id, null);
}

let loadTimer = null;
function selectSection(chId, secId){
  const ch = DATA.find(c => c.id === chId);
  const s = ch.sections.find(x => x.id === secId);
  setActive(chId, secId);
  crumbCurrent.textContent = ch.cn + ' / ' + s.cn;

  // open the chapter in sidebar
  document.querySelectorAll('.chapter').forEach(c => {
    c.classList.toggle('open', c.dataset.ch === chId);
  });

  welcomeEl.style.display = 'none';
  detailEl.style.display = 'none';
  loadingEl.style.display = 'block';

  const steps = loadingEl.querySelectorAll('.step');
  const barFill = document.getElementById('bar-fill');
  steps.forEach(st => { st.classList.remove('active','done'); });
  barFill.style.width = '0%';

  if(loadTimer) clearTimeout(loadTimer);

  let stepIndex = 0;
  function advance(){
    if(stepIndex > 0){ steps[stepIndex-1].classList.remove('active'); steps[stepIndex-1].classList.add('done'); }
    if(stepIndex < steps.length){
      steps[stepIndex].classList.add('active');
      barFill.style.width = Math.round(((stepIndex+1)/steps.length)*100) + '%';
      stepIndex++;
      loadTimer = setTimeout(advance, 260 + Math.random()*180);
    } else {
      loadTimer = setTimeout(() => renderDetail(ch, s), 180);
    }
  }
  advance();
}

function renderDetail(ch, s){
  loadingEl.style.display = 'none';
  detailEl.style.display = 'block';
  document.querySelector('.keypoints-label').style.display = 'block';
  document.getElementById('detail-path').textContent = `Chapter ${ch.num} — ${ch.en} / ${s.id} ${s.en}`;
  document.getElementById('detail-cn').textContent = s.cn;
  document.getElementById('detail-en').textContent = s.en;
  document.getElementById('detail-intro-wrap').innerHTML = '';
  const ulEl = document.getElementById('detail-bullets');
  ulEl.innerHTML = '';
  s.bullets.forEach(b => {
    const li = document.createElement('li');
    li.textContent = b;
    ulEl.appendChild(li);
  });

  // prev/next
  const idx = flat.findIndex(f => f.chKey === ch.id && f.s.id === s.id);
  const prev = flat[idx-1];
  const next = flat[idx+1];
  const navWrap = document.getElementById('nav-buttons');
  navWrap.innerHTML = '';
  if(prev){
    const b = document.createElement('div');
    b.className = 'nav-btn prev';
    b.innerHTML = `<div class="lbl">◂ 上一節 PREV</div><div class="val">${prev.s.cn}</div>`;
    b.addEventListener('click', () => selectSection(prev.chKey, prev.s.id));
    navWrap.appendChild(b);
  } else { navWrap.appendChild(document.createElement('div')); }
  if(next){
    const b = document.createElement('div');
    b.className = 'nav-btn next';
    b.innerHTML = `<div class="lbl">下一節 NEXT ▸</div><div class="val">${next.s.cn}</div>`;
    b.addEventListener('click', () => selectSection(next.chKey, next.s.id));
    navWrap.appendChild(b);
  } else { navWrap.appendChild(document.createElement('div')); }

  document.getElementById('content').scrollTo({top:0, behavior:'smooth'});
}
</script>
</body>
</html>
