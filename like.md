### 1. 記事HTMLにボタンを追加

`$` 関数の中にある、次の箇所を探してください。

```js
let y="";if(v.length>0){y=`<div class='entry-tag'>${v.map(t=>`<a class='hashtag-pill' href='/search/label/${encodeURIComponent(t.term)}' rel='tag'>${t.term}</a>`).join("")}</div>`}
```

これを次のように置き換えます。固定ページ（`/p/`）ではボタンを表示しないようにしています。

```js
let y="";const isStaticPage=window.location.pathname.startsWith("/p/");const likeHtml=isStaticPage?"":`<div class='like-wrapper'><button class='heart-btn' type='button' aria-label='いいね' data-url='${window.location.href.split("?")[0]}'><svg viewBox='0 0 24 24' aria-hidden='true'><path d='M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z'/></svg></button><span class='like-count' data-count='0'></span></div>`;const tagHtml=v.length>0?`<div class='entry-tag'>${v.map(t=>`<a class='hashtag-pill' href='/search/label/${encodeURIComponent(t.term)}' rel='tag'>${t.term}</a>`).join("")}</div>`:"";if(tagHtml||likeHtml){y=`<div class='entry-tag-container'>${tagHtml}${likeHtml}</div>`}
```

### 2. CSS

`]]></b:skin>` の直前に追加してください。

```css
/* いいねボタン */
.entry-tag-container{display:flex;align-items:center;justify-content:space-between;gap:1rem;flex-wrap:wrap;margin:2rem 0;padding-top:1.5rem;border-top:1px solid var(--border)}
.entry-tag-container .entry-tag{margin:0;padding-top:0;border-top:none;flex:1;min-width:0}
.like-wrapper{display:inline-flex;align-items:center;gap:6px;margin-left:auto}
.heart-btn{display:inline-flex;align-items:center;justify-content:center;width:40px;height:40px;padding:0;border-radius:50%;border:1px solid var(--border);background:transparent;color:var(--text-muted);cursor:pointer;transition:color .2s,border-color .2s}
.heart-btn svg{width:20px;height:20px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;transition:fill .2s}
.heart-btn:disabled{opacity:1}
.heart-btn:hover:not(:disabled){color:#e0245e;border-color:#e0245e}
.heart-btn.liked{color:#e0245e;border-color:#e0245e;cursor:default}
.heart-btn.liked svg{fill:#e0245e}
.heart-btn.animate svg{animation:heartPop .6s ease}
.like-count{min-width:1ch;font-size:.9rem;font-weight:600;color:var(--text-muted)}
.like-count:empty{display:none}
@keyframes heartPop{0%{transform:scale(1)}30%{transform:scale(1.4)}60%{transform:scale(.9)}100%{transform:scale(1)}}
```

### 3. JavaScript（CDATA付き）

メインのスクリプトの後、`<button id='back-to-top'>` の前あたりに貼り付けてください。

元のコードからの主な変更点は次のとおりです。

- 一度いいねしたら `localStorage` に記録し、リロードしても押せない状態を維持します。
- `MutationObserver` の監視対象を `body` 全体から `#view-root` に絞り、debounceを入れています。
- 通信失敗時の処理を追加しています。

```html
<script>
//<![CDATA[
(function() {
  var GAS_URL = "ここにクライアントのGASウェブアプリURLを入れる";
  var LS_KEY = "mstrux-liked";

  function getLiked() {
    try { return JSON.parse(localStorage.getItem(LS_KEY) || "[]"); } catch (e) { return []; }
  }
  function saveLiked(url) {
    try {
      var a = getLiked();
      if (a.indexOf(url) < 0) { a.push(url); localStorage.setItem(LS_KEY, JSON.stringify(a)); }
    } catch (e) {}
  }
  function setCount(span, n) {
    n = parseInt(n) || 0;
    span.textContent = n > 0 ? n : "";
    span.setAttribute("data-count", n);
  }
  function setLiked(btn) {
    btn.classList.add("liked");
    btn.disabled = true;
    btn.setAttribute("aria-pressed", "true");
  }

  function initLikeButtons() {
    document.querySelectorAll(".heart-btn").forEach(function(btn) {
      if (btn.dataset.initialized) return;
      btn.dataset.initialized = "true";

      var url = btn.dataset.url;
      var wrapper = btn.closest(".like-wrapper");
      if (!wrapper) return;
      var countSpan = wrapper.querySelector(".like-count");

      if (getLiked().indexOf(url) >= 0) setLiked(btn);

      fetch(GAS_URL + "?titleURL=" + encodeURIComponent(url))
        .then(function(res) { return res.json(); })
        .then(function(data) { setCount(countSpan, data.likeCount); })
        .catch(function(err) { console.log("[like] count load failed", err); });

      btn.addEventListener("click", function() {
        if (btn.disabled) return;
        btn.disabled = true;
        fetch(GAS_URL, {
          method: "POST",
          body: new URLSearchParams({ titleURL: url })
        })
          .then(function(res) { return res.ok ? res.json() : Promise.reject("送信失敗"); })
          .then(function(data) {
            var current = parseInt(countSpan.getAttribute("data-count") || 0);
            setCount(countSpan, data && data.likeCount ? data.likeCount : current + 1);
            setLiked(btn);
            saveLiked(url);
            btn.classList.add("animate");
            setTimeout(function() { btn.classList.remove("animate"); }, 600);
          })
          .catch(function(err) {
            console.log(err);
            btn.disabled = false;
            alert("送信に失敗しました。時間をおいて再度お試しください。");
          });
      });
    });
  }

  function start() {
    initLikeButtons();
    var target = document.getElementById("view-root") || document.body;
    var timer;
    new MutationObserver(function() {
      clearTimeout(timer);
      timer = setTimeout(initLikeButtons, 100);
    }).observe(target, { childList: true, subtree: true });
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", start);
  } else {
    start();
  }
})();
//]]>
</script>
```

### 4. GAS側（クライアント用に新規作成）

先ほどのカスタム版のGAS URLは、あなた自身のスプレッドシートにつながっています。

クライアントの案件にそのまま使うと、いいね数があなたのシートに蓄積されてしまうため、クライアント側で新しく作成してもらうのが安全です。

スプレッドシートの「拡張機能 → Apps Script」に、次のコードを貼り付けてください。

```js
const SHEET_NAME = 'likes';

function getSheet_() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  return ss.getSheetByName(SHEET_NAME) || ss.insertSheet(SHEET_NAME);
}

function findRow_(sheet, url) {
  const last = sheet.getLastRow();
  if (last < 1) return -1;
  const vals = sheet.getRange(1, 1, last, 1).getValues();
  for (var i = 0; i < vals.length; i++) {
    if (vals[i][0] === url) return i + 1;
  }
  return -1;
}

function json_(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

function doGet(e) {
  const url = (e.parameter.titleURL || '').trim();
  let count = 0;
  if (url) {
    const sheet = getSheet_();
    const row = findRow_(sheet, url);
    if (row > 0) count = Number(sheet.getRange(row, 2).getValue()) || 0;
  }
  return json_({ likeCount: count });
}

function doPost(e) {
  const url = (e.parameter.titleURL || '').trim();
  if (!url) return json_({ error: 'no url' });

  const lock = LockService.getScriptLock();
  lock.waitLock(10000);
  try {
    const sheet = getSheet_();
    let row = findRow_(sheet, url);
    if (row < 0) {
      sheet.appendRow([url, 0]);
      row = sheet.getLastRow();
    }
    const next = (Number(sheet.getRange(row, 2).getValue()) || 0) + 1;
    sheet.getRange(row, 2).setValue(next);
    return json_({ likeCount: next });
  } finally {
    lock.release();
  }
}
```

#### ウェブアプリとしてデプロイ

コードを貼り付けたら、ウェブアプリとしてデプロイします。

設定は次のとおりです。

- **次のユーザーとして実行：** 自分
- **アクセスできるユーザー：** 全員

発行されたウェブアプリのURLを、上記JavaScriptの `GAS_URL` に設定してください。

なお、コードを修正した場合は、「新しいバージョン」を選択して再デプロイしないと変更内容が反映されません。
