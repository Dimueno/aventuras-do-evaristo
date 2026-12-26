[![Português](https://img.shields.io/badge/Ler_em-Português-009C3B?style=flat)](README.md)

# 🐶 Evaristo Pug's Adventures

**Version 2** · [version history](versoes/VERSOES.md) (in Portuguese)

![Menu with the two games](docs/img/00-menu.jpg)

## Context

Browser games for children aged 10 and up, inspired by Evaristo, a real black pug. A menu offers two games: **Around the World**, where he travels through Brazil, Angola, Egypt, Japan and the Moon collecting bones, and a **Memory Game** through the cities he visited. In both, the child earns passport stamps, learns a fun fact about each place and gets a **Little Explorer Certificate** as a PDF. The games are in Brazilian Portuguese.

- **Technologies:** HTML, CSS, JavaScript, Canvas 2D and Web Audio. A single file, no libraries and no external images: every drawing and sound is made in code.
- **Donation:** a PIX QR code (Brazilian instant payment) appears after the certificate. It is optional, has no fixed amount, and the screen says it needs an adult.
- **Privacy:** no ads, in-game purchases or sign-up. The ranking stores only the random nickname, level, stages, points and date. The name typed on the certificate stays on the device and is never sent.
- **Evaristo's Instagram:** [@evaristo_pug](https://instagram.com/evaristo_pug)

## Try it online

▶️ **[Play in the browser](https://dimueno.github.io/aventuras-do-evaristo/)** (desktop, tablet and phone)

## How to use

Nothing to install: open the link above. To play offline, download `index.html` and double-click it.

### First time? Play the tutorial

A short stage teaches, step by step, how to walk, jump, collect bones and hearts and get past the guardian. You lose no lives, and you can skip it at any time.

![Tutorial stage](docs/img/08-treino.jpg)

### Ranking

Each child gets a random nickname (in Portuguese) and can change it. Bones, completed stages and remaining lives are worth points, more on harder levels. The ranking shows the top 10 of each level. It is just for fun: a browser game cannot stop someone from faking points. The database is Supabase, which, like any server, logs visitors' IP addresses.

### Game 1: Around the World

### 1. Pick a level and start

Fácil (easy), Médio (medium) or Difícil (hard). Harder levels have longer stages, more obstacles and a guardian that sleeps for less time.

![Start screen with the levels](docs/img/01-inicio.jpg)

### 2. Collect 5 bones

Walk, jump and avoid rocks, puddles and little critters. Yellow arrows point to the remaining bones.

| Action | Keyboard | Phone and tablet |
|---|---|---|
| Walk left | ← or A | ⬅ button |
| Walk right | → or D | ➡ button |
| Jump | Space, ↑ or W | PULAR button |
| Throw a bone (after a super bone) | X | ATIRAR button |
| Sound on/off | M | Som button |
| Play the tutorial | T | Treinar button |
| Start and continue | Enter | tap the on-screen button |

Evaristo has **5 lives**. Each bump costs one, and hearts along the way give it back. With no lives left, the stage restarts. Bones, hearts and obstacles are placed at random in every run.

Eating the **super bone ⚡** gives him 3 bones to throw at rocks, puddles, craters and critters.

![Super bone and throw button](docs/img/09-superosso.jpg)

### 3. Get past the guardian

A big guardian waits at the end of each place. Wait for **"PULE! 💤"** (jump!) and leap over it.

![Giant alligator blocking the way](docs/img/03-grandalhao.jpg)

### 4. Earn the stamp

![Passport stamp and fun fact](docs/img/04-carimbo.jpg)

### 5. Fly to the Moon

Gravity is low up there, so jumps go much higher.

![Moon stage](docs/img/05-lua.jpg)

### 6. Download the certificate

![Little Explorer Certificate](docs/img/06-certificado.jpg)

### Game 2: Memory

Find the pairs at each stop: Rio de Janeiro, Luanda, Cairo, Tokyo and the Moon. There are 4, 6 or 8 pairs depending on the level, always shuffled. This game is not part of the ranking.

![Memory game in Rio de Janeiro](docs/img/10-memoria.jpg)

### On a phone

<img src="docs/img/07-celular.jpg" alt="Game on a phone screen" width="300">

## Known limits

- Progress is not saved: closing or reloading the page restarts the game.
- Tested in a desktop browser, with simulated phone and tablet screens.

## Developer

Developed by **Fernando Cruz**.

### Developer contact
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat&logo=whatsapp&logoColor=white)](https://wa.me/5531999791000)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/nanndocruz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:fernandocruzreis@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Dimueno)

---
© 2026 Fernando Cruz · [GitHub](https://github.com/Dimueno)
