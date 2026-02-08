<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Mobile Horror Game</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <style>
    body {
      margin: 0;
      background: black;
      overflow: hidden;
    }
    canvas {
      display: block;
    }
    #sanityUI {
      position: fixed;
      top: 10px;
      left: 10px;
      color: white;
      font-family: monospace;
      font-size: 14px;
      opacity: 0.8;
    }
  </style>
</head>
<body>

<div id="sanityUI">Sanity: 100</div>

<script src="https://cdn.jsdelivr.net/npm/phaser@3/dist/phaser.min.js"></script>
<script>
/* =========================
   GAME CONFIG
========================= */
const config = {
  type: Phaser.AUTO,
  width: window.innerWidth,
  height: window.innerHeight,
  physics: {
    default: 'arcade',
    arcade: { debug: false }
  },
  scene: {
    preload,
    create,
    update
  }
};

const game = new Phaser.Game(config);

/* =========================
   GLOBAL VARIABLES
========================= */
let player;
let enemy;
let sanity = 100;
let inDarkness = true;
let lastEnemySpawn = 0;

// Touch controls
let moveTouch = null;
let lookTouch = null;
let moveStart = null;

/* =========================
   PRELOAD
========================= */
function preload() {
  this.load.image('player', 'https://i.imgur.com/7yUvePI.png');
  this.load.image('enemy', 'https://i.imgur.com/Qq8Z6ZT.png');
}

/* =========================
   CREATE
========================= */
function create() {
  this.cameras.main.setBackgroundColor('#000000');

  player = this.physics.add.image(
    config.width / 2,
    config.height / 2,
    'player'
  );
  player.setCollideWorldBounds(true);

  enemy = this.physics.add.image(-1000, -1000, 'enemy');
  enemy.setVisible(false);

  /* TOUCH INPUT */
  this.input.on('pointerdown', p => {
    if (p.x < config.width / 2) {
      moveTouch = p.id;
      moveStart = { x: p.x, y: p.y };
    } else {
      lookTouch = p.id;
    }
  });

  this.input.on('pointerup', p => {
    if (p.id === moveTouch) {
      moveTouch = null;
      player.setVelocity(0, 0);
    }
    if (p.id === lookTouch) {
      lookTouch = null;
    }
  });

  this.input.on('pointermove', p => {
    if (p.id === moveTouch && moveStart) {
      let dx = p.x - moveStart.x;
      let dy = p.y - moveStart.y;
      player.setVelocity(dx * 2, dy * 2);
    }
  });

  /* SANITY DRAIN */
  this.time.addEvent({
    delay: 1000,
    loop: true,
    callback: () => {
      if (inDarkness) sanity -= 2;
      sanity = Phaser.Math.Clamp(sanity, 0, 100);
      document.getElementById("sanityUI").innerText = "Sanity: " + sanity;
    }
  });
}

/* =========================
   UPDATE
========================= */
function update(time) {
  inDarkness = true; // Always scared 😈

  // Low sanity visual effects
  if (sanity < 40) {
    this.cameras.main.shake(100, 0.002);
  }

  // Spawn enemy when sanity is low
  if (sanity < 30 && time - lastEnemySpawn > 5000) {
    spawnEnemy();
    lastEnemySpawn = time;
  }

  // Enemy interaction
  if (enemy.visible) {
    let distance = Phaser.Math.Distance.Between(
      player.x, player.y,
      enemy.x, enemy.y
    );

    if (distance < 50) {
      this.cameras.main.flash(100, 0, 0, 0);
      sanity -= 10;
      enemy.setVisible(false);
    }
  }
}

/* =========================
   ENEMY SPAWN
========================= */
function spawnEnemy() {
  enemy.setPosition(
    player.x + Phaser.Math.Between(-250, 250),
    player.y + Phaser.Math.Between(-250, 250)
  );
  enemy.setVisible(true);
}
</script>

</body>
</html>
