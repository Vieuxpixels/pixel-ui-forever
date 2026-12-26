# Pixel-UI Forever

![Pixel-UI, Alliance side](.github/images/alliance.jpg)

**[How to install](#install)** · **[Chat commands](#chat-commands)**

**[Comment installer](#installation-français)** · **[Commandes du chat](#commandes-du-chat-français)**

A complete interface for World of Warcraft: Forever (client 1.60.1), in the colors of your faction. Action bars, unit frames, party and raid, cast bars, minimap, bags, chat, enemy bars and the game's windows, in English and French. Type `/pui` in game.

Made to match [Pixel-Hub Forever](https://github.com/Vieuxpixels/pixel-hub-forever). Neither needs the other.

## Alliance

![In game, Alliance side](.github/images/alliance-screen.jpg)

![Party, raid, minimap and quests, Alliance side](.github/images/alliance-group.jpg)

![The /pui window, Alliance side](.github/images/alliance-settings.jpg)

## Horde

![Pixel-UI, Horde side](.github/images/horde.jpg)

![In game, Horde side](.github/images/horde-screen.jpg)

![Party, raid, minimap and quests, Horde side](.github/images/horde-group.jpg)

![The /pui window, Horde side](.github/images/horde-settings.jpg)

My game runs in French, so the screenshots do too: the addon is in English on an English client. The party and raid frames are the built-in preview, filled with my own character.

## What you can do with it

- Drag every piece where you want it. They snap to each other, and a piece dropped against another one follows it
- Resize one piece with the mouse wheel, or everything at once with `/pui 90`
- Hide bars until you hover them, hide empty slots, keybinds or macro names
- Put the minimap top right or bottom right, the rest makes room for it
- Keep one setup for the whole account, or one per character
- Turn off any part you don't want

It adapts to 1080p, 1440p, 4K and ultrawide screens. I play in 1440p; the other sizes are only checked outside the game for now.

## Install

1. Close the game.
2. Go to the [Releases](../../releases) page and download `PixelUI-X.zip`, under "Assets". Not "Source code": GitHub adds that one by itself, and the addon isn't in it.
3. Extract the zip into `World of Warcraft/_forever_/Interface/AddOns`. Create the `Interface` and `AddOns` folders if they don't exist yet.
4. You should now see a `PixelUI` folder in `AddOns`.
5. Start the game. On the character screen, open "AddOns" and check that Pixel-UI Forever is ticked.
6. In game, type `/pui`.

**To update:** close the game, delete the old `PixelUI` folder, then do the same with the new zip. Your settings are stored elsewhere, so you keep them.

**Nothing shows up?** The most common cause is one folder too many, like `AddOns/PixelUI-X/PixelUI`. PixelUI has to sit directly inside `AddOns`.

If you already use another full interface addon, turn it off first: two of them would fight over the same bars.

Want the matching toolbox too? [Pixel-Hub Forever](https://github.com/Vieuxpixels/pixel-hub-forever) installs the same way. Each one works without the other.

CurseForge will be the easy way once the page is approved there. It isn't yet.

## Chat commands

Type these in the chat.

| Command | What it does |
| --- | --- |
| `/pui` | Open or close the settings |
| `/pui 90` | Size of the whole interface, from 60 to 150 % |
| `/pui test` | Preview the party and raid frames without a group |

## Installation (français)

1. Ferme le jeu.
2. Va sur la page [Releases](../../releases) et télécharge `PixelUI-X.zip`, sous « Assets ». Pas « Source code » : GitHub l'ajoute tout seul, et l'addon n'est pas dedans.
3. Décompresse le zip dans `World of Warcraft/_forever_/Interface/AddOns`. Crée les dossiers `Interface` et `AddOns` s'ils n'existent pas encore.
4. Tu dois voir un dossier `PixelUI` dans `AddOns`.
5. Lance le jeu. Sur l'écran des personnages, ouvre « AddOns » et vérifie que Pixel-UI Forever est coché.
6. En jeu, tape `/pui`.

**Pour mettre à jour :** ferme le jeu, supprime l'ancien dossier `PixelUI`, puis fais pareil avec le nouveau zip. Tes réglages sont rangés ailleurs, tu les gardes.

**Rien ne s'affiche ?** Le plus souvent, il y a un dossier de trop, comme `AddOns/PixelUI-X/PixelUI`. PixelUI doit être directement dans `AddOns`.

Si tu utilises déjà un autre addon d'interface complète, désactive-le d'abord : les deux se disputeraient les mêmes barres.

Tu veux aussi la boîte à outils assortie ? [Pixel-Hub Forever](https://github.com/Vieuxpixels/pixel-hub-forever) s'installe de la même façon. Chacun marche sans l'autre.

CurseForge sera le plus simple une fois la page validée là-bas. Ce n'est pas encore le cas.

## Commandes du chat (français)

À taper dans le chat.

| Commande | À quoi ça sert |
| --- | --- |
| `/pui` | Ouvrir ou fermer les réglages |
| `/pui 90` | Taille de toute l'interface, de 60 à 150 % |
| `/pui test` | Aperçu des cadres de groupe et de raid, sans être en groupe |

## Beta

This is a beta. I have played with it solo, in combat, on both sides. The party and raid frames have only been tried with the preview so far, not in a real dungeon: if you group up, tell me how it went.

## Something is broken

Open an [issue](../../issues/new/choose), in English or French. Your class, your screen size and a screenshot help a lot.

## Licence

Copyright (c) 2026 Vieuxpixels, all rights reserved. Pixel-UI Forever is free: use it, read its code, change your own copy, show it in your videos. Please don't republish it, modified or not, and don't reuse its code or drawings in another addon without asking me first. The full text is in [LICENSE](LICENSE).

The font is Montserrat, under the SIL Open Font License. Unofficial fan project, not affiliated with Blizzard Entertainment. World of Warcraft and its images belong to Blizzard Entertainment.
