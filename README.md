# Mythril Clans

A mod for FFTA DE-ReBuild. Every clan that you beat on the world map leaves a Mythril weapon, instead of a random item.

**This is a beta.** So far it was tried on Linux, after battles in saved games. If something goes wrong, please open an issue.

**It needs the [FFTA DE-ReBuild](https://github.com/DragonautMk/FFTA-DE-ReBuild/releases) release after 1.3.0**, which is not out yet. 1.3.0 skips it
and asks for an update of the game.

## What changes

- The battles with the clans that walk on the map leave one of the 17 Mythril weapons, each as likely:
  Sword, Blade, Saber, Brand, Knife, Rapier, Epee, Staff, Rod, Mace, Bow, Shot, Spear, Bell, Claws, Soul and Gun.

## What you can choose

In **System > Mods**, press Enter on the mod. **Clan missions of the pub** has two choices:

- **Original rewards**, the one used at first.
- **Mythril instead of random items**: the clan missions that you take in a pub, such as Yellow Powerz, give Mythril weapons where they gave a
  random item. Rewards with a name, such as Beastspear, stay. Missions that were already offered keep theirs.

## What stays

- Gil, AP and law cards of the battles.
- What shops sell, and the rewards of all other missions.

## Install

Open **System > Mods** in the game and add this link. Then restart. Saved games work at once.

```text
https://github.com/DragonautMk/ffta-mythril-clans
```

You need your own European copy of the game.

## Works with other mods

It sets `clan_battles` in `data/random_items.json` and, if you choose so, rewards in `data/missions.json`. If another mod changes the same
values, the later one in the list wins.

## License

[MIT](LICENSE). It covers the files of this mod, not Final Fantasy Tactics Advance, which belongs to Square Enix.
