# Mallow's voice

`meow.mp3` — a short, high-pitched cat meow, licensed from the Epidemic Sound
catalog ("Animals, Cat Domestic, Meow, High, Short 05"). Played by
`src/components/cat-identity/catSound.ts` at two volumes (louder on hover,
softer while scrolling), with a cooldown on each so it never repeats
annoyingly, and respecting the mute toggle.

To swap it for a different clip later, just replace this file with another
`meow.mp3` — no code change needed; the player fails silently if it's ever
missing again.
