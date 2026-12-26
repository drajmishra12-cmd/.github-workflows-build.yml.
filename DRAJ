name: Build APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: {distribution: temurin, java-version: '17'}
      - uses: gradle/actions/setup-gradle@v4
        with: {gradle-version: '8.7'}
      - name: Write the app
        run: |
          mkdir -p "$(dirname './settings.gradle')"
          cat > 'settings.gradle' <<'END_OF_FILE'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          END_OF_FILE
          mkdir -p "$(dirname './app/build.gradle')"
          cat > 'app/build.gradle' <<'END_OF_FILE'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
            namespace 'com.mishra.pdfeditor'
            compileSdk 34
            defaultConfig { applicationId 'com.mishra.pdfeditor'; minSdk 29; targetSdk 34; versionCode 1; versionName '1.0' }
          }
          END_OF_FILE
          mkdir -p "$(dirname './app/src/main/AndroidManifest.xml')"
          cat > 'app/src/main/AndroidManifest.xml' <<'END_OF_FILE'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <application android:label="PDF Editor by Mishra" android:theme="@android:style/Theme.DeviceDefault.NoActionBar">
              <activity android:name=".MainActivity" android:exported="true" android:configChanges="orientation|screenSize|keyboardHidden|uiMode">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          END_OF_FILE
          mkdir -p "$(dirname './app/src/main/java/com/mishra/pdfeditor/MainActivity.java')"
          cat > 'app/src/main/java/com/mishra/pdfeditor/MainActivity.java' <<'END_OF_FILE'
          package com.mishra.pdfeditor;
          import android.app.Activity;
          import android.content.*;
          import android.net.Uri;
          import android.os.*;
          import android.provider.MediaStore;
          import android.util.Base64;
          import android.webkit.*;
          import java.io.OutputStream;

          public class MainActivity extends Activity {
            private ValueCallback<Uri[]> chooser;

            @Override protected void onCreate(Bundle b) {
              super.onCreate(b);
              WebView w = new WebView(this);
              w.getSettings().setJavaScriptEnabled(true);
              w.addJavascriptInterface(this, "Android");
              w.setWebChromeClient(new WebChromeClient() {
                @Override public boolean onShowFileChooser(WebView v, ValueCallback<Uri[]> cb, FileChooserParams p) {
                  if (chooser != null) chooser.onReceiveValue(null);
                  chooser = cb;
                  startActivityForResult(p.createIntent(), 1);
                  return true;
                }
              });
              w.loadUrl("file:///android_asset/index.html");
              setContentView(w);
            }

            @Override protected void onActivityResult(int req, int res, Intent data) {
              if (req == 1 && chooser != null) {
                chooser.onReceiveValue(WebChromeClient.FileChooserParams.parseResult(res, data));
                chooser = null;
              }
            }

            @JavascriptInterface public boolean save(String base64, String name) {
              try {
                ContentValues v = new ContentValues();
                v.put(MediaStore.Downloads.DISPLAY_NAME, name);
                v.put(MediaStore.Downloads.MIME_TYPE, "application/pdf");
                Uri u = getContentResolver().insert(MediaStore.Downloads.EXTERNAL_CONTENT_URI, v);
                try (OutputStream o = getContentResolver().openOutputStream(u)) {
                  o.write(Base64.decode(base64, Base64.DEFAULT));
                }
                return true;
              } catch (Exception e) {
                return false;
              }
            }
          }
          END_OF_FILE
          mkdir -p "$(dirname './app/src/main/assets/index.html')"
          cat > 'app/src/main/assets/index.html' <<'END_OF_FILE'
          <!doctype html><meta charset="utf-8">
          <title>PDF Editor by Mishra</title>
          <meta name="claude:search" content="A mobile PDF editor: open a PDF, replace or add text, erase, draw or sign, insert pictures, delete pages and save a copy with no watermark. Dark green toolbar at the bottom, one page at a time.">
          <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
          <style>
          :root{color-scheme:light;--bg:#dfe5e2;--bar:#12483b;--ink:#10201b;--on:#fff;--hi:#ffd43b;--card:#fff;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
          @media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#111a17;--ink:#e6efeb;--card:#1c2925}}
          :root[data-theme=dark]{color-scheme:dark;--bg:#111a17;--ink:#e6efeb;--card:#1c2925}
          *{box-sizing:border-box}html,body{height:100%;margin:0}
          body{display:flex;flex-direction:column;background:var(--bg);color:var(--ink);font:15px system-ui,sans-serif}
          header,nav{display:flex;gap:6px;align-items:center;padding:8px;background:var(--bar);color:var(--on)}
          header b{margin-right:auto}
          button,.btn{font:inherit;border:0;border-radius:8px;padding:10px 12px;background:#ffffff22;color:inherit;white-space:nowrap}
          button.on,.go{background:var(--hi);color:#10201b}
          :focus-visible{outline:3px solid var(--hi)}
          nav{overflow-x:auto;flex-shrink:0}
          main{flex:1;overflow:auto;padding:10px;min-height:0}
          #stage{position:relative;margin:auto;width:max-content}
          #stage canvas{display:block}#top{position:absolute;inset:0}
          #msg{text-align:center;padding:24px}
          dialog{width:min(92vw,420px);border:0;border-radius:12px;background:var(--card);color:var(--ink)}
          textarea,input[type=number]{width:100%;font:inherit;padding:8px;margin:6px 0}
          dialog button{background:#8883}dialog .go{background:var(--hi)}
          </style>
          <header><b>PDF Editor by Mishra</b><label class="btn">Open<input id="file" type="file" accept="application/pdf" hidden></label><button id="save" class="go">Save PDF</button></header>
          <nav><button id="prev" aria-label="Previous page">‹</button><span id="num">0/0</span><button id="next" aria-label="Next page">›</button><button id="zout">Zoom −</button><button id="zin">Zoom +</button><button id="del">Delete page</button><input id="color" type="color" value="#000000" aria-label="Colour"></nav>
          <main><div id="msg">Tap <b>Open</b> to choose a PDF. It is edited on your phone.</div><div id="stage"><canvas id="base"></canvas><canvas id="top"></canvas></div></main>
          <nav id="tools"><button data-t="move" class="on">Scroll</button><button data-t="edit">Edit text</button><button data-t="add">Add text</button><button data-t="erase">Erase</button><button data-t="draw">Draw / Sign</button><label class="btn">Picture<input id="img" type="file" accept="image/png,image/jpeg" hidden></label><button id="undo">Undo</button></nav>
          <dialog id="dlg"><label>Text<textarea id="txt" rows="3"></textarea></label><label>Size<input id="size" type="number" min="4" max="200"></label><button id="ok" class="go">Apply</button> <button id="no">Cancel</button></dialog>
          <script src="pdf.worker.min.js"></script>
          <script src="pdf.min.js"></script>
          <script src="pdf-lib.min.js"></script>
          <script>
          const $=i=>document.getElementById(i),base=$('base'),top_=$('top');
          let bytes,doc,n=1,zoom=1,tool='move',edits={},gone=new Set(),history=[],view,texts=[],drag,name='document.pdf',job=0;
          const say=t=>{$('msg').textContent=t;$('msg').hidden=!t};
          function paint(c,list){for(const e of list){
           if(e.k==='box'){c.fillStyle=e.c;c.fillRect(e.x,e.y,e.w,e.h)}
           if(e.k==='text'){c.fillStyle=e.c;c.font=e.s+'px sans-serif';e.t.split('\n').forEach((l,i)=>c.fillText(l,e.x,e.y+i*e.s*1.2))}
           if(e.k==='line'){c.strokeStyle=e.c;c.lineWidth=2;c.lineCap=c.lineJoin='round';c.beginPath();e.p.forEach(([x,y],i)=>i?c.lineTo(x,y):c.moveTo(x,y));c.stroke()}
           if(e.k==='img')c.drawImage(e.i,e.x,e.y,e.w,e.h)}}
          function redraw(){const c=top_.getContext('2d'),r=top_.width/view.width;c.setTransform(r,0,0,r,0,0);c.clearRect(0,0,view.width,view.height);paint(c,edits[n]||[]);
           if(gone.has(n)){c.fillStyle='#c0392b99';c.fillRect(0,0,view.width,view.height)}}
          async function show(){if(!doc)return;const id=++job,page=await doc.getPage(n),v=page.getViewport({scale:1}),fit=(document.querySelector('main').clientWidth-20)/v.width*zoom,d=Math.min(devicePixelRatio||1,2);
           const tmp=document.createElement('canvas');tmp.width=v.width*fit*d;tmp.height=v.height*fit*d;
           await page.render({canvasContext:tmp.getContext('2d'),viewport:page.getViewport({scale:fit*d})}).promise;
           const tc=await page.getTextContent();if(id!==job)return;view=v;texts=tc.items.filter(i=>i.str.trim());
           for(const c of[base,top_]){c.width=tmp.width;c.height=tmp.height;c.style.width=v.width*fit+'px';c.style.height=v.height*fit+'px'}
           base.getContext('2d').drawImage(tmp,0,0);$('num').textContent=n+'/'+doc.numPages;$('del').textContent=gone.has(n)?'Restore page':'Delete page';redraw()}
          $('file').onchange=async ev=>{const f=ev.target.files[0];if(!f)return;say('Opening…');try{
           const b=new Uint8Array(await f.arrayBuffer());await PDFLib.PDFDocument.load(b.slice());
           doc=await pdfjsLib.getDocument({data:b.slice(),isEvalSupported:false}).promise;bytes=b;name=f.name;n=1;zoom=1;edits={};history=[];gone=new Set();say('');show()
          }catch(e){say('This file could not be opened. It may be damaged or password protected. Remove the password, then try again.')}ev.target.value=''};
          const add=e=>{(edits[n]=edits[n]||[]).push(e);history.push(n);redraw()};
          function ask(t,s){return new Promise(res=>{const d=$('dlg');$('txt').value=t;$('size').value=Math.round(s);const end=v=>{d.close();res(v)};$('ok').onclick=()=>end({t:$('txt').value,s:+$('size').value||12});$('no').onclick=()=>end(null);d.oncancel=()=>res(null);d.showModal()})}
          const pos=ev=>{const r=top_.getBoundingClientRect();return[(ev.clientX-r.left)*view.width/r.width,(ev.clientY-r.top)*view.height/r.height]};
          top_.onpointerdown=async ev=>{if(!doc||tool==='move')return;const[x,y]=pos(ev),c=$('color').value;
           if(tool==='add'){const a=await ask('',14);if(a&&a.t)add({k:'text',x,y,c,...a})}
           else if(tool==='edit'){
            const hit=texts.map(i=>{const m=pdfjsLib.Util.transform(view.transform,i.transform);return{t:i.str,x:m[4],y:m[5],w:i.width,s:Math.hypot(m[2],m[3])}}).find(h=>x>=h.x&&x<=h.x+h.w&&y>=h.y-h.s&&y<=h.y+h.s*.3);
            if(!hit)return alertBox('No editable text there. For scanned pages, use Erase and then Add text.');
            const a=await ask(hit.t,hit.s);if(!a)return;const r=base.width/view.width,p=base.getContext('2d').getImageData(Math.max(0,(hit.x-2)*r),Math.max(0,(hit.y-hit.s)*r),1,1).data;
            add({k:'box',x:hit.x-1,y:hit.y-hit.s,w:hit.w+2,h:hit.s*1.3,c:`rgb(${p[0]},${p[1]},${p[2]})`});add({k:'text',x:hit.x,y:hit.y,c,...a});history.splice(-2,2,[n,2])}
           else{top_.setPointerCapture(ev.pointerId);drag=tool==='draw'?{k:'line',c,p:[[x,y]]}:{k:'box',c:'#ffffff',x,y,w:0,h:0,x0:x,y0:y};add(drag)}};
          top_.onpointermove=ev=>{if(!drag)return;const[x,y]=pos(ev);if(drag.k==='line')drag.p.push([x,y]);else{drag.x=Math.min(x,drag.x0);drag.y=Math.min(y,drag.y0);drag.w=Math.abs(x-drag.x0);drag.h=Math.abs(y-drag.y0)}redraw()};
          top_.onpointerup=top_.onpointercancel=()=>drag=null;
          function alertBox(t){say(t);setTimeout(()=>say(''),4000)}
          $('tools').onclick=ev=>{const t=ev.target.dataset.t;if(!t)return;tool=t;top_.style.touchAction=t==='move'?'auto':'none';document.querySelectorAll('[data-t]').forEach(b=>b.classList.toggle('on',b===ev.target))};
          $('img').onchange=ev=>{const f=ev.target.files[0];if(!f||!doc)return;const i=new Image();i.onload=()=>{const w=view.width/2;add({k:'img',i,x:w/2,y:view.height/3,w,h:w*i.height/i.width})};i.src=URL.createObjectURL(f);ev.target.value=''};
          $('undo').onclick=()=>{let h=history.pop();if(h===undefined)return;const[p,c]=Array.isArray(h)?h:[h,1];edits[p].splice(-c);n=p;show()};
          const go=d=>{if(doc){n=Math.min(doc.numPages,Math.max(1,n+d));show()}};
          $('prev').onclick=()=>go(-1);$('next').onclick=()=>go(1);
          $('zin').onclick=()=>{zoom=Math.min(3,zoom+.25);show()};$('zout').onclick=()=>{zoom=Math.max(.5,zoom-.25);show()};
          $('del').onclick=()=>{if(!doc)return;gone.has(n)?gone.delete(n):gone.add(n);show()};
          const dl=window.claude?.use?window.claude.use('downloads'):null;
          $('save').onclick=async()=>{if(!doc)return alertBox('Open a PDF first.');if(gone.size===doc.numPages)return alertBox('Keep at least one page.');say('Saving…');try{
           const out=await PDFLib.PDFDocument.load(bytes.slice());
           for(const[k,list]of Object.entries(edits)){if(!list.length||gone.has(+k))continue;const v=(await doc.getPage(+k)).getViewport({scale:1}),s=Math.min(3,4000/Math.max(v.width,v.height)),c=document.createElement('canvas');c.width=v.width*s;c.height=v.height*s;const g=c.getContext('2d');g.scale(s,s);paint(g,list);
            const png=await out.embedPng(c.toDataURL()),[x,y]=v.convertToPdfPoint(0,v.height);out.getPage(k-1).drawImage(png,{x,y,width:v.width,height:v.height,rotate:PDFLib.degrees(v.rotation)})}
           [...gone].sort((a,b)=>b-a).forEach(p=>out.removePage(p-1));
           const data=new Blob([await out.save()],{type:'application/pdf'}),filename=name.replace(/\.pdf$/i,'')+'-edited.pdf';
           if(window.Android){const u=await new Promise(r=>{const f=new FileReader();f.onload=()=>r(f.result);f.readAsDataURL(data)});if(!Android.save(u.split(',')[1],filename))throw 0;return alertBox('Saved to Downloads: '+filename)}if(window.claude?.use){const d=await dl;if(!d)throw 0;await d.save({filename,data})}else{const a=document.createElement('a');a.href=URL.createObjectURL(data);a.download=filename;a.click()}say('')
          }catch(e){alertBox('The PDF was not saved. Tap Save PDF to try again.')}};
          </script>
          END_OF_FILE
          curl -fsSL -o app/src/main/assets/pdf.worker.min.js https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js
          curl -fsSL -o app/src/main/assets/pdf.min.js https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js
          curl -fsSL -o app/src/main/assets/pdf-lib.min.js https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js
      - run: gradle :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: PDF-Editor-APK
          path: app/build/outputs/apk/debug/app-debug.apk
