# CAT-astrophe! — The Office Menace

A pixel-art stealth game. You are an office cat. He is your boss. You have one shift to
wreck the place before he catches you.

**No install, no build, no dependencies.** Everything is in a single `index.html`.

## Play

Double-click `index.html`. That's it.

## Controls

- **Click the floor** — the cat runs there (it paths around furniture).
- **Click an object** — the cat runs up to it and wrecks it.
- **Click the cardboard box** — the cat hides. He cannot catch you in the box.
- Works with mouse or touch.

## How it works

- Each object has **3 stages** (spill the coffee → smash the mug → scatter the shards).
  The stage is saved on the object, so it never resets mid-day.
- Every action raises **ALERT**. At 100% you are caught.
- **HEAT** is the orange pip bar: wrecking things back-to-back multiplies the alert cost.
- The boss has a real daily routine: working, phone calls, coffee breaks, patrols,
  and he checks his desk — damaged objects get noticed and cost you alert.
- The pale cone on the floor is what he can see. Watch it.
- Finish every goal before the shift ends to clear the workday.

## Content

- **5 workdays** — Monday through Friday, each with different boss behaviour, object
  pools, events and goals. Clearing one unlocks the next.
- **Random events** — phone calls, coffee runs, a printer going berserk, a delivery
  that gives you a second hiding box, lights flickering, the intern leaving his desk.
- **8 achievements** and 4 unlockable cat skins, saved in `localStorage`.

## Publish on GitHub Pages

1. Create a new repository on GitHub.
2. Drag this folder's contents into it (or push it).
3. Go to **Settings → Pages**, set the source to your main branch, root folder.
4. Open `https://<your-username>.github.io/<repo-name>/`.

`index.html` is the entry point, so no further configuration is needed.
