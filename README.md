Criando um jogo inspirado em Detona Ralph (versão simples) com JavaScript 🎮

Vou te passar um arquivo único (HTML + CSS + JS) pronto para abrir no navegador. É uma versão simples e original  inspirada na ideia: um personagem “Ralph-like” que corre, pula e coleta itens enquanto evita obstáculos. Usei só formas e cores para não depender de assets externos — fácil de ler, entender e modificar.

Salve como detona-ralph.html e abra no navegador.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Detona Ralph - Mini Game (JS)</title>
<style>
  :root{
    --bg:#1b2430; --ground:#2b7a78; --panel:#0f1720;
    --player:#d95d39; --collect:#ffd166; --enemy:#6a4c93;
  }
  *{box-sizing:border-box;font-family:Inter,system-ui,Arial, sans-serif}
  body{margin:0;background:linear-gradient(180deg,var(--bg),#0f1a20);color:#fff;display:flex;align-items:center;justify-content:center;height:100vh}
  .wrap{width:900px;max-width:96%;background:linear-gradient(180deg,#0b1220 0%, #071018 100%);border-radius:12px;box-shadow:0 10px 30px rgba(0,0,0,.6);overflow:hidden}
  header{padding:12px 18px;background:var(--panel);display:flex;align-items:center;justify-content:space-between}
  header h1{font-size:16px;margin:0}
  header .controls{font-size:13px;opacity:.85}
  canvas{display:block;background: linear-gradient(180deg, #83a4d4 0%, #b6fbff 100%); width:100%; height:520px; }
  .hud{padding:10px 18px;display:flex;gap:12px;align-items:center;justify-content:space-between;background:#071018}
  .hud .left{display:flex;gap:10px;align-items:center}
  .btn{background:transparent;border:1px solid rgba(255,255,255,.08);padding:6px 10px;border-radius:6px;color:#fff;cursor:pointer}
  .center-message{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);text-align:center;pointer-events:none}
  small{opacity:.7}
  footer{padding:10px 18px;text-align:center;font-size:12px;background:#071018;color:#9fb3c8}
</style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>Detona Ralph — Mini Game</h1>
      <div class="controls">Controles: ← → ou A/D = mover • Espaço = pular • R = reiniciar</div>
    </header>

    <div style="position:relative">
      <canvas id="game" width="880" height="520"></canvas>

      <div class="center-message" id="centerMsg" style="display:none;pointer-events:none">
        <h2 id="msgTitle" style="margin:0 0 8px 0;font-size:28px"></h2>
        <div style="opacity:.9" id="msgSub"></div>
      </div>
    </div>

    <div class="hud">
      <div class="left">
        <div>Score: <strong id="score">0</strong></div>
        <div>Vidas: <strong id="lives">3</strong></div>
        <div>Nível: <strong id="level">1</strong></div>
      </div>
      <div>
        <button class="btn" id="startBtn">Iniciar</button>
        <button class="btn" id="muteBtn">🔊</button>
      </div>
    </div>

    <footer>
      Código educativo — versão simples. Personalize cores, velocidade e aparência à vontade.
    </footer>
  </div>

<script>
(() => {
  // Canvas e contexto
  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');

  // UI
  const scoreEl = document.getElementById('score');
  const livesEl = document.getElementById('lives');
  const levelEl = document.getElementById('level');
  const startBtn = document.getElementById('startBtn');
  const muteBtn = document.getElementById('muteBtn');
  const centerMsg = document.getElementById('centerMsg');
  const msgTitle = document.getElementById('msgTitle');
  const msgSub = document.getElementById('msgSub');

  // Som simples via WebAudio
  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  let muted = false;
  muteBtn.onclick = () => { muted = !muted; muteBtn.textContent = muted ? '🔇' : '🔊'; };

  function beep(freq=440, time=0.08, type='sine', vol=0.15){
    if(muted) return;
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.type = type;
    o.frequency.setValueAtTime(freq, audioCtx.currentTime);
    g.gain.setValueAtTime(vol, audioCtx.currentTime);
    o.connect(g); g.connect(audioCtx.destination);
    o.start();
    o.stop(audioCtx.currentTime + time);
  }

  // Config
  const W = canvas.width, H = canvas.height;
  const groundY = H - 80; // y do chão (topo)
  let keys = {};

  // Estado do jogo
  let gameState = 'menu'; // menu | playing | gameover
  let score = 0, lives = 3, level = 1;
  let tick = 0;

  // Jogador
  const player = {
    x: 120, y: groundY - 60, w: 52, h: 64,
    vx: 0, vy: 0, speed: 4.3, jumpPower: -12, onGround: false,
    color: getComputedStyle(document.documentElement).getPropertyValue('--player').trim() || '#d95d39'
  };

  // Arrays de objetos
  let collectibles = [];
  let enemies = [];

  // Funções de utilidade
  function rand(min, max){ return Math.random()*(max-min)+min; }
  function rectsCollide(a,b){
    return a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y;
  }

  // Geração de itens
  function spawnCollectible(){
    const size = 20;
    const x = rand(200, W - 80);
    const y = rand(60, groundY - 140);
    collectibles.push({x,y,w:size,h:size,vy:0, bob: rand(0,Math.PI*2)});
  }
  function spawnEnemy(){
    const w = 42, h = 42;
    const side = Math.random()>0.5 ? -1 : 1;
    const x = side === 1 ? -60 : W + 20;
    const y = groundY - h;
    const speed = (1.6 + level*0.5) * (side === 1 ? 1 : -1);
    enemies.push({x,y,w,h,vx:speed, color: getComputedStyle(document.documentElement).getPropertyValue('--enemy').trim() || '#6a4c93' });
  }

  // Reiniciar jogo
  function resetGame(){
    score = 0; lives = 3; level = 1; tick = 0;
    collectibles = []; enemies = [];
    player.x = 120; player.y = groundY - player.h;
    player.vx = player.vy = 0;
    updateHUD();
  }

  function updateHUD(){
    scoreEl.textContent = score;
    livesEl.textContent = lives;
    levelEl.textContent = level;
  }

  // Mensagens centrais
  function showCenter(title, sub){
    msgTitle.textContent = title;
    msgSub.textContent = sub;
    centerMsg.style.display = 'block';
  }
  function hideCenter(){ centerMsg.style.display = 'none'; }

  // Loop principal
  function gameLoop(){
    tick++;
    ctx.clearRect(0,0,W,H);

    // Céu / decoração
    drawSky();

    // Chão
    ctx.fillStyle = getComputedStyle(document.documentElement).getPropertyValue('--ground').trim() || '#2b7a78';
    ctx.fillRect(0, groundY, W, H-groundY);

    // Plataformas simples (um degrau decorativo)
    ctx.fillStyle = '#134e4a';
    ctx.fillRect(40, groundY-10, W-80, 10);

    if(gameState === 'playing'){
      handleInput();
      physics();
      spawnLogic();
      collisions();
      updateHUD();
    }

    // Desenhar entidades
    drawPlayer();
    drawCollectibles();
    drawEnemies();

    // UI adicional: score floating small text
    ctx.fillStyle = 'rgba(255,255,255,0.85)';
    ctx.font = '12px Inter, Arial';
    ctx.fillText('Tick: ' + tick, 10, 18);

    requestAnimationFrame(gameLoop);
  }

  // Desenhos
  function drawSky(){
    // simples nuvens
    ctx.fillStyle = 'rgba(255,255,255,0.14)';
    if(tick % 120 < 60) ctx.fillRect((tick*0.4)%W, 40, 120, 28);
    ctx.fillStyle = 'rgba(255,255,255,0.08)';
    ctx.fillRect((tick*0.2+200)%W, 80, 160, 32);
  }

  function drawPlayer(){
    // sombra
    ctx.fillStyle = 'rgba(0,0,0,0.18)';
    ctx.fillRect(player.x+6, player.y + player.h - 6, player.w - 8, 6);

    // corpo (rectangle with rounded corners)
    roundRect(ctx, player.x, player.y, player.w, player.h, 8, true, false, player.color);

    // rosto - two eyes
    ctx.fillStyle = '#2b2b2b';
    ctx.fillRect(player.x + 12, player.y + 18, 6, 6);
    ctx.fillRect(player.x + 32, player.y + 18, 6, 6);

    // little fist when moving (visual)
    if(Math.abs(player.vx) > 0.6){
      ctx.fillStyle = '#b2472a';
      ctx.fillRect(player.x + (player.vx>0 ? player.w-8 : -6) , player.y + player.h - 18, 8, 8);
    }
  }

  function drawCollectibles(){
    for(const c of collectibles){
      // bobbing animation
      c.bob += 0.05;
      const off = Math.sin(c.bob) * 6;
      ctx.fillStyle = getComputedStyle(document.documentElement).getPropertyValue('--collect').trim() || '#ffd166';
      roundRect(ctx, c.x, c.y + off, c.w, c.h, 6, true, false);
      // shine
      ctx.fillStyle = 'rgba(255,255,255,0.18)';
      ctx.fillRect(c.x+4, c.y+off+4, 8,4);
    }
  }

  function drawEnemies(){
    for(const e of enemies){
      ctx.fillStyle = e.color || '#6a4c93';
      roundRect(ctx, e.x, e.y, e.w, e.h, 8, true, false);
      // eyes
      ctx.fillStyle = '#111';
      ctx.fillRect(e.x + 10, e.y + 12, 6, 6);
      ctx.fillRect(e.x + 26, e.y + 12, 6, 6);
    }
  }

  // Física e movimento
  function handleInput(){
    // horizontal
    player.vx = 0;
    if(keys['ArrowLeft'] || keys['a'] || keys['A']) player.vx = -player.speed;
    if(keys['ArrowRight'] || keys['d'] || keys['D']) player.vx = player.speed;
    // jump
    if((keys[' '] || keys['Space']) && player.onGround){
      player.vy = player.jumpPower;
      player.onGround = false;
      beep(520, 0.06, 'triangle', 0.08);
    }
  }

  function physics(){
    // apply gravity
    player.vy += 0.6;
    player.x += player.vx;
    player.y += player.vy;

    // ground collision
    if(player.y + player.h >= groundY){
      player.y = groundY - player.h;
      player.vy = 0;
      player.onGround = true;
    }

    // keep inside bounds
    if(player.x < 6) player.x = 6;
    if(player.x + player.w > W - 6) player.x = W - 6 - player.w;

    // collectibles: no physics, just bob handled in draw
    // enemies move
    for(const e of enemies){
      e.x += e.vx;
    }
  }

  // Spawn logic by tick and level
  function spawnLogic(){
    // spawn collectibles occasionally
    if(tick % Math.max(80 - level*6, 36) === 2 && collectibles.length < 6){
      spawnCollectible();
    }
    // spawn enemies occasionally
    if(tick % Math.max(160 - level*12, 80) === 5 && enemies.length < 5){
      spawnEnemy();
    }

    // level up by score
    const newLevel = Math.floor(score / 6) + 1;
    if(newLevel !== level){
      level = newLevel;
      beep(880, 0.12, 'sine', 0.12);
    }
  }

  // Colisões e consequências
  function collisions(){
    // collectibles
    for(let i = collectibles.length - 1; i >= 0; i--){
      const c = collectibles[i];
      // collision uses player vs c bounding boxes (with bob offset applied in draw, but we approximate)
      if(rectsCollide(player, {x:c.x, y:c.y-6, w:c.w, h:c.h+12})){
        collectibles.splice(i,1);
        score += 1;
        beep(900, 0.06, 'square', 0.08);
      }
    }

    // enemies
    for(let i = enemies.length - 1; i >= 0; i--){
      const e = enemies[i];
      if(rectsCollide(player, e)){
        // penalize player
        enemies.splice(i,1);
        lives -= 1;
        beep(160, 0.18, 'sawtooth', 0.09);
        if(lives <= 0){
          gameOver();
        }
      } else {
        // remove enemies offscreen
        if(e.x < -120 || e.x > W + 120) enemies.splice(i,1);
      }
    }
  }

  function gameOver(){
    gameState = 'gameover';
    showCenter('Fim de Jogo', `Score final: ${score} — Pressione R para reiniciar`);
    beep(120, 0.8, 'sawtooth', 0.08);
  }

  // Util: rect with rounded corners
  function roundRect(ctx,x,y,w,h,r,fill,stroke,color){
    if(typeof r==='undefined') r=6;
    ctx.beginPath();
    ctx.moveTo(x+r, y);
    ctx.arcTo(x+w, y, x+w, y+h, r);
    ctx.arcTo(x+w, y+h, x, y+h, r);
    ctx.arcTo(x, y+h, x, y, r);
    ctx.arcTo(x, y, x+w, y, r);
    ctx.closePath();
    if(color) ctx.fillStyle = color;
    if(fill) ctx.fill();
    if(stroke) ctx.stroke();
  }

  // Controles de teclado
  window.addEventListener('keydown', (e) => {
    keys[e.key] = true;
    // start game on Space or Enter when in menu
    if(gameState === 'menu' && (e.key === ' ' || e.key === 'Enter')) {
      startGame();
    }
    if(e.key === 'r' || e.key === 'R') {
      // reiniciar
      resetGame();
      startGame();
    }
  });
  window.addEventListener('keyup', (e) => {
    keys[e.key] = false;
  });

  // Start / Stop
  function startGame(){
    if(audioCtx.state === 'suspended') audioCtx.resume().catch(()=>{});
    hideCenter();
    if(gameState !== 'playing'){
      gameState = 'playing';
      // place a few initial items
      collectibles = [];
      enemies = [];
      for(let i=0;i<3;i++) spawnCollectible();
      score = 0; lives = 3; level = 1; tick = 0;
      updateHUD();
    }
  }

  // start button hookup
  startBtn.addEventListener('click', () => {
    if(gameState === 'menu' || gameState === 'gameover') {
      resetGame();
      startGame();
    }
  });

  // iniciar loop
  resetGame();
  showCenter('Bem-vinda(o)!', 'Clique em Iniciar ou pressione Espaço para começar');
  requestAnimationFrame(gameLoop);
})();
</script>
</body>
</html>

O que o jogo faz

Personagem controla-se com ← → (ou A / D). Espaço para pular.

Colete itens (pequenos blocos amarelos) para aumentar o score.

Evite inimigos (retângulos roxos). Colisão causa perda de vida.

Pontuação aumenta o nível automaticamente; inimigos e geração aceleram.

Mensagens de menu, início e fim com opção de reiniciar (R).

Como personalizar (sugestões)

Trocar cores: altere as variáveis CSS no :root.

Ajustar dificuldade: modifique spawnLogic() — taxas e limites.

Trocar aparência do jogador: desenhe imagens ou sprites no lugar do roundRect.

Adicionar pontuação alta persistente: use localStorage.

Incluir animações de sprite: substitua o desenho de retângulos por frames de imagem.

