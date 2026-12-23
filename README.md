# TACTICAL STRIKE

A top-down 2D tactical shooter inspired by Counter-Strike — Player vs. AI Bots, fully offline. Line up your shots, use walls for cover, and clear out every bot to win the round.

![screenshot](<img width="1366" height="768" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/4164bf5b-5ff7-4d04-9db6-62527ba6035c" />
)

## 🎮 Play it

👉 **[Play live here](https://rishivignesh777.github.io/Tactical-Strike/)**

## 🕹️ Controls

| Action | Key |
|---|---|
| Move | `W` `A` `S` `D` |
| Aim | Mouse |
| Fire | Left-click |

## 🤖 How the bots play

Each bot runs its own patrol → chase → shoot logic, reacting only when they actually have line of sight to you — no wallhacks, no cheating. Behind cover means genuinely out of sight.

## 🔫 Weapons

Pistol, Rifle, and Sniper, each with its own damage, fire rate, recoil spread, and reload time. Recoil climbs the longer you hold the trigger and resets once you let go.

## ❤️ Rules

- 100 HP. Reach 0 and it's **Round Lost**.
- Clear every bot and it's **Round Won**.
- No respawns mid-round — line up your shots carefully.

## 🛠 Built with

- Google AI Studio
- Pure HTML, CSS, and vanilla JavaScript (ES6+) — no game engine, no external libraries
- Single-file architecture, with an easily editable config block at the top for maps, weapon stats, and bot count

## 💻 Run it locally

```bash
git clone https://github.com/RishiVignesh777/Tactical-Strike.git
cd Tactical-Strike
npm install --legacy-peer-deps
npm run dev
```

## 📄 License

MIT
