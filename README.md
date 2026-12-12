# Five Nights at Freddy's: Security Breach Archipelago — alpha 0.9.1.17

### 📖 [Setup guide / Guide d'installation](SETUP_GUIDE.md) · ⬇️ [Download / Télécharger](../../releases) · 💬 [Discord](https://discord.gg/yqKUMMkWhr)

*(Version française plus bas)*

[Archipelago](https://archipelago.gg) world for **Five Nights at Freddy's: Security Breach** (PC, Steam): badges,
passes, Freddy's upgrades and more are shuffled with the other players of a multiworld. The mod runs on
[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) and comes with a launcher that installs everything.

> **Alpha**: a full game was played from start to goal, but expect bugs. Please report them on the Discord.

## Features

- **About 200 checks**: presents, messages, retro CDs, badge holders, story items and the 35 missions
  (messages, CDs and missions can be turned off).
- **Items**: a **progressive security badge** (each copy = one more security level), the passes (Daycare,
  Complimentary, Party Pass, Dance Pass, Mazercise and bowling tickets...), Freddy's upgrades (Monty's claws,
  Chica's voice box, Roxy's eyes), the flashlight, the Faz Camera, the Fazerblaster, Gregory's upgrades.
- **Bonuses** stored in a wheel (key **G**): flashlight, Freddy and Faz Camera refills, unlimited stamina (Gregory
  also runs faster), and a shock that stuns the animatronics around you.
- **Traps**: a StaffBot alert that sends the animatronics after you, a (harmless) jumpscare, broken save
  stations for a few minutes, an empty flashlight, a slowed-down Gregory, no running or jumping, and
  everything that can kill you or raise the alarm (StaffBots included) running faster for a short time. The
  length of the last three traps and the speeds (enemies, Gregory with the stamina bonus) are YAML options.
- **Goal**: an ending of your choice (any, Loading Dock, Fazer Blast, VIP, Burntrap, Alley, or all of them),
  plus, if you want, a number of presents, messages and retro CDs to collect.
- **Multiworld friendly**: the items that open the start of the Pizzaplex stay close to you (quick start), your
  progression items are balanced towards the start of the other games, missable locations never hold anything
  important, and Roxy's eyes (which skip to 6 AM) only come after Roxy. The Photo Pass (exit of the starting
  area) is shuffled between the starting areas of every FNaF SB in the multiworld.
- **DeathLink**, classic or "jumpscare" mode.
- In game: an Archipelago welcome card (key **H**) with your goal, a goal card at the end, the game's own pickup
  window showing what you found and for whom, and a lot of FNaF community references (rewritten messages,
  posters, a concert surprise, trap texts).
- A **PopTracker** pack (`FNaF_SB_AP_<version>.zip`) with every floor of the Pizzaplex.

Story items (Backstage Pass, Chica's green room Party Pass, Monty Mystery Mix, Damaged Head, Mazercise Control
Key, Photo Pass) are shuffled: picking one up in the world is only a check, and the story moves on when you
**receive** it from Archipelago, as if you had picked it up. Only the FazWatch and the screwdriver always stay at
their place.

## Requirements

- **Your own** copy of the game on Steam (Windows). The Ruin DLC is not part of the randomizer.
- [Archipelago 0.6](https://github.com/ArchipelagoMW/Archipelago/releases) or newer.

Install: see the **[setup guide](SETUP_GUIDE.md)** (launcher, apworld, YAML, connection).

## Not tested in game yet

These changes are new in this version and were only checked on generated seeds, not in a real game. If one of
them goes wrong, please tell us on the Discord:

- the security level kept while you leave a badge holder's room (and level 1 kept in the Daycare until you
  escape it);
- the Daycare badge being shuffled in solo games;
- the Party Pass of Chica's green room and the Monty Mystery Mix staying in your inventory;
- the Mazercise and bowling tickets being shuffled;
- the quick start in multiworld games;
- (0.9.1.1) missions that end without the game's usual signal are now caught up within a few seconds;
- (0.9.1.1) the Photo Pass landing in the starting area of another FNaF SB player;
- (0.9.1.2) the security level capped at 10 (the endo area badge holder could push it to 11 and crash the game);
- (0.9.1.3) the story moving on when you receive the Backstage Pass, Chica's Party Pass, the Mystery Mix, the
  Mazercise Control Key and the Photo Pass (tested in game with the Damaged Head only).
- (0.9.1.5) the game's flashlight kept (but put away) until you escape the Daycare;
- (0.9.1.5) story items received early waiting for the right moment: the Backstage Pass acts in the rehearsal
  room, the Damaged Head, Chica's Party Pass, the Mystery Mix and the Mazercise Control Key after Showtime.
- (0.9.1.7) the Complimentary Entry Pass placed on its own spot or in Chica's piñata of the exit hallway.
- (0.9.1.14) Chica's green room Party Pass kept out of your inventory until Showtime is over (Moon loop), and
  the Backstage Pass acting once its spot in the rehearsal room is opened;
- (0.9.1.14) the endo area and West Arcade badge holders, Chica's green room pass, the Monty Golf Faz Camera
  and the Fazer Blast prize counting as checks even when you already received their item;
- (0.9.1.14) DeathLink: a death caused by a DeathLink is never sent back (no more death loops between players).
- (0.9.1.14) retro CDs (they only appear at the end of the game) never holding an important item.
- (0.9.1.16) the Parts and Service spots (Freddy upgrade messages, Glam Roxy Figure) coming after Showtime in the
  logic: the Performance Disk can no longer end up behind the elevator it opens.
- (0.9.1.17) the Faz Camera is taken away during the black screen of the Vanny kidnapping (end of the Loading Dock) and given back when you leave through the vent: a flash there skipped the cutscene and broke the save.

## Known limitations (alpha)

- If a scene gets stuck (an animatronic or a door that does not move), press **F10**.
- Close the game before installing an update with the launcher.
- (0.9.1.15) Other UE4SS mods (GeoGuessr, Overdrive...) can crash or clash with this mod: untick them in the
  launcher's **Game mods** tab before an Archipelago game, and tick them back afterwards.

## Credits and license

- Code: Snokayy, MIT license (see [LICENSE](LICENSE)).
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT license) is shipped with the mod, unchanged.
- No game file is distributed, except images made from the game's textures: the wall posters (the game's
  poster sheets with our own pictures pasted on them) and the item icons and
  floor maps of the PopTracker pack (attached to each release).
- **AI**: AI is used for this project; it is vibe coding, but every piece of code is reviewed by a human to make sure everything is in order.
- **Not affiliated with Archipelago**: this is an independent project. If you run into a problem, join the [Discord](https://discord.gg/yqKUMMkWhr) or open an [issue on GitHub](../../issues); please don't ask for help on the official Archipelago Discord.
- Five Nights at Freddy's is a trademark of Scott Cawthon; Security Breach is developed by Steel Wool Studios.
  This fan project is not affiliated with them.

---

# Version française

Monde [Archipelago](https://archipelago.gg) pour **Five Nights at Freddy's: Security Breach** (PC, Steam) :
badges, passes, améliorations de Freddy et plus sont mélangés avec les autres joueurs d'un multiworld. Le mod
tourne sur [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) et un launcher installe tout.

> **Alpha** : une partie complète a été jouée jusqu'au goal, mais il reste des bugs. Signalez-les sur le Discord.

## Contenu

- **Environ 200 checks** : cadeaux, messages, CD rétro, porte-badges, objets de l'histoire et les 35 missions
  (messages, CD et missions désactivables).
- **Objets** : un **badge de sécurité progressif** (chaque exemplaire = un niveau de plus), les passes
  (garderie, Bon d'entrée gratuit, billets d'entrée, piste de danse, billets du Mazercise et du bowling...), les
  améliorations de Freddy (griffes de Monty, boîte vocale de Chica, yeux de Roxy), la lampe torche, la Faz
  Camera, le Fazerblaster, les améliorations de Gregory.
- **Bonus** rangés dans une roue (touche **G**) : recharges de la lampe, de Freddy et de la Faz Camera,
  endurance illimitée (Gregory court aussi plus vite), et un choc qui assomme les animatroniques autour de toi.
- **Pièges** : une alerte du StaffBot qui envoie les animatroniques sur toi, un screamer (sans danger), des
  bornes de sauvegarde en panne quelques minutes, une lampe à plat, Gregory au ralenti, ni course ni saut,
  et tout ce qui peut te tuer ou donner l'alerte (StaffBots compris) plus rapide pendant un court moment. La
  durée des trois derniers pièges et les vitesses (ennemis, Gregory avec le bonus d'endurance) se règlent dans
  le YAML.
- **Objectif** : la fin de ton choix (n'importe laquelle, quai de chargement, Fazer Blast, VIP, Burntrap,
  ruelle, ou toutes), plus, si tu veux, un nombre de cadeaux, de messages et de CD rétro à ramasser.
- **Pensé pour le multiworld** : les objets qui ouvrent le début du Pizzaplex restent près de toi (début rapide),
  tes objets de progression sont ramenés vers le début des autres jeux, les emplacements ratables ne contiennent
  jamais rien d'important, et les yeux de Roxy (qui font passer à 6 h) n'arrivent qu'après Roxy. Le pass photo
  (sortie de la zone de départ) est mélangé entre les zones de départ de tous les FNaF SB du multiworld.
- **DeathLink**, classique ou en mode « screamer ».
- En jeu : une carte de bienvenue Archipelago (touche **H**) avec ton objectif, une carte de fin au goal, la
  fenêtre de ramassage du jeu qui affiche ce que tu as trouvé et pour qui, et plein de références de la commu
  FNaF (messages réécrits, affiches, une surprise au concert, textes des pièges).
- Un pack **PopTracker** (`FNaF_SB_AP_<version>.zip`) avec tous les étages du Pizzaplex.

Les objets de l'histoire (pass coulisses, billet d'entrée de la loge de Chica, Mystery Mix de Monty, tête abîmée,
clé de contrôle du Mazercise, pass photo) sont mélangés : les ramasser dans le monde n'est qu'un check, et
l'histoire avance quand tu les **reçois** d'Archipelago, comme si tu les avais ramassés. Seuls la FazWatch et le
tournevis restent toujours à leur place.

## Prérequis

- **Ta propre** copie du jeu sur Steam (Windows). Le DLC Ruin ne fait pas partie du randomizer.
- [Archipelago 0.6](https://github.com/ArchipelagoMW/Archipelago/releases) ou plus récent.

Installation : voir le **[guide d'installation](SETUP_GUIDE.md)** (launcher, apworld, YAML, connexion).

## Pas encore testé en jeu

Ces changements sont nouveaux dans cette version et n'ont été vérifiés que sur des seeds générées, pas dans
une vraie partie. Si l'un d'eux pose problème, dites-le sur le Discord :

- le niveau de sécurité gardé le temps de sortir de la salle d'un porte-badge (et le niveau 1 gardé dans la
  garderie jusqu'à ce que tu t'en échappes) ;
- le badge de la garderie mélangé en partie solo ;
- le billet d'entrée de la loge de Chica et le Mystery Mix de Monty qui restent dans ton inventaire ;
- les billets du Mazercise et du bowling mélangés ;
- le début rapide en multiworld ;
- (0.9.1.1) les missions qui se terminent sans le signal habituel du jeu, maintenant rattrapées en quelques
  secondes ;
- (0.9.1.1) le pass photo qui tombe dans la zone de départ d'un autre joueur FNaF SB ;
- (0.9.1.2) le niveau de sécurité plafonné à 10 (le porte-badge des endos pouvait le mettre à 11 et faire planter le jeu) ;
- (0.9.1.3) l'histoire qui avance à la réception du pass coulisses, du billet de la loge de Chica, du Mystery Mix,
  de la clé du Mazercise et du pass photo (testé en jeu avec la tête abîmée seulement).
- (0.9.1.5) la lampe du jeu gardée (mais rangée) jusqu'à la sortie de la garderie ;
- (0.9.1.5) les objets d'histoire reçus en avance qui attendent le bon moment : le pass coulisses agit dans la
  salle de répétition, la tête abîmée, le billet de la loge de Chica, le Mystery Mix et la clé du Mazercise après
  Showtime.
- (0.9.1.7) le billet d'entrée placé à sa place ou dans la piñata de Chica du couloir de sortie.
- (0.9.1.14) le billet de la loge de Chica gardé hors de ton inventaire jusqu'à la fin de Showtime (Moon en
  boucle), et le pass coulisses qui agit une fois son emplacement de la salle de répétition ouvert ;
- (0.9.1.14) les porte-badges des endos et de l'arcade ouest, le billet de la loge de Chica, la Faz Camera du
  Monty Golf et le prix de Fazer Blast qui comptent comme checks même si tu as déjà reçu leur objet ;
- (0.9.1.14) DeathLink : une mort causée par un DeathLink n'est jamais renvoyée (plus de morts en boucle entre
  joueurs).
- (0.9.1.14) les CD rétro (ils n'apparaissent qu'à la fin du jeu) qui ne contiennent jamais d'objet important.
- (0.9.1.16) les emplacements de Pièces et Entretien (messages des améliorations de Freddy, figurine de Roxy Glam)
  placés après Showtime dans la logique : le disque du spectacle ne peut plus se retrouver derrière l'ascenseur
  qu'il ouvre.
- (0.9.1.17) la Faz Camera est retirée pendant l'écran noir de l'enlèvement par Vanny (fin du quai de chargement) et rendue à la sortie du conduit : un flash à ce moment sautait la cinématique et cassait la sauvegarde.

## Limites connues (alpha)

- Si une scène reste coincée (un animatronique ou une porte qui ne bouge plus), appuie sur **F10**.
- Ferme le jeu avant d'installer une mise à jour avec le launcher.
- (0.9.1.15) Les autres mods UE4SS (GeoGuessr, Overdrive...) peuvent planter ou gêner ce mod : décoche-les dans
  l'onglet **Mods du jeu** du launcher avant une partie Archipelago, et recoche-les après.

## Crédits et licence

- Code : Snokayy, licence MIT (voir [LICENSE](LICENSE)).
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (licence MIT) est fourni avec le mod, sans modification.
- Aucun fichier du jeu n'est distribué, sauf des images faites à partir des textures du jeu : les affiches
  murales (les planches d'affiches du jeu avec nos images collées dessus) et les
  icônes et plans d'étage du pack PopTracker (joint à chaque release).
- **IA** : l'IA est utilisée pour ce projet ; c'est du vibe coding, mais chaque code est examiné par un humain pour vérifier que tout est en ordre.
- **Non affilié à Archipelago** : c'est un projet indépendant. En cas de problème, rejoins le [Discord](https://discord.gg/yqKUMMkWhr) ou ouvre un [rapport sur GitHub](../../issues) ; ne demande pas d'aide sur le Discord officiel d'Archipelago.
- Five Nights at Freddy's est une marque de Scott Cawthon ; Security Breach est développé par Steel Wool
  Studios. Ce projet de fan n'est pas affilié à eux.
