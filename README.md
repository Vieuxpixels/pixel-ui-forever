# Pixel-UI Forever

![Pixel-UI, Alliance side](.github/images/alliance.jpg)

**English**: [What you can do](#what-you-can-do-with-it) · [Install](#install) · [Chat commands](#chat-commands) · [Report a bug](#something-is-broken)

**[Lire en français](#pixel-ui-forever-en-français)** : [Ce que tu peux faire](#ce-que-tu-peux-faire-avec) · [Installation](#installation) · [Commandes du chat](#commandes-du-chat) · [Signaler un bug](#quelque-chose-ne-marche-pas)

A complete interface for World of Warcraft: Forever (client 1.60.1), in the colors of your faction. Action bars, unit frames, party and raid, cast bars, minimap, bags, chat, enemy bars and the game's windows, in English and French. Type `/pui` in game.

Made to match [Pixel-Hub Forever](https://github.com/Vieuxpixels/pixel-hub-forever). Neither needs the other.

## New in 0.28.5

- **Class spirits** — The crest between the player and target portraits now shows your class in your faction’s colors. All nine classes have Horde and Alliance designs.
- **Druids** — Shift into Bear, Cat, Travel, Aquatic, Moonkin, Tree of Life or Flight Form and the emblem changes with you, even in combat. Returning to humanoid form restores the Nature emblem.
- **Classic crest** — Class spirits are on by default. Uncheck **Class spirit** in `/pui` → General to bring back the original crest.

![Class spirits and druid forms — Horde](.github/images/esprits-horde.png)

![Class spirits and druid forms — Alliance](.github/images/esprits-alliance.png)

## New in 0.28.4

- **Action bars** — To reduce blocked actions in combat, Pixel-UI waits until combat ends to refresh key labels, macro names and button borders after an action changes. Pixel-UI’s slot backgrounds still follow drag and drop.
- **Player buffs** — Open `/pui` → Unit frames to preview 8, 16 or 32 sample icons and resize them live. Move mode shows the rows above your portrait. Default size restores 100%.

## New in 0.28.3

- **Search in /pui** — Type “target” and click a result to open the page and highlight the setting. Press Enter to open the first match.
- **Target of target** — Under Unit frames, show it whenever it exists, hide it in combat or keep it hidden.
- **Your buffs** — Under Unit frames, choose the top right, above your portrait or both. Larger icons above your portrait fill up to four rows of eight. Your pet moves to the left and your cast bar to the right. Reload the UI after changing this setting.
- **My effects on target** — Enable this under Role to see your spells once above the target frame. Your personal row replaces the row of debuffs from all players. The target’s buffs stay visible.

## New in 0.28.2

- **Move frames together** — Open `/pui`, choose **Move elements**, then Shift-click several frames. Drag the selection to move them together and keep their spacing.
- **Spacing guides** — Overlapping areas turn red as you drag. Labels show the distance to nearby frames in pixels.
- **Favorite layouts** — Save several layouts per character under **Profiles**. Use the thumbnail to pick a layout, then rename, update or delete it. **Undo last layout** restores the previous layout for the same role and profile, even after a reload.
- **Combat preview** — Open **General** outside combat to check the positions of a sample target, boss, cast bars and alert. The preview closes when combat starts.
- **Minimap** — When placed automatically in the bottom right, the minimap moves up to clear action bars and bags.
- **Reliability** — If one function fails while handling an event, the remaining functions for that event still run.

## New in 0.28.1

- **Action bars** — No more protected-action errors when the pet bar, stance bar or other action bars show or hide (target changes, pets, forms, vehicles, leaving combat). The game's Edit Mode can place its bars again without being blocked.

## New in 0.28.0

- **Cursor halo** — Type `/pui` and open **Convenience** to turn on a soft glow in your faction’s colours. Choose its size, show it only in combat or keep it on all the time, and toggle the click ripple separately.
- **Minimap** — Hover to see the place name and coordinates. Click **+** to draft a message for your group, then press Enter when you’re ready.
- **Chat** — Click **My position** to insert your location into the message you’re writing, including a whisper. Coordinates depend on the map data available in your zone.
- **Move elements** — Shift-click several bars to align their left edges or centres. The last bar you select is the reference. Choose at least three bars to make the vertical gaps equal. One undo restores the whole selection.
- **Key bindings** — Under **Bars**, choose **Assign keys on hover**. Hover over an action button and press a key. If it’s taken, you’ll see the current action. Press the key again to replace it or press Esc to leave.
- **Talents** — When the game provides the number of unspent points, it appears on the Talents button in place of the large reminder. Hover for details.
- **Damage meter** — The meter fits one to six rows and adjusts its height after combat. You can turn off automatic sizing and the talent badge under **Convenience**.

## New in 0.27.9

This version is all about "Move elements".

- **"Detach" now really detaches**: the piece stays where you put it, even right next to another one. Before, a cast bar went back to following its neighbor as soon as you dropped it close by. "Attach" makes it snap again
- **Undo**: a new button takes back your last moves, sizes and detachments one by one, and "Reset all" too, until your next `/reload`
- **Arrows** to nudge a piece by one pixel
- **The tools stay out of the way**: they settle in a free spot next to the piece you picked, instead of covering its neighbors
- **Less clutter**: small pieces only show their name when you hover or pick them

## New in 0.27.8

- **Away screen**: go AFK and the interface makes way for your character in 3D, in front of your faction's emblem, with the time and how long you have been away. Everything comes back as soon as you move
- **Combat log in the chat**: a new "Fight" tab shows the game's combat log, and its floating window is hidden while the tab is on
- **Zone names**, on foot or on a mount: the name of the zone or place you enter now shows in the same style as on a flight path
- **Breath bar** under water, in the same look. Fatigue and feign death bars too
- Each one can be turned off in `/pui`: the tab on the "Chat" page, the rest on the "Map, windows" page

## New in 0.27.7

- **Action bars, your way**: on the "Each bar" page in `/pui`, keep bars 1 to 3 in one block, or detach them and put each one where you want. Choose the number of buttons, buttons per row and size of each bar. Nothing changes until you choose it
- **Flight panel**: on a flight path, see the zone and town you fly over, your destination, the time left and a bar that fills until you land. The first time you fly a route, the time is an estimate ("about"). Flight times then adjust as you use them: fly a route from start to end and its real time is remembered for all your characters
- **Escape** leaves "Move elements"

## New in 0.27.6

- **Choose the size of the chat text**, from 10 to 28, on the "Chat" page of `/pui`. It changes right away, and "Same as the game" is still the default
- **The "About" page** now lists my other addons, with their addresses to copy

## New in 0.27.5

- **A guided setup** the first time you log in: look, size, role, screen, fight and chat, with a small live preview of your screen. Already using Pixel-UI? Nothing changes, and `/pui setup` opens it
- **Share your interface with a code**, on the "Sharing" page. A code you receive is checked and described before it is applied, and one button brings your own settings back. It holds no name, no watched words, no replies and no spells
- **Chat**: search your messages, and pick from quick replies you can edit
- **Shamans**: the time left on each totem, under the totem bar, with a red outline for the last 10 seconds

![New in 0.27.5, Horde side](.github/images/horde-new.jpg)

![New in 0.27.5, Alliance side](.github/images/alliance-new.jpg)

## Alliance

![In game, Alliance side](.github/images/alliance-screen.jpg)

![Party, raid, minimap and quests, Alliance side](.github/images/alliance-group.jpg)

![The /pui window, Alliance side](.github/images/alliance-settings.jpg)

![Helpers for the fight, Alliance side](.github/images/alliance-helpers.jpg)

## Horde

![Pixel-UI, Horde side](.github/images/horde.jpg)

![In game, Horde side](.github/images/horde-screen.jpg)

![Party, raid, minimap and quests, Horde side](.github/images/horde-group.jpg)

![The /pui window, Horde side](.github/images/horde-settings.jpg)

![Helpers for the fight, Horde side](.github/images/horde-helpers.jpg)

My game runs in French, so the screenshots do too: the addon is in English on an English client. The party and raid frames are the built-in preview, filled with my own character. The pictures marked "Simulated" are drawn over a real screenshot, because I had no capture of that moment yet. The settings pictures are from 0.27.3: the "Sharing" page came after.

## What you can do with it

- Drag every piece where you want it. They snap to each other, and a piece dropped against another one follows it
- Resize one piece with the mouse wheel, or everything at once with `/pui 90`
- Hide bars until you hover them, hide empty slots, keybinds or macro names
- Put the minimap top right or bottom right, the rest makes room for it
- Keep one setup for the whole account, or one per character
- Turn off any part you don't want
- Pick a role, Damage, Tank or Healing, each with its own layout: damage and healing meters, cooldowns, aggro colors and threat table, compact healing group and healing keys. "None" is the default
- Read a tidier chat, with tabs for whispers, group, guild, channels, group ads and loot, a search and quick replies
- Send your whole setup to a friend as a code
- See what you forgot before a fight and click to fix it, follow your weapon swings, spot the casts you can't interrupt, keep an eye on a focus target, see how long your totems have left. Healers see when their mana starts coming back. Each of these has its own checkbox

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

I also make [Pixel-Cards Forever](https://github.com/Vieuxpixels/pixel-cards-forever), an album of 425 Warcraft cards to collect while you play.

The addon is also on [CurseForge](https://www.curseforge.com/wow/addons/pixel-ui-forever). It's the easy way: the CurseForge app installs it and keeps it up to date.

## Chat commands

Type these in the chat.

| Command | What it does |
| --- | --- |
| `/pui` | Open or close the settings |
| `/pui setup` | Run the guided setup again |
| `/pui share` | Your code, and the place to paste one |
| `/pui 90` | Size of the whole interface, from 60 to 150 % |
| `/pui test` | Preview the party and raid frames without a group |
| `/pui check` | Compare the meters' totals with the sum of their spells |

## What I have tested

I have played with it solo, in combat, on both sides. The roles, the chat and the combat helpers have only been played solo. New in 0.27.5: I have used the guided setup, the search, the quick replies and the totem timers in game, but the totem timers not in a fight yet, and pasting a code is only checked outside the game. The party, raid, boss and healing frames have not been in a real dungeon yet: if you group up, tell me how it went.

## Something is broken

Open an [issue](../../issues/new/choose), in English or French. Your class, your screen size and a screenshot help a lot.

## Licence

Copyright (c) 2026 Vieuxpixels, all rights reserved. Pixel-UI Forever is free: use it, read its code, change your own copy, show it in your videos. Please don't republish it, modified or not, and don't reuse its code or drawings in another addon without asking me first. The full text is in [LICENSE](LICENSE).

The font is Montserrat, under the SIL Open Font License. Unofficial fan project, not affiliated with Blizzard Entertainment. World of Warcraft and its images belong to Blizzard Entertainment.

---

# Pixel-UI Forever en français

Une interface complète pour World of Warcraft: Forever (client 1.60.1), aux couleurs de ta faction. Barres d'action, portraits, groupe et raid, barres d'incantation, minicarte, sacs, discussion, barres des ennemis et fenêtres du jeu, en français et en anglais. En jeu, tape `/pui`.

Faite pour aller avec [Pixel-Hub Forever](https://github.com/Vieuxpixels/pixel-hub-forever). Chacun marche sans l'autre. Les images des deux camps sont plus haut ; le groupe et le raid y sont l'aperçu intégré, rempli avec mon propre personnage.

## Nouveautés de la 0.28.5

- **Esprits de classe** — Le blason entre ton portrait et celui de ta cible affiche désormais ta classe aux couleurs de ta faction. Chacune des neuf classes a une version Horde et une version Alliance.
- **Druide** — L’emblème change dès que tu passes en forme d’ours, de félin, de voyage, aquatique, de sélénien, d’arbre de vie ou de vol, même en combat. En reprenant ta forme humanoïde, tu retrouves l’emblème Nature.
- **Blason classique** — Les esprits sont activés par défaut. Décoche **Esprit de classe** dans `/pui` → Général pour retrouver le blason d’origine.

![Esprits de classe et formes du druide — Horde](.github/images/esprits-horde.png)

![Esprits de classe et formes du druide — Alliance](.github/images/esprits-alliance.png)

## Nouveautés de la 0.28.4

- **Barres d’action** — Pour limiter les erreurs d’action protégée en combat, Pixel-UI attend la fin du combat pour actualiser les raccourcis, les noms de macros et les contours après un changement de sort. Les cases de Pixel-UI suivent toujours le glisser-déposer.
- **Buffs du joueur** — Dans `/pui` → Portraits, choisis 8, 16 ou 32 icônes de démonstration et ajuste leur taille en direct. Le mode déplacement montre les rangées au-dessus du portrait. Taille initiale rétablit 100 %.

## Nouveautés de la 0.28.3

- **Recherche dans /pui** — Tape « cible » et clique sur un résultat pour ouvrir la page et voir le réglage en surbrillance. Entrée ouvre le premier résultat.
- **Cible de la cible** — Dans Portraits, choisis de l’afficher quand elle existe, de la masquer en combat ou de la masquer en permanence.
- **Tes améliorations** — Dans Portraits, choisis le coin supérieur droit, le dessus de ton portrait ou les deux. Au-dessus du portrait, les icônes agrandies se rangent sur quatre lignes de huit au maximum. Le familier passe à gauche et ta barre d’incantation à droite. Recharge l’interface après ce changement.
- **Mes effets sur la cible** — Active cette option dans Rôle pour afficher tes sorts une seule fois au-dessus du portrait ennemi. Ta rangée personnelle remplace celle des affaiblissements de tous les joueurs. Les améliorations de la cible restent visibles.

## Nouveautés de la 0.28.2

- **Déplacement en groupe** — Dans `/pui`, choisis **Déplacer les éléments**. Fais Maj + clic sur plusieurs cadres, puis glisse la sélection pour conserver leurs écarts.
- **Repères** — Pendant le déplacement, les zones qui se chevauchent apparaissent en rouge. Les distances aux cadres voisins s’affichent en pixels.
- **Dispositions favorites** — Dans **Profils**, enregistre plusieurs dispositions par personnage. Une miniature t’aide à choisir. Tu peux renommer, mettre à jour ou supprimer un favori. **Annuler l’application** restaure la disposition précédente du même rôle et du même profil, même après rechargement.
- **Aperçu de combat** — Dans **Général**, vérifie hors combat la place de la cible, du boss, des incantations et d’une alerte fictive. L’aperçu se ferme à l’entrée en combat.
- **Minicarte** — En bas à droite, la minicarte en placement automatique remonte pour éviter les barres et les sacs.
- **Fiabilité** — Si une fonction échoue pendant un événement, les autres fonctions qui suivent cet événement continuent de s’exécuter.

## Nouveau dans la 0.28.1

- **Barres d’action** — Plus d’erreur d’action protégée quand la barre du familier, des postures ou les autres barres se montrent ou se cachent (changement de cible, familier, formes, véhicule, sortie de combat). Le mode Édition du jeu replace ses barres sans être bloqué.

## Nouveau dans la 0.28.0

- **Halo du curseur** — Ouvre `/pui` puis **Confort** pour activer une lueur diffuse aux couleurs de ta faction. Règle son diamètre, affiche-la en permanence ou seulement en combat et choisis si un cercle apparaît au clic.
- **Minicarte** — Survole-la pour lire le nom du lieu et tes coordonnées. Clique sur le **+** pour préparer un message au groupe. Tu l’envoies avec Entrée.
- **Discussion** — Clique sur **Ma position** pour ajouter ta position au message en cours, même en murmure. Les coordonnées sont disponibles là où le jeu les fournit.
- **Déplacer les éléments** — Sélectionne plusieurs barres avec **Maj + clic** pour les aligner à gauche ou les centrer sur la dernière sélectionnée. À partir de trois barres, tu peux égaliser les espaces verticaux. **Annuler** rétablit toutes leurs positions en un clic.
- **Raccourcis** — Dans **Barres**, clique sur **Attribuer les raccourcis au survol**. Survole un bouton et presse une touche. Si elle est prise, tu vois l’action associée. Répète la touche pour la remplacer ou appuie sur Échap pour quitter.
- **Talents** — Quand le jeu fournit le nombre de points à dépenser, ce chiffre remplace la grande bulle sur le bouton Talents. Survole le bouton pour voir le détail.
- **Compteur de dégâts** — Sa hauteur s’adapte hors combat aux joueurs du classement, d’une à six lignes. Dans **Confort**, tu peux désactiver la hauteur automatique et le chiffre sur le bouton Talents.

## Nouveau dans la 0.27.9

Cette version améliore « Déplacer les éléments ».

- **« Détacher » détache vraiment** : l'élément reste où tu le poses, même tout près d'un autre. Avant, une barre d'incantation se remettait à suivre sa voisine dès que tu la posais à côté. « Rattacher » lui rend l'aimant
- **Annuler** : un nouveau bouton revient en arrière geste par geste sur les déplacements, les tailles et les éléments détachés, et aussi sur « Tout replacer », jusqu'au prochain `/reload`
- **Des flèches** pour décaler un élément d'un pixel
- **Des outils qui ne gênent plus** : ils se placent dans un endroit libre près de l'élément choisi, au lieu de cacher ses voisins
- **Un écran plus clair** : les petits éléments n'affichent leur nom qu'au survol ou une fois choisis

## Nouveau dans la 0.27.8

- **Écran d'absence** : quand tu passes ABS, l'interface laisse la place à ton personnage en 3D devant l'emblème de ta faction, avec l'heure et la durée de ton absence. Tout revient dès que tu bouges
- **Journal de combat dans la discussion** : un nouvel onglet « Combat » affiche le journal du jeu, et sa fenêtre flottante est cachée tant que l'onglet est coché
- **Nom des régions**, à pied ou sur une monture : la région ou le lieu où tu entres s'affiche dans le même style que pendant un vol
- **Barre de respiration** sous l'eau, dans le même style. Les barres de fatigue et de mort simulée aussi
- Tout se coupe dans `/pui` : l'onglet dans la page « Discussion », le reste dans « Carte, fenêtres »

## Nouveau dans la 0.27.7

- **Tes barres d'action comme tu veux** : dans `/pui`, page « Chaque barre », garde les barres 1 à 3 en un seul bloc, ou détache-les pour placer chacune où tu veux. Choisis le nombre de boutons, les boutons par ligne et la taille de chaque barre. Rien ne change tant que tu n'y touches pas
- **Panneau de vol** : pendant un trajet, la région et la ville survolées, la destination, le temps restant et une barre qui avance jusqu'à l'arrivée. La première fois, le temps est estimé (« environ »). Les temps de trajet s'ajustent ensuite à l'usage : une fois un trajet fait en entier, sa vraie durée est retenue pour tous tes personnages
- **Échap** quitte « Déplacer les éléments »

## Nouveau dans la 0.27.6

- **Choisis la taille du texte de la discussion**, de 10 à 28, dans la page « Discussion » de `/pui`. Elle change tout de suite, et « Comme le jeu » reste le réglage de départ
- **La page « À propos »** rappelle maintenant mes autres addons, avec leurs adresses à copier

## Nouveau dans la 0.27.5

- **Un assistant** au premier lancement : apparence, taille, rôle, écran, combat et discussion, avec un petit aperçu de ton écran en direct. Tu as déjà Pixel-UI ? Rien ne change, et `/pui assistant` l'ouvre
- **Partage ton interface par un code**, page « Partage ». Un code reçu est contrôlé et décrit avant d'être appliqué, et un bouton rend tes réglages d'avant. Il ne contient ni nom, ni mots surveillés, ni réponses, ni sorts
- **Discussion** : cherche dans tes messages, et choisis parmi des réponses toutes prêtes que tu peux modifier
- **Chamans** : le temps qui reste à chaque totem, sous la barre de totems, avec un contour rouge les 10 dernières secondes

![Nouveau dans la 0.27.5, côté Horde](.github/images/horde-new-fr.jpg)

![Nouveau dans la 0.27.5, côté Alliance](.github/images/alliance-new-fr.jpg)

## Ce que tu peux faire avec

- Placer chaque élément où tu veux. Ils s'aimantent entre eux, et un élément posé contre un autre le suit
- Changer la taille d'un élément à la molette, ou de tout d'un coup avec `/pui 90`
- Cacher les barres jusqu'au survol, cacher les cases vides, les raccourcis ou les noms de macros
- Mettre la minicarte en haut ou en bas à droite, le reste lui fait de la place
- Garder un réglage pour tout le compte, ou un par personnage
- Couper ce dont tu ne veux pas
- Choisir un rôle, Dégâts, Tank ou Soins, chacun avec sa disposition : compteurs de dégâts et de soins, recharges, couleurs d'aggro et tableau de menace, groupe de soin compact et touches de soin. « Aucun » par défaut
- Lire une discussion mieux rangée, avec des onglets pour les murmures, le groupe, la guilde, les canaux, les annonces de groupe et le butin, une recherche et des réponses toutes prêtes
- Envoyer tous tes réglages à un ami, sous forme de code
- Voir ce que tu as oublié avant un combat et cliquer pour le lancer, suivre tes coups d'arme, repérer les sorts impossibles à couper, surveiller un focus, savoir combien de temps il reste à tes totems. Les soigneurs voient quand leur mana remonte. Chaque aide a sa case à cocher

![Les aides de combat, côté Alliance](.github/images/alliance-helpers-fr.jpg)

![Les aides de combat, côté Horde](.github/images/horde-helpers-fr.jpg)

Les images marquées « Simulation » sont dessinées sur une vraie capture, faute d'avoir encore photographié ce moment.

Elle s'adapte au 1080p, au 1440p, à la 4K et aux écrans larges. Je joue en 1440p ; les autres tailles ne sont vérifiées qu'en dehors du jeu pour l'instant.

## Installation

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

Je fais aussi [Pixel-Cards Forever](https://github.com/Vieuxpixels/pixel-cards-forever), un album de 425 cartes de Warcraft à collectionner en jouant.

L'addon est aussi sur [CurseForge](https://www.curseforge.com/wow/addons/pixel-ui-forever). C'est le plus simple : l'application CurseForge l'installe et le tient à jour.

## Commandes du chat

À taper dans le chat.

| Commande | À quoi ça sert |
| --- | --- |
| `/pui` | Ouvrir ou fermer les réglages |
| `/pui assistant` | Relancer l'assistant |
| `/pui partage` | Ton code, et la case pour en coller un |
| `/pui 90` | Taille de toute l'interface, de 60 à 150 % |
| `/pui test` | Aperçu des cadres de groupe et de raid, sans être en groupe |
| `/pui verif` | Comparer les totaux des compteurs à la somme de leurs sorts |

## Ce que j'ai essayé

J'y ai joué en solo, en combat, dans les deux camps. Les rôles, la discussion et les aides de combat n'ont été essayés qu'en solo. Dans la 0.27.5, l'assistant, la recherche, les réponses toutes prêtes et la durée des totems ont été essayés en jeu, mais pas encore les totems en plein combat ; coller un code n'est vérifié qu'en dehors du jeu. Les cadres de groupe, de raid, de boss et de soin n'ont pas encore vu de vrai donjon : si tu joues en groupe, dis-moi comment ça s'est passé.

## Quelque chose ne marche pas

Ouvre un [signalement](../../issues/new/choose), en français ou en anglais. Ta classe, la taille de ton écran et une capture aident beaucoup.

## Licence

Copyright (c) 2026 Vieuxpixels, tous droits réservés. Pixel-UI Forever est gratuit : utilise-le, lis son code, modifie ta propre copie, montre-le dans tes vidéos. Merci de ne pas le republier, modifié ou non, et de ne pas reprendre son code ou ses dessins dans un autre addon sans me demander d'abord. Le texte complet est dans [LICENSE](LICENSE).

La police est Montserrat, sous licence SIL Open Font. Projet de fan, non officiel, sans lien avec Blizzard Entertainment. World of Warcraft et ses images appartiennent à Blizzard Entertainment.
