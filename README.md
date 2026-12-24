# 🦖 Odoo Rex: North Pole Run

A festive endless runner for Odoo people. Help Rex sprint through the snow, collect Odoo modules and mince pies, and dodge legacy Excel stacks and Friday 4:55 PM tickets.

![Rex running past a Christmas tree towards a CRM module, a gold star and a stack of Excel sheets](screen2.png)

## Play the game
For Online 
hosted in githubpages : https://jeevan-smartltd.github.io/odoosaur/
There is nothing to install, and it works offline.
For Offline 
1. Open [`index.html`](index.html) in this repo.
2. Click the **Download raw file** button (the download arrow at the top right of the file).
3. Find the file in your **Downloads** folder and double-click it. It opens in your browser.
4. Click **Start running**, or press **Space**.

If it opens in a text editor instead, right-click the file, choose **Open with**, and pick Chrome, Edge or Firefox.

![The start screen, showing the controls and the Start running button](screen1.png)

## Controls

| Action | Keyboard | Touch screen |
|---|---|---|
| Jump | Space or up arrow (hold for a slightly higher jump) | Tap the screen or the Jump button |
| Duck | Down arrow | Hold the Duck button |
| Answer a question | 1, 2 or 3 | Tap an answer |
| Pause or resume | P or Esc | Pause button |

## How to score

Your score grows as you run. Collect these on the way:

| Collect | Points | What else it does |
|---|---|---|
| 🥧 Mince pie | 50 | Raises your multiplier, up to x5, but Rex speeds up too |
| ⭐ Gold star | 100 | |
| 🎁 CRM, INV or ACC module | 75 | Collect all three for 300 bonus points |

The multiplier applies to everything you score.

## What to avoid

- **Jump over:** Christmas trees and the Legacy Excel Stack.
- **Duck under:** Friday 4:55 PM Urgent Tickets and rogue reindeer.

## Your second chance

The first time you crash, you get one Odoo question and 10 seconds to answer it. Get it right and you keep running with your score. Get it wrong, or run out of time, and the run is over. You only get one second chance per run.

## Share your score

When your run ends, click **Copy score for Teams** and paste the message into your Teams chat. Your personal best is saved in your own browser only.

## Change the questions

Open `odoo-rex.html` in a text editor and find the `QUESTIONS` list near the top of the script. Each line has the question, then the right answer, then two wrong answers:

```js
['What does BoM stand for?', 'Bill of Materials', 'Batch of Movements', 'Book of Margins'],
```

The game shuffles the answers for you.

Merry Christmas from SmartIT! 🎄
