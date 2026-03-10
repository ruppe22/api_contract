# Repo Setup + Campaign Viewer Overlay CSS/Layout Fixes

## 1) Clone this repo into `/Users/dougruppert/Downloads/team_api_package`

Run these commands on your local machine (macOS terminal):

```bash
cd /Users/dougruppert/Downloads
git clone https://github.com/ruppe22/api_contract.git team_api_package
cd team_api_package
git remote -v
```

If `team_api_package` already exists and is already a git repo:

```bash
cd /Users/dougruppert/Downloads/team_api_package
git remote set-url origin https://github.com/ruppe22/api_contract.git
git fetch origin
git checkout main
git pull --rebase origin main
```

## 2) Keep local folder in sync with GitHub

### Pull latest changes
```bash
cd /Users/dougruppert/Downloads/team_api_package
git checkout main
git pull --rebase origin main
```

### Push your local updates
```bash
cd /Users/dougruppert/Downloads/team_api_package
git checkout -b chore/<short-change-name>
# edit files
git add .
git commit -m "Describe your change"
git push -u origin chore/<short-change-name>
```

## 3) Updated version of your bookmarklet overlay

This keeps your current viewer pattern, but fixes modal sizing/overflow behavior and CTA/header positioning by:

- using a responsive width clamp (`min(680px, calc(100vw - 16px))`),
- anchoring the dialog with `inset` rules so it never exceeds viewport width,
- separating header/body with a grid so controls stay aligned,
- using an internal scroll region for long content,
- switching action buttons to wrap on narrow widths.

### Drop-in bookmarklet replacement

```javascript
javascript:(function(){try{var d=(window.utag&&utag.data)?utag.data:{};var qp=(window.utag&&utag.qp)?utag.qp:{};function esc(x){return String(x==null?"":x).replace(/[&<>]/g,function(c){return {"&":"&amp;","<":"&lt;",">":"&gt;"}[c]})}function decPlus(s){if(!s)return"";s=s.replace(/\+/g," ");try{return decodeURIComponent(s)}catch(e){try{return unescape(s)}catch(_){return s}}}var qs=location.search||"";var allowed=new Set(["chl","clt","cpt","obj","geo","cry","lan","ptf","aud","fmt","pub","crn","cid","cpn","cat","crm","sku","mod","sub","apt","cde","ln"]);var lifePairs=[];if(qs){var q=qs.charAt(0)==="?"?qs.slice(1):qs;q.split("&").forEach(function(p){if(!p)return;var i=p.indexOf("=");var k=(i>=0?p.slice(0,i):p).toLowerCase();if(!allowed.has(k))return;var v=i>=0?p.slice(i+1):"";lifePairs.push([k,decPlus(v)])})}var stores={"qp.cp":d["qp.cp"]||"","utag.qp.cp":qp.cp||"","qp.csid":d["qp.csid"]||"","utag.qp.csid":qp.csid||""};var hasCP=!!((stores["qp.cp"]||stores["utag.qp.cp"]).length);var hasCSID=!!((stores["qp.csid"]||stores["utag.qp.csid"]).length);var hasLife=lifePairs.length>0;var mode=hasLife&&!hasCP&&!hasCSID?"Lifestyle":(hasCP&&!hasLife?"Legacy cp":(hasCSID&&!hasLife?"csid":((hasCP||hasCSID)&&hasLife?"Mixed":"Unknown")));var composed=lifePairs.map(function(p){return String(p[1]).trim().replace(/\s+/g,"")}).filter(Boolean).join("_");var old=document.getElementById("cpvBox");if(old)old.remove();var style=document.getElementById("cpvStyle");if(!style){style=document.createElement("style");style.id="cpvStyle";style.textContent="#cpvBox,#cpvBox *{box-sizing:border-box}#cpvBox{position:fixed;z-index:2147483646;right:8px;bottom:8px;left:auto;width:min(680px,calc(100vw - 16px));max-height:min(78vh,820px);display:grid;grid-template-rows:auto minmax(0,1fr);background:#fff;color:#111;border:1px solid #d8dbe2;border-radius:10px;box-shadow:0 8px 28px rgba(0,0,0,.24);font:12px/1.45 system-ui,Arial,sans-serif;overflow:hidden}#cpvHead{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:10px;border-bottom:1px solid #eceff3;background:#fff}#cpvHead strong{font-size:12px}#cpvActions{display:flex;gap:6px;flex-wrap:wrap;justify-content:flex-end}#cpvBody{padding:10px;overflow:auto;min-height:0}#cpvBox button{border:1px solid #d5dae1;background:#f7f8fa;padding:5px 9px;border-radius:6px;cursor:pointer;font:inherit;line-height:1.2}#cpvBox button:hover{background:#edf1f6}#cpvBox h4{margin:10px 0 6px}#cpvBox table{width:100%;border-collapse:collapse;table-layout:fixed}#cpvBox th,#cpvBox td{text-align:left;padding:4px;vertical-align:top;border-bottom:1px solid #f1f3f6}#cpvBox td{overflow-wrap:anywhere;word-break:break-word}#cpvBox code{display:block;padding:6px;border-radius:6px;background:#f7f8fa;overflow:auto}@media (max-width:600px){#cpvBox{left:8px;right:8px;width:auto;max-height:86vh}#cpvHead{align-items:flex-start;flex-direction:column}#cpvActions{width:100%;justify-content:stretch}#cpvActions button{flex:1 1 auto}}";document.head.appendChild(style)}var box=document.createElement("div");box.id="cpvBox";box.innerHTML='<div id="cpvHead"><strong>Campaign Parse Viewer</strong><div id="cpvActions"><button id="cpvCopy" type="button">Copy JSON</button><button id="cpvClose" type="button">Close</button></div></div><div id="cpvBody"></div>';document.body.appendChild(box);box.querySelector("#cpvClose").onclick=function(){box.remove()};function tbl(rows,title){var h='<h4>'+esc(title)+'</h4><table><thead><tr><th style="width:34%">Key</th><th>Value</th></tr></thead><tbody>';rows.forEach(function(r){h+='<tr><td>'+esc(r[0])+'</td><td style="white-space:pre-wrap">'+esc(r[1])+'</td></tr>'});h+="</tbody></table>";return h}var body='';body+='<div style="margin-bottom:8px"><b>Mode</b>: '+esc(mode)+'</div>';body+=tbl([["qp.cp",stores["qp.cp"]],["utag.qp.cp",stores["utag.qp.cp"]],["qp.csid",stores["qp.csid"]],["utag.qp.csid",stores["utag.qp.csid"]]],"Tealium CP/CSID stores");if(composed){body+='<div style="margin:8px 0"><b>URL-order compose preview</b> <small>(values only)</small><code>'+esc(composed)+'</code></div>'}if(lifePairs.length){body+=tbl(lifePairs.map(function(p){return[p[0],p[1]]}),"Lifestyle params in URL order")}if(stores["qp.cp"]||stores["utag.qp.cp"]){var cpVal=stores["qp.cp"]||stores["utag.qp.cp"];var parts=cpVal.split("_");body+=tbl(parts.map(function(v,i){return["["+i+"]",v]}),"cp breakdown by index")}if(window.utag&&utag.data){var keys=["chn","channel","campaign_id","campaign_name","campaign_type","campaign_platform","campaign_vendor","campaign_segment","campaign_categories","campaign_placement","campaign_subplacement","campaign_email_id","subscriber_id","cp.utag_main__ss"];body+=tbl(keys.map(function(k){return[k,utag.data[k]]}),"Key utag.data fields")}box.querySelector("#cpvBody").innerHTML=body;function buildJSON(){var o={mode:mode,stores:stores,url_order:lifePairs,compose_preview:composed,utag_data:{}};["chn","channel","campaign_id","campaign_name","campaign_type","campaign_platform","campaign_vendor","campaign_segment","campaign_categories","campaign_placement","campaign_subplacement","campaign_email_id","subscriber_id","cp.utag_main__ss","qp.cp","qp.csid"].forEach(function(k){o.utag_data[k]=d[k]});return JSON.stringify(o,null,2)}box.querySelector("#cpvCopy").onclick=function(){if(navigator.clipboard){navigator.clipboard.writeText(buildJSON())}}}catch(e){alert("Campaign viewer error: "+e)}})();
```

## 4) What changed in your code specifically

- Replaced inline `style.cssText` for the modal root with a reusable style block for cleaner responsive control.
- Added `#cpvBox` width clamp and viewport-safe offsets to stop mobile overflow.
- Changed modal layout to a two-row grid (`header + scroll body`) so buttons do not drift too low.
- Added `table-layout: fixed` plus `overflow-wrap: anywhere` to prevent long values from forcing horizontal overflow.
- On mobile (`max-width:600px`), made the box stretch between `left/right:8px` and stacked header/actions for stable layout.
