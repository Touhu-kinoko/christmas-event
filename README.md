
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WINTER GALLERY | Christmas 2026</title>

<style>
:root {
  --blue: #8dbbd5;
  --light-blue: #eaf5fb;
  --silver: #c9d8e2;
  --text: #526779;
  --white: #ffffff;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: "Yu Gothic", "Meiryo", sans-serif;
  color: var(--text);
  background: #f5faff;
  line-height: 1.8;
}

header {
  text-align: center;
  padding: 65px 20px 45px;
  background: linear-gradient(145deg, #fff, #dceef8);
  border-bottom: 1px solid var(--silver);
}

header h1 {
  color: #78a9c9;
  font-family: Georgia, serif;
  font-size: clamp(30px, 7vw, 52px);
  letter-spacing: 4px;
  margin: 0;
}

header p { margin: 8px 0; }

nav {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(255,255,255,.95);
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  border-bottom: 1px solid var(--silver);
}

nav a {
  color: #739bb6;
  text-decoration: none;
  padding: 13px 18px;
  font-size: 13px;
}

nav a:hover { background: var(--light-blue); }

main {
  max-width: 900px;
  margin: auto;
  padding: 25px 18px;
}

section {
  padding: 55px 0;
  scroll-margin-top: 55px;
}

h2 {
  text-align: center;
  color: #78a9c9;
  font-family: Georgia, serif;
  letter-spacing: 3px;
  border-bottom: 1px solid var(--silver);
  padding-bottom: 12px;
  margin-bottom: 28px;
}

.card {
  background: var(--white);
  border: 1px solid var(--silver);
  border-radius: 12px;
  padding: 22px;
  margin-bottom: 18px;
  box-shadow: 0 3px 12px rgba(100,140,170,.06);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 18px;
}

.profile img, .work img {
  width: 100%;
  border-radius: 8px;
  object-fit: cover;
}

.profile img { aspect-ratio: 1; }
.work img { aspect-ratio: 4 / 3; }

input, textarea {
  width: 100%;
  padding: 12px;
  margin: 7px 0 15px;
  border: 1px solid var(--silver);
  border-radius: 7px;
  font: inherit;
}

textarea { min-height: 110px; }

button {
  background: #91bcd5;
  color: white;
  border: none;
  padding: 12px 28px;
  border-radius: 25px;
  cursor: pointer;
  font: inherit;
}

button:hover { background: #719fbc; }

.comment {
  background: #f5faff;
  border-left: 3px solid #a7c9de;
  padding: 14px;
  margin: 12px 0;
  border-radius: 5px;
  overflow-wrap: anywhere;
}

.comment small {
  color: #91a7b7;
}

footer {
  text-align: center;
  padding: 35px 15px;
  background: #eaf3f9;
  color: #91a7b7;
  font-size: 12px;
}

@media(max-width:480px) {
  nav a { padding: 10px; font-size: 11px; }
  main { padding: 15px; }
}
</style>
</head>


<div class="card">
  <strong>VISITORS</strong>
  <span id="stats">読み込み中...</span>
</div>

<script data-goatcounter="https://touhukinoko.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>
<body>

<header>
  <p>❄ 2026 CHRISTMAS ONLINE EVENT ❄</p>
  <h1>Xmas.ZERO</h1>
  <p>Snowy Christmas Festival</p>
  <p>2026.12.16 - 12.25</p>
</header>

<nav>
  <a href="#home">HOME</a>
  <a href="#members">MEMBERS</a>
  <a href="#gallery">GALLERY</a>
  <a href="#guestbook">GUESTBOOK</a>
</nav>

<main>

<section id="home">
  <h2>WELCOME</h2>
  <div class="card">
    <p>
      ようこそ、WINTER GALLERYへ！<br>
      クリスマスをテーマにしたオンライン同人イベントです。
      参加者による作品展示や交流をお楽しみください。
    </p>
    <p><strong>開催期間：</strong>2026年12月16日～12月25日</p>
    <p><strong>参加費：</strong>無料</p>
  </div>

  <div class="card">
    <strong>VISITORS</strong>
    <p>ご来場ありがとうございます。</p>
    <div id="visitor-count">アクセス数は準備中です</div>
  </div>
</section>

<section id="members">
  <h2>MEMBERS</h2>
  <div class="grid">

    <div class="card profile">
      <img src="images/member01.jpg" alt="参加者画像">
      <h3>主催者A</h3>
      <p>紹介文をここに記載します。</p>
      <p><a href="#">SNS・作品ページ</a></p>
    </div>

    <div class="card profile">
      <img src="images/member02.jpg" alt="参加者画像">
      <h3>主催者B</h3>
      <p>紹介文をここに記載します。</p>
      <p><a href="#">SNS・作品ページ</a></p>
    </div>

  </div>
</section>

<section id="gallery">
  <h2>GALLERY</h2>
  <p>参加者によるクリスマス作品を展示しています。</p>

  <div class="grid">

    <div class="card work">
      <img src="images/work01.jpg" alt="作品01">
      <h3>作品タイトル01</h3>
      <p>作者：参加者A</p>
      <p>作品の説明文を記載します。</p>
      <a href="#">作品を見る</a>
    </div>

    <div class="card work">
      <img src="images/work02.jpg" alt="作品02">
      <h3>作品タイトル02</h3>
      <p>作者：参加者B</p>
      <p>作品の説明文を記載します。</p>
      <a href="#">作品を見る</a>
    </div>

  </div>
</section>

<section id="guestbook">
  <h2>GUESTBOOK</h2>
  <p>イベントの感想など、お気軽にコメントしてください。</p>

  <div class="card">
    <form id="comment-form">
      <label>お名前（ハンドルネーム）</label>
      <input id="name" maxlength="30" required
        placeholder="例：雪だるま">

      <label>コメント</label>
      <textarea id="message" maxlength="500" required
        placeholder="イベントの感想など"></textarea>

      <button type="submit">コメントを投稿する</button>
      <p id="status" aria-live="polite"></p>
    </form>
  </div>

  <h3>COMMENTS</h3>
  <div id="comments">
    コメントを読み込んでいます...
  </div>
</section>

</main>

<footer>
  <p>WINTER GALLERY 2026</p>
  <p>All Rights Reserved.</p>
</footer>

<!-- Supabase接続・コメント機能 -->
<script type="module">
import { createClient } from
'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';

const SUPABASE_URL = 'https://mpnzxqfoauugcuynoohb.supabase.coL';
const SUPABASE_ANON_KEY = 'sb_publishable_p2gd2XNzmfhVPRgaw9SFZQ_5zjT7rh_';

const supabase = createClient(
  SUPABASE_URL,
  SUPABASE_ANON_KEY
);

const list = document.getElementById('comments');
const form = document.getElementById('comment-form');
const status = document.getElementById('status');

async function loadComments() {
  const { data, error } = await supabase
    .from('comments')
    .select('id, name, message, created_at')
    .order('created_at', { ascending: false })
    .limit(100);

  if (error) {
    list.textContent = 'コメントを読み込めませんでした。';
    return;
  }

  list.replaceChildren();

  if (!data.length) {
    list.textContent = 'まだコメントはありません。';
    return;
  }

  data.forEach(item => {
    const article = document.createElement('article');
    article.className = 'comment';

    const name = document.createElement('strong');
    name.textContent = item.name;

    const message = document.createElement('p');
    message.textContent = item.message;

    const date = document.createElement('small');
    date.textContent =
      new Date(item.created_at).toLocaleString('ja-JP');

    article.append(name, message, date);
    list.append(article);
  });
}

form.addEventListener('submit', async (event) => {
  event.preventDefault();

  const name = document.getElementById('name').value.trim();
  const message = document.getElementById('message').value.trim();

  if (!name || !message) return;

  const button = form.querySelector('button');
  button.disabled = true;
  status.textContent = '投稿しています...';

  const { error } = await supabase
    .from('comments')
    .insert([{ name, message }]);

  button.disabled = false;

  if (error) {
    status.textContent = '投稿できませんでした。時間をおいて再度お試しください。';
    return;
  }

  form.reset();
  status.textContent = '投稿しました！';
  await loadComments();
});

// 新しい投稿をリアルタイムで反映
supabase
  .channel('public-comments')
  .on(
    'postgres_changes',
    { event: 'INSERT', schema: 'public', table: 'comments' },
    () => loadComments()
  )
  .subscribe();

loadComments();
</script>

</body>
</html>

