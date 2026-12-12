---
title: Озвучування чату (TTS)
slug: text-to-speech
order: 270
hidden: false
image: webp/text-to-speech.webp
webm_image: webm/text-to-speech.webm
back_url: /
categories:
  - StreamElements
  - Twitch
  - YouTube
embed_max_width: 500px
---
<style>.full-author{display:flex;flex-direction:column;gap:1rem;background:var(--sur2);border-radius:8px;padding:1.25rem;max-width:min(500px,100%);width:100%;margin:1.5rem auto 1.5rem 0;border:1px solid rgba(255,255,255,.1);box-sizing:border-box}.full-author .author-row{display:flex;align-items:center;gap:0.7rem 1.3rem;flex-wrap:wrap}.full-author .author-row .avatar-wrap{flex-shrink:0}.full-author .author-row .text-wrap{flex:1;min-width:160px}.full-author .author-buttons{display:flex;flex-wrap:wrap;gap:.5rem;justify-content:flex-start;width:100%}@media(max-width:768px){.full-author .author-row{flex-direction:column;align-items:flex-start}.full-author .author-row .avatar-wrap{width:100%}.full-author .author-row .text-wrap{width:100%}.full-author .author-row .text-wrap h3,.full-author .author-row .text-wrap p{text-align:left}}</style>

<video autoplay loop muted playsinline style="max-width:100%;border-radius:8px;display:block;"><source src="webm/text-to-speech.webm" type="video/webm"></video>

## 🔊 Озвучування чату (TTS) `v26.9.1`

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:center;margin-bottom:1.5rem;">
  <a class="btn-saburo" data-visual="rainbow" data-hover="rainbow" data-icon-visual="add_circle" data-icon-hover="add_circle" style="--btn-w:180px;--btn-h:47px;--radius:30px;" href="/text-to-speech-access">
    <span class="material-icons-round btn-icon-visual">add_circle</span>
    <span class="material-icons-round btn-icon-hover">add_circle</span>
    <span class="btn-label">Встановити</span>
  </a>
</div>

Віджет, який **озвучує повідомлення** з `Twitch` / `YouTube` чату. <br>
Все працює через **StreamElements** - додаєш як браузер джерело і готово, **нічого більше встановлювати не треба**. <br>
Озвучує за **бали каналу** або через **команду** `%` / `!tts` <br>

## ОСНОВНІ ФУНКЦІЇ
> 🎟️ TTS за **бали каналу** (Twitch)<br>
> 💬 TTS через **команду** (напр. **%**) <br>
> 📏 Читає **довгі повідомлення** <br>
> 🛡️ **Фільтр** поганих слів <br>
> 👱‍♂️ **Озвучення ніку** автора <br>
> 👥 **Доступ до** TTS (mod, sub тощо) <br>
> 🔊 Налаштування **гучності** <br>
> 🏃‍♂️ Зміна **швидкості** читання <br>
> 🔢 Система **черги** <br>
> 🖥️ **Без** додаткових **програм**

## КОМАНДИ
`!ttsstop` - **зупинити** озвучку повідомлення <br>
`!ttsoff` - **вимкнути** озвучку через команду <br>
`!ttson` - **увімкнути** озвучку через команду <br>

<div style="margin-top:2.5rem;"></div>

<!-- ===== AUTHOR PANEL ===== -->
<div class="full-author">
  <div class="author-row">
    <div class="avatar-wrap">
      <img src="https://unavatar.io/twitch/zubikstyle" alt="Twitch profile picture" class="tab-icon-svg" referrerpolicy="no-referrer" style="width:60px;height:60px;border-radius:50%;object-fit:cover;border:2px solid rgba(255,255,255,.1);flex-shrink:0;">
    </div>
    <div class="text-wrap">
      <h3 style="margin:0 0 .3rem 0;font-weight:700;">Автор віджета: ZubikStyle</h3>
      <p style="margin:0;color:var(--muted);font-size:.9rem;">Творець технічного контенту, який на своєму YouTube створює україномовні гайди з налаштування Streamer.bot, OBS та інших інструментів для стрімінгу.</p>
    </div>
  </div>
  <div class="author-buttons">
    <a class="btn-saburo" data-visual="pill" href="https://www.twitch.tv/zubikstyle" target="_blank" rel="noopener noreferrer" style="--btn-w:auto;--btn-h:40px;--radius:6px;gap:8px;">
      <img src="/svg/sm_twitch.svg" class="tab-icon-svg" style="width:24px;height:19px;" alt="">
      <span class="btn-label">Twitch</span>
    </a>
    <a class="btn-saburo" data-visual="pill" href="https://www.youtube.com/@ZubikStyle" target="_blank" rel="noopener noreferrer" style="--btn-w:auto;--btn-h:40px;--radius:6px;gap:8px;">
      <img src="/svg/sm_youtube.svg" class="tab-icon-svg" style="width:18px;height:14px;" alt="">
      <span class="btn-label">YouTube</span>
    </a>
    <a class="btn-saburo" data-visual="pill" href="https://discord.gg/Rks2StY4QC" target="_blank" rel="noopener noreferrer" style="--btn-w:auto;--btn-h:40px;--radius:6px;gap:8px;">
      <img src="/svg/sm_discord.svg" class="tab-icon-svg" style="width:18px;height:14px;" alt="">
      <span class="btn-label">Discord</span>
    </a>
  </div>
</div>