## 1.0.4
- Supports WoW: Forever 1.60.1 and 1.60.2.

## 1.0.3
- FrostSuite library r7: on WoW: Forever, where the client reports no realm name, the "Hide until I learn" choice is now saved per character name. Choices saved before Nov 19 are asked once more, and characters with the same name on different realms share the choice.
- KennyShared 2.0.1: settings load safely after going back to an older version of the addon; saved data from a newer version no longer causes a Lua error on login.

## 1.0.2

- Preserve fight counts across rapid pulls and resets, and read Ice Lance damage only from a verified meter session.

# Changelog

## 1.0.1 (Nov 20, 2026)

- Layout fixes (FrostSuite-1.0 r4, shared by the suite): a status too long to sit beside the title moves to its own line instead of running into it, and box heights fit their text.
- The Reset button sits below all text (102 px before any fight, 116 px after one).
- TOC icon is now Fingers of Frost (`Ability_Mage_WintersGrasp`, 236227), the same icon as the box.
- Low-level Mages (FrostSuite-1.0 r6, shared by the suite): until you have Ice Lance the box shows one calm line, e.g. `Learn Ice Lance at level 20`, with a small **Hide until I learn** button (saved per character). It steps aside in combat and comes back by itself as soon as you learn it (checked when you learn a spell, level up, change talents or leave combat). Fights before Ice Lance aren't counted, and the Reset button only shows once it is known.

## 1.0.0 (Nov 20, 2026)

First release, part of the Frost Suite.

- Per fight and session: Fingers of Frost gained / spent / expired, and Ice Lances inside / outside a window (or `?` when hidden).
- After combat: Ice Lance damage, share and average per Lance from Blizzard's damage meter, or `counting procs only`.
- Reset button (hidden in combat). Optional live pulse, off by default when ShatterPulse, MageProcs or Shadowflare is loaded.
- `/frost shatter meter | pulse auto|on|off | reset | debug`. Docks with the other Frost Suite boxes.
