<!doctype html>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Yuki Levels List</title>
<meta name="claude:search" content="Yuki Levels List: lista classificada de níveis de Geometry Dash, estilo Pointercrate. Tem filtros por tipo, recordes com vídeo em cada nível, classificação de jogadores por pontos, perfis de jogador, página de regras, envio de níveis e recordes com revisão por moderadores, login com Discord ou email, tema claro e escuro e português/inglês. Em modo demonstração usa dados de exemplo.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Space+Grotesk:wght@500;700&display=swap">
<style>
  /* Layout: título com tema e login, barra de ações, navegação (níveis, jogadores, regras) e uma vista de cada vez no mesmo ecrã */
  :root {
    --bg: #f2f4f8;
    --surface: #ffffff;
    --surface-2: #e9edf4;
    --fg: #121722;
    --muted: #5a6475;
    --line: #d5dbe6;
    --accent: #0b64c9;
    --on-accent: #ffffff;
    --good: #0b7a4b;
    --bad: #b3261e;
    --classic: #b4460f;
    --platform: #0b7a4b;
    --challenge: #7a3ab8;
    --font-display: "Space Grotesk", system-ui, sans-serif;
    --font-body: "Inter", system-ui, sans-serif;
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #0d1017; --surface: #161b25; --surface-2: #1f2633; --fg: #e8ecf4;
      --muted: #97a2b6; --line: #2a3345; --accent: #5ba6ff; --on-accent: #07111f;
      --good: #52d79a; --bad: #ff8a80;
      --classic: #ff9a62; --platform: #52d79a; --challenge: #c79bff;
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"] {
    --bg: #0d1017; --surface: #161b25; --surface-2: #1f2633; --fg: #e8ecf4;
    --muted: #97a2b6; --line: #2a3345; --accent: #5ba6ff; --on-accent: #07111f;
    --good: #52d79a; --bad: #ff8a80;
    --classic: #ff9a62; --platform: #52d79a; --challenge: #c79bff;
    color-scheme: dark;
  }
  * { box-sizing: border-box; }
  [hidden] { display: none !important; }
  body {
    margin: 0;
    background: var(--bg); color: var(--fg);
    font-family: var(--font-body); font-size: 15px; line-height: 1.5;
    padding-block: 0 48px;
    padding-left: max(16px, env(safe-area-inset-left, 0px));
    padding-right: max(16px, env(safe-area-inset-right, 0px));
  }
  body::before { content: ""; position: fixed; inset: 0 0 auto; height: env(safe-area-inset-top, 0px); z-index: 10; background: var(--bg); }
  .wrap { max-width: 860px; margin: 0 auto; }
  header { padding: 32px 0 16px; display: grid; gap: 12px; }
  .top { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
  .top-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
  h1 { font-family: var(--font-display); font-weight: 700; font-size: clamp(1.9rem, 6vw, 2.8rem); line-height: 1.05; margin: 0; text-wrap: balance; letter-spacing: -0.02em; }
  h2 { font-family: var(--font-display); font-size: 1.5rem; margin: 0 0 4px; text-wrap: balance; }
  h3 { font-family: var(--font-display); font-size: 1.1rem; margin: 22px 0 6px; }
  .sub { color: var(--muted); margin: 6px 0 0; max-width: 52ch; }
  .head-side { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 8px 16px; }
  .head-row { display: flex; flex-wrap: wrap; gap: 8px; }
  .count { font-family: var(--font-display); color: var(--muted); font-size: 0.95rem; font-variant-numeric: tabular-nums; }
  .lang { display: inline-flex; border: 1px solid var(--line); border-radius: 8px; overflow: hidden; background: var(--surface); }
  .lang button { font: inherit; font-weight: 600; font-size: 0.85rem; min-height: 40px; min-width: 44px; padding: 0 12px; border: 0; background: transparent; color: var(--fg); cursor: pointer; }
  .lang button[aria-pressed="true"] { background: var(--accent); color: var(--on-accent); }
  .btn, .btn-ghost { font: inherit; display: inline-flex; align-items: center; justify-content: center; min-height: 40px; padding: 0 14px; border-radius: 8px; font-weight: 600; text-decoration: none; cursor: pointer; border: 1px solid var(--accent); }
  .btn { background: var(--accent); color: var(--on-accent); }
  .btn-ghost { background: var(--surface); color: var(--fg); border-color: var(--line); }
  .btn:disabled, .btn-ghost:disabled { opacity: .6; cursor: default; }
  .btn-sq { min-width: 40px; padding: 0; }
  .btn-m { min-width: 40px; padding: 0 10px; font-family: var(--font-display); font-weight: 700; font-size: 1.05rem; }
  .btn-ok { background: var(--good); border-color: var(--good); color: var(--bg); }
  .btn-no { background: transparent; border-color: var(--bad); color: var(--bad); }
  .btn-sm { min-height: 34px; padding: 0 10px; font-size: 0.85rem; }
  .linkbtn { font: inherit; background: none; border: 0; padding: 0; color: var(--accent); cursor: pointer; text-decoration: underline; text-underline-offset: 2px; text-align: left; overflow-wrap: anywhere; }
  .navbar { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 14px; padding-bottom: 12px; border-bottom: 1px solid var(--line); }
  .note { background: var(--surface-2); border: 1px solid var(--line); border-radius: 8px; padding: 10px 14px; color: var(--muted); font-size: 0.9rem; margin-bottom: 16px; }
  .controls { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 18px; position: sticky; top: env(safe-area-inset-top, 0px); background: var(--bg); padding: 10px 0; z-index: 5; }
  .tabs { display: flex; flex-wrap: wrap; gap: 6px; }
  .tab, .search, .field input, .field select, .field textarea, .pos input { font: inherit; border: 1px solid var(--line); background: var(--surface); color: var(--fg); border-radius: 8px; min-height: 40px; }
  .tab { padding: 0 14px; cursor: pointer; font-weight: 500; }
  .tab[aria-pressed="true"] { background: var(--accent); color: var(--on-accent); border-color: var(--accent); }
  button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible, summary:focus-visible, a:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
  .search { flex: 1 1 200px; min-width: 0; padding: 0 12px; }
  ol { list-style: none; margin: 0; padding: 0; display: grid; gap: 10px; }
  details, .card { background: var(--surface); border: 1px solid var(--line); border-radius: 10px; overflow: hidden; }
  summary { list-style: none; cursor: pointer; display: grid; grid-template-columns: auto minmax(0, 1fr) auto; gap: 14px; align-items: center; padding: 12px 14px; }
  summary::-webkit-details-marker { display: none; }
  .rank { font-family: var(--font-display); font-weight: 700; font-size: 1.7rem; min-width: 2.4ch; text-align: center; font-variant-numeric: tabular-nums; color: var(--accent); }
  .title { font-family: var(--font-display); font-weight: 700; font-size: 1.15rem; overflow-wrap: anywhere; }
  .by { color: var(--muted); font-size: 0.88rem; overflow-wrap: anywhere; }
  .badge { font-size: 0.78rem; font-weight: 600; padding: 3px 9px; border-radius: 999px; border: 1px solid currentColor; white-space: nowrap; }
  .t-classic { color: var(--classic); } .t-platform { color: var(--platform); } .t-challenge { color: var(--challenge); }
  .detail { border-top: 1px solid var(--line); padding: 14px; display: grid; gap: 12px; }
  .detail p { margin: 0; max-width: 65ch; }
  dl { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 12px; margin: 0; }
  dt { font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); }
  dd { margin: 2px 0 0; font-weight: 500; overflow-wrap: anywhere; font-variant-numeric: tabular-nums; }
  .tag-ex { font-size: 0.75rem; color: var(--muted); }
  .empty { padding: 32px 0; text-align: center; color: var(--muted); }
  .pend { padding: 14px; display: grid; gap: 12px; }
  .pend-head { display: flex; flex-wrap: wrap; gap: 8px 12px; align-items: baseline; justify-content: space-between; }
  .actions { display: flex; flex-wrap: wrap; gap: 8px; align-items: end; }
  .pos { display: grid; gap: 2px; font-size: 0.75rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.06em; }
  .pos input { width: 88px; padding: 0 10px; background: var(--bg); text-transform: none; letter-spacing: 0; }
  .links { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
  .recs { border-top: 1px solid var(--line); padding-top: 12px; display: grid; gap: 8px; }
  .recs h4 { margin: 0; font-family: var(--font-display); font-size: 0.95rem; }
  .rec { display: flex; flex-wrap: wrap; gap: 4px 12px; align-items: center; }
  .rec .pct { font-variant-numeric: tabular-nums; color: var(--muted); font-size: 0.88rem; min-width: 4ch; }
  .lbrow { display: grid; grid-template-columns: 3.4ch minmax(0, 1fr) auto auto; gap: 12px; align-items: center; padding: 10px 14px; background: var(--surface); border: 1px solid var(--line); border-radius: 10px; }
  .lbrow .n { font-family: var(--font-display); font-weight: 700; color: var(--accent); font-variant-numeric: tabular-nums; }
  .lbrow .p { font-weight: 600; font-variant-numeric: tabular-nums; }
  .lbrow .c { color: var(--muted); font-size: 0.85rem; font-variant-numeric: tabular-nums; white-space: nowrap; }
  .plist { display: grid; gap: 6px; margin: 0; padding: 0; list-style: none; }
  .plist li { display: flex; flex-wrap: wrap; gap: 4px 12px; align-items: baseline; }
  .plist .r { font-family: var(--font-display); font-weight: 700; color: var(--accent); min-width: 3ch; font-variant-numeric: tabular-nums; }
  .plist .pt { color: var(--muted); font-size: 0.85rem; font-variant-numeric: tabular-nums; }
  ul.rules { margin: 0; padding-left: 1.2em; display: grid; gap: 6px; max-width: 68ch; }
  .codeblock { background: var(--surface-2); border: 1px solid var(--line); border-radius: 8px; padding: 12px 14px; overflow-x: auto; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.82rem; line-height: 1.6; margin: 8px 0; white-space: pre; }
  form { display: grid; gap: 14px; max-width: 560px; }
  .field { display: grid; gap: 4px; }
  .field label { font-weight: 500; font-size: 0.9rem; }
  .field input, .field select, .field textarea { width: 100%; padding: 8px 12px; }
  .field textarea { min-height: 96px; resize: vertical; }
  .hint { color: var(--muted); font-size: 0.8rem; }
  .err { color: var(--bad); font-size: 0.85rem; min-height: 1.2em; margin: 0; }
  .ok-msg { background: var(--surface-2); border: 1px solid var(--good); color: var(--fg); border-radius: 8px; padding: 10px 14px; }
  .dc-row { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; margin-bottom: 18px; }
  .ou { color: var(--muted); font-size: 0.85rem; margin: 0 0 14px; }
  .login-box { max-width: 560px; }
  @media (max-width: 480px) {
    summary { grid-template-columns: auto minmax(0, 1fr); }
    .badge { grid-column: 2; justify-self: start; }
    .lbrow { grid-template-columns: 3.4ch minmax(0, 1fr) auto; }
    .lbrow .c { grid-column: 2 / 4; }
  }
  @media (prefers-reduced-motion: no-preference) { details { transition: border-color .15s; } details:hover { border-color: var(--accent); } }
</style>

<div class="wrap">
  <header>
    <div class="top">
      <h1 id="h1"></h1>
      <div class="top-actions">
        <button type="button" class="btn-ghost btn-sq" id="bTema">
          <svg width="20" height="20" viewBox="0 0 24 24" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4.2" fill="currentColor"/><path d="M12 2.5v2.4M12 19.1v2.4M2.5 12h2.4M19.1 12h2.4M5.3 5.3l1.7 1.7M17 17l1.7 1.7M5.3 18.7L7 17M17 7l1.7-1.7"/></svg>
        </button>
        <button type="button" class="btn-ghost" id="bLogin"></button>
      </div>
    </div>
    <p class="sub" id="sub"></p>
    <div class="head-side">
      <div class="head-row">
        <button type="button" class="btn-ghost btn-m" id="bMod">M</button>
        <button type="button" class="btn" id="bEnviar"></button>
        <button type="button" class="btn-ghost" id="bRecorde"></button>
        <div class="lang" role="group" aria-label="Idioma / Language" id="lang"></div>
      </div>
      <div class="count" id="count" aria-live="polite"></div>
    </div>
  </header>

  <nav class="navbar" id="nav"></nav>

  <p class="note" id="note"></p>
  <p class="note" id="aviso" role="alert" hidden></p>

  <!-- Vista: lista de níveis -->
  <section id="vLista">
    <div class="controls">
      <div class="tabs" role="group" id="tabs"></div>
      <input class="search" id="q" type="search">
    </div>
    <ol id="list"></ol>
    <p class="empty" id="empty" hidden></p>
  </section>

  <!-- Vista: classificação de jogadores -->
  <section id="vJog" hidden>
    <h2 id="jogTitulo"></h2>
    <p class="sub" id="jogSub" style="margin-bottom:12px"></p>
    <div class="controls">
      <input class="search" id="qJog" type="search">
    </div>
    <ol id="jogLista"></ol>
    <p class="empty" id="jogVazio" hidden></p>
  </section>

  <!-- Vista: perfil de jogador -->
  <section id="vPerfil" hidden>
    <button type="button" class="btn-ghost" id="voltarPerfil"></button>
    <div id="perfilCorpo" style="margin-top:16px"></div>
  </section>

  <!-- Vista: regras e API -->
  <section id="vRegras" hidden>
    <h2 id="regrasTitulo"></h2>
    <p class="sub" id="regrasSub"></p>
    <div id="regrasCorpo"></div>
  </section>

  <!-- Vista: enviar nível -->
  <section id="vEnviar" hidden>
    <button type="button" class="btn-ghost" id="voltar1"></button>
    <h2 id="envTitulo" style="margin-top:16px"></h2>
    <p class="sub" id="envSub" style="margin-bottom:16px"></p>
    <form id="form" novalidate>
      <div class="field"><label for="f-nome" id="l-nome"></label><input id="f-nome" type="text" maxlength="80" autocomplete="off"></div>
      <div class="field"><label for="f-criadores" id="l-criadores"></label><input id="f-criadores" type="text" maxlength="120" autocomplete="off"></div>
      <div class="field"><label for="f-verificador" id="l-verificador"></label><input id="f-verificador" type="text" maxlength="60" autocomplete="off"></div>
      <div class="field"><label for="f-tipo" id="l-tipo"></label><select id="f-tipo"></select></div>
      <div class="field"><label for="f-id" id="l-id"></label><input id="f-id" type="text" inputmode="numeric" maxlength="10" autocomplete="off"></div>
      <div class="field"><label for="f-showcase" id="l-showcase"></label><input id="f-showcase" type="url" placeholder="https://www.youtube.com/..." autocomplete="off"><span class="hint" id="h-showcase"></span></div>
      <div class="field"><label for="f-desc" id="l-desc"></label><textarea id="f-desc" maxlength="500"></textarea></div>
      <p class="err" id="erro" role="alert"></p>
      <div><button type="submit" class="btn" id="bSubmit"></button></div>
    </form>
    <p class="ok-msg" id="okMsg" hidden></p>
  </section>

  <!-- Vista: enviar recorde -->
  <section id="vRecorde" hidden>
    <button type="button" class="btn-ghost" id="voltarRec"></button>
    <h2 id="recTitulo" style="margin-top:16px"></h2>
    <p class="sub" id="recSub" style="margin-bottom:16px"></p>
    <form id="recForm" novalidate>
      <div class="field"><label for="r-nivel" id="lr-nivel"></label><select id="r-nivel"></select></div>
      <div class="field"><label for="r-jogador" id="lr-jogador"></label><input id="r-jogador" type="text" maxlength="40" autocomplete="off"></div>
      <div class="field"><label for="r-prog" id="lr-prog"></label><input id="r-prog" type="number" min="1" max="100" step="1" value="100" inputmode="numeric"></div>
      <div class="field"><label for="r-video" id="lr-video"></label><input id="r-video" type="url" placeholder="https://www.youtube.com/..." autocomplete="off"><span class="hint" id="hr-video"></span></div>
      <div class="field"><label for="r-raw" id="lr-raw"></label><input id="r-raw" type="url" placeholder="https://drive.google.com/..." autocomplete="off"><span class="hint" id="hr-raw"></span></div>
      <div class="field"><label for="r-notas" id="lr-notas"></label><textarea id="r-notas" maxlength="300"></textarea></div>
      <p class="err" id="recErro" role="alert"></p>
      <div><button type="submit" class="btn" id="bRecSubmit"></button></div>
    </form>
    <p class="ok-msg" id="recOk" hidden></p>
  </section>

  <!-- Vista: login (Discord ou email e senha) -->
  <section id="vLogin" hidden>
    <button type="button" class="btn-ghost" id="voltar3"></button>
    <h2 id="loginTitulo" style="margin-top:16px"></h2>
    <p class="sub" id="loginSub" style="margin-bottom:16px"></p>
    <p class="ok-msg login-box" id="loginInfo" hidden style="margin-bottom:12px"></p>

    <div class="login-box" id="loginCorpo">
      <div class="dc-row">
        <button type="button" class="btn btn-m" id="bDiscord" style="min-width:72px;min-height:48px"></button>
        <span class="hint" id="dcHint"></span>
      </div>
      <p class="ou" id="ou"></p>
      <form id="loginForm" novalidate>
        <div class="field"><label for="l-email" id="lb-email"></label><input id="l-email" type="email" autocomplete="email" maxlength="120"></div>
        <div class="field"><label for="l-senha" id="lb-senha"></label><input id="l-senha" type="password" autocomplete="current-password" maxlength="72"><span class="hint" id="h-senha"></span></div>
        <div class="field" id="fConfirma" hidden><label for="l-senha2" id="lb-senha2"></label><input id="l-senha2" type="password" autocomplete="new-password" maxlength="72"></div>
        <p class="err" id="loginErro" role="alert"></p>
        <div style="display:flex;flex-wrap:wrap;gap:10px;align-items:center">
          <button type="submit" class="btn" id="bLoginSubmit"></button>
          <button type="button" class="btn-ghost" id="bModo"></button>
        </div>
      </form>
    </div>

    <div class="ok-msg login-box" id="ativacao" hidden>
      <p id="ativTexto" style="margin:0 0 12px"></p>
      <div style="display:flex;flex-wrap:wrap;gap:10px">
        <button type="button" class="btn" id="bAtivar" hidden></button>
        <button type="button" class="btn-ghost" id="bAtivVoltar"></button>
      </div>
      <p class="hint" id="ativDemo" style="margin:10px 0 0" hidden></p>
    </div>
  </section>

  <!-- Vista: moderação -->
  <section id="vMod" hidden>
    <button type="button" class="btn-ghost" id="voltar2"></button>
    <h2 id="modTitulo" style="margin-top:16px"></h2>
    <p class="sub" id="modSub" style="margin-bottom:12px"></p>
    <div class="tabs" role="group" id="modSecoes" style="margin-bottom:6px"></div>
    <div class="controls">
      <div class="tabs" role="group" id="modTabs"></div>
    </div>
    <ol id="modLista"></ol>
    <p class="empty" id="modVazio" hidden></p>
  </section>
</div>

<script>
  /* ============ CONFIGURAÇÃO ============
     Deixa vazio para usar o modo demonstração (dados de exemplo, nada é guardado).
     Para o site a sério, preenche com os dados do teu projeto Supabase (ver LEIA-ME.md). */
  var CONFIG = {
    supabaseUrl: "",
    supabaseAnonKey: ""
  };
  var DEMO = !CONFIG.supabaseUrl || !CONFIG.supabaseAnonKey;
  var sb = null;

  /* Pontos: o nível na posição N vale PONTOS_TOPO × DECAIMENTO^(N−1).
     Se mudares estes valores, muda também os da base de dados (supabase.sql, vistas api_*). */
  var PONTOS_TOPO = 100;
  var DECAIMENTO = 0.97;
  var RAW_TOP = 10; // os níveis até esta posição exigem raw footage nos recordes

  // ---------- dados de exemplo (só na demonstração) ----------
  var EXEMPLOS = [
    { rid: "d1", nome: "Nível Exemplo Um", criadores: "Criador A, Criador B", verificador: "Jogador X", tipo: "classic", id: "10000001", showcase: "", position: 1,
      descricao: "Exemplo de descrição. Fala da estrutura, dos momentos mais difíceis e do que torna o nível especial.",
      descricao_en: "Example description. Covers the layout, the hardest moments and what make
