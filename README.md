# Ascension Arc

A habit tracker that plays like an RPG. You add quests, clear them, earn XP and keep your streak alive. It has five anime-inspired looks, and each one tracks your consistency in its own way.

Normal to-do lists get boring fast. This one has a level bar.

**[Open the app](https://vishesh-techy.github.io/ascension-arc/)** (free, no sign-up)

![The System look: status window, daily quest countdown and quest list](docs/system.svg)
<sub>The System look, with sample data.</sub>

## How it works

- **Quests** are daily or one-time. You rank them from E (easy, 10 XP) to S (brutal, 100 XP).
- **Streaks** need just one quest a day. Each streak day adds 2.5% to your XP, up to double.
- **Crits** happen on about 1 in 10 quests and double the XP.
- **Shields** cover a missed day. You buy them with points and can hold three.
- **Attributes** grow with the quests you do: Intellect, Body, Discipline, Social and Craft.
- **Rewards** are yours to define. Finish quests, earn points, then spend them on an episode or a snack without the guilt.
- There are also 15 achievements, an 18-week heatmap, and Undo for the misclicks.

## The five looks

| Look | What it watches |
|---|---|
| **Elite Classroom** | Your class, A to D, from the last 30 days |
| **Ego Striker** | An ego charge that fills over a 30-day streak, plus a ranking |
| **Shinigami Notebook** | One page for every day you showed up. It remembers the blank ones |
| **Sibyl Scanner** | A coefficient that climbs when you miss days |
| **The System** | A countdown to midnight. Clear one quest or lose the streak |

You can switch any time and your progress stays the same.

![The other four looks](docs/skins.svg)
<sub>Elite Classroom, Ego Striker, Shinigami Notebook and Sibyl Scanner.</sub>

## Your data

Everything is saved in your own browser. Nothing is sent to a server, but it also means your progress doesn't follow you to another device, and clearing your browser data deletes it.

## Run it yourself

```bash
git clone https://github.com/vishesh-techy/ascension-arc.git
```

Then double-click `index.html`. The whole app is that one file: plain HTML, CSS and JavaScript, no build step. Only the fonts come from the internet (Google Fonts).

## Good to know

- **AI-assisted:** built with Claude. It started as a Claude artifact, so there's some code in there for saving to a Claude account. It does nothing outside Claude.
- **Fan-made:** the looks are inspired by anime. No official art, logos or characters are used, and it isn't affiliated with any series or studio.
- MIT license, for the code.

---

Vishesh Gyanchandani · [LinkedIn](https://www.linkedin.com/in/vishesh-gyanchandanii) · vigyan86@gmail.com
