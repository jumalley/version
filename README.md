# Version Repository for adminmenu

This repository is auto-updated from [adminmenu](https://github.com/jumalley/adminmenu) using GitHub Actions.

![Latest Version](https://img.shields.io/badge/Latest%20Version-v1.2.479-brightgreen)
![Auto Updated](https://img.shields.io/badge/Status-Auto%20Updated-blue)

Each push to the `main` branch:
- Auto-increments the version in `fxmanifest.lua`
- Generates a zip + GitHub Release
- Stores changes in `adminmenu.json` and below

## 📌 Changelog History

<details>
<summary><strong>v1.2.479</strong> – 2027-01-02</summary>

## Investigations, bans to approve, screen of the players, control tower, and many fixes

**New**

- Seconds before a report: the game of a watched player keeps its last 30 seconds in memory; they are joined to a report against that player, or sent when the staff asks
- Investigations: several players, their reports, videos, sanctions and exchanges on one page, with a conclusion
- Bans to approve: a moderator proposes a ban, an admin accepts or refuses it with the record and the videos in view
- Wall of screens in the web panel: several watched players at once
- Automatic photo of the screen when the suspicious signals of a player alert the staff; never a sanction by itself
- Good points: thank a player from their profile; they are seen beside applications and when a sanction is decided
- Reports on Discord, both ways: each report opens a thread, the staff answers there and the player reads it in game (with your own bot)
- Screen of a player: watch their game live, take a photo or record a video, in game and from the web panel; usable as evidence of a sanction
- Control tower: one live journal of what happens between the players, money sent, items and vehicles handed over, hirings, calls, deaths, with filters, in the menu and the web panel
- Find a player from an item, a phone number, a serial number, a plate, an IBAN or a name
- Behaviour: who a player deals with the most, when they play, and the regulars who stopped coming, with what happened just before
- Polls: ask the players a question, they answer in game with /poll, one vote per person; live results in the menu and the web panel
- Import the bans, warnings and notes of txAdmin, EasyAdmin or your framework: read what will be added before you confirm, and take an import back if needed
- File for the support in one click: versions, scripts, last errors and settings changed, without any password or key
- File of a player: everything the server knows about a person, every character included, on one page to print, save as a PDF or download. One copy for the staff, one for the player who asks for their data (GDPR)
- Erase everything about a person who asks for it, in every table of the server; the sanctions stay unless you say otherwise
- Scripts to update: the menu tells which version of a recognised script is published, whether it was tested with the menu, and alerts the staff once for each new version
- esx_inventory, the inventory of ESX itself, is recognised: items, weapons, inventory of a player opened by the staff, kits, refunds, backups
- qb-garages: the real list of garages, impound with its price, and no more duplicate of a vehicle that is out in the streets
- esx_weather: the official one of ESX works too (weather, time, freeze), as well as the one of Randolio
- Several reports about one scene can be handled as one: one answer reaches everybody
- Staff planning: the hours when reports arrive, and the hours where somebody is missing
- New players: a welcome window at the first connection, and for the staff the list of who just arrived
- /myspace: each player reads their own reports, sanctions, good points, events and polls on one page
- New for you: after an update, the menu shows each staff member the new functions they may use

**Better**

- The staff no longer sees what they may not use, and the simple view keeps the everyday lines only (Show everything brings the rest back)
- Giving an item or a kit: the menu says when the inventory refused it (unknown item, no room left) instead of announcing a success
- Kits and locked inventories: the messages are in the language of the menu
- Jobs with the same label (QBCore has three “LS Customs”): their technical name is added, and the list no longer changes order
- Big servers: list of reports, connections, history, vehicles, storages and live map open much quicker with tens of thousands of characters
- When the server or the database does not answer, the screens say so instead of staying empty
- Bring and Go to work at any distance, and with the vehicle
- An older config/detect.lua recognises the scripts added since
- Reports: the card of a vehicle or a player opens under the conversation instead of over it, and the button shows that the action worked

**Fixed**

- List of offline players: empty on some databases, mostly QBCore, when their tables sort the letters in another way
- esx_addonaccount: money of a company could not be added, removed or set
- ESX: a name, a date of birth or a sex changed by the staff was only seen after the player came back
- rcore_casino: its actions always answered with a failure
- Qbox: Heal treated the wounds but not the health
- ESX: Revive did nothing when esx_death did not know the player was dead
- mumble-voip, saltychat, qs-inventory and qs-vehiclekeys: a script error when they had nothing to answer
- Erasing a character also removed the sanctions and notes that a former staff member had given to other players
- Erasing or moving the data of a connected player: the framework wrote them back; the player is now disconnected first
- Refunds could be given twice when the database was cut at the wrong time
- The inventory put aside for the staff duty could be lost when the player left or the server stopped at the wrong time
- An inventory is never emptied when its backup could not be written
- Moderators could change the health of a higher grade, or move them
- Forged amounts sent by a cheater (not a number, endless) are refused everywhere
- Copying the look of another player applied it to the wrong character
- Searches with a “-” or a “[” found nothing
- Web panel: an emptied text field kept its old value
- Heal, Revive, Kill and Extinguish now say what really happened
- First start and updates: no more error about the tables of the menu
- Web panel: the duration 1mo (one month) shown as an example for a ban was refused
- A first connection is counted once the player is really in the game, and its alert shows the right ID

<details>
<summary>Français</summary>

## Enquêtes, bannissements à valider, écran des joueurs, tour de contrôle et de nombreuses corrections

**Nouveau**

- Les secondes d’avant : le jeu d’un joueur surveillé garde ses 30 dernières secondes en mémoire ; elles sont jointes à un signalement contre lui, ou envoyées quand le staff le demande
- Enquêtes : plusieurs joueurs, leurs signalements, vidéos, sanctions et échanges sur une page, avec une conclusion
- Bannissements à valider : un modérateur propose un bannissement, un admin l’accepte ou le refuse avec le dossier et les vidéos sous les yeux
- Mur d’écrans dans le panneau web : plusieurs joueurs surveillés à la fois
- Photo automatique de l’écran quand les signaux suspects d’un joueur alertent le staff ; jamais de sanction automatique
- Points positifs : remerciez un joueur depuis son profil ; ils s’affichent à côté de ses candidatures et au moment de décider d’une sanction
- Signalements sur Discord, dans les deux sens : chaque signalement ouvre un fil, le staff y répond et le joueur le lit en jeu (avec votre propre bot)
- Écran d’un joueur : regardez son jeu en direct, prenez une photo ou enregistrez une vidéo, en jeu et depuis le panneau web ; utilisable comme preuve d’une sanction
- Tour de contrôle : un seul journal en direct de ce qui se passe entre les joueurs, argent envoyé, objets et véhicules donnés, recrutements, appels, morts, avec des filtres, dans le menu et le panneau web
- Retrouver un joueur à partir d’un objet, d’un numéro de téléphone, d’un numéro de série, d’une plaque, d’un IBAN ou d’un nom
- Comportement : avec qui un joueur échange le plus, à quelles heures il joue, et les habitués qui ne viennent plus, avec ce qui s’est passé juste avant
- Sondages : posez une question aux joueurs, ils répondent en jeu avec /poll, un vote par personne ; résultats en direct dans le menu et le panneau web
- Importer les bannissements, avertissements et notes de txAdmin, d’EasyAdmin ou de votre framework : lisez ce qui sera ajouté avant de valider, et annulez un import si besoin
- Fichier pour le support en un clic : versions, scripts, dernières erreurs et réglages changés, sans aucun mot de passe ni clé
- Dossier du joueur : tout ce que le serveur sait d’une personne, tous personnages compris, sur une page à imprimer, à enregistrer en PDF ou à télécharger. Une copie pour le staff, une pour le joueur qui demande ses données (RGPD)
- Effacer tout sur une personne qui le demande, dans toutes les tables du serveur ; les sanctions restent, sauf si vous demandez le contraire
- Scripts à mettre à jour : le menu indique la version publiée d’un script reconnu, si elle a été testée avec le menu, et prévient le staff une fois par nouvelle version
- esx_inventory, l’inventaire officiel d’ESX, est reconnu : objets, armes, inventaire d’un joueur ouvert par le staff, kits, remboursements, sauvegardes
- qb-garages : la vraie liste des garages, la fourrière avec son prix, et plus de doublon d’un véhicule déjà sorti
- esx_weather : la version officielle d’ESX fonctionne aussi (météo, heure, gel), en plus de celle de Randolio
- Plusieurs signalements d’une même scène peuvent être regroupés : une seule réponse arrive à tous
- Planning du staff : les heures où les signalements arrivent, et celles où il manque quelqu’un
- Nouveaux joueurs : une fenêtre d’accueil à la première connexion, et pour le staff la liste de ceux qui viennent d’arriver
- /myspace : chaque joueur retrouve ses signalements, sanctions, points positifs, événements et sondages sur une seule page
- Nouveautés pour vous : après une mise à jour, le menu montre à chaque membre du staff les nouvelles fonctions qu’il peut utiliser

**Amélioré**

- Le staff ne voit plus ce qu’il n’a pas le droit d’utiliser, et la vue simple ne garde que le quotidien (Tout afficher ramène le reste)
- Donner un objet ou un kit : le menu dit quand l’inventaire l’a refusé (objet inconnu, plus de place) au lieu d’annoncer une réussite
- Kits et inventaires verrouillés : les messages sont dans la langue du menu
- Métiers qui portent le même nom (QBCore a trois « LS Customs ») : leur nom technique est ajouté, et la liste ne change plus d’ordre
- Gros serveurs : signalements, connexions, historique, véhicules, coffres et carte en direct s’ouvrent bien plus vite avec des dizaines de milliers de personnages
- Quand le serveur ou la base de données ne répond pas, les écrans le disent au lieu de rester vides
- Amener et Aller à fonctionnent à toute distance, et avec le véhicule
- Un ancien config/detect.lua reconnaît les scripts ajoutés depuis
- Signalements : la fiche d’un véhicule ou d’un joueur s’ouvre sous la discussion au lieu de la cacher, et le bouton montre que l’action a réussi

**Corrigé**

- Liste des joueurs hors ligne : vide sur certaines bases de données, surtout QBCore, quand leurs tables classent les lettres autrement
- esx_addonaccount : l’argent d’une entreprise ne pouvait être ni ajouté, ni retiré, ni fixé
- ESX : un nom, une date de naissance ou un sexe changé par le staff n’était visible qu’après la reconnexion du joueur
- rcore_casino : ses actions répondaient toujours par un échec
- Qbox : Soigner guérissait les blessures mais pas la vie
- ESX : Réanimer ne faisait rien quand esx_death ne savait pas que le joueur était mort
- mumble-voip, saltychat, qs-inventory et qs-vehiclekeys : une erreur de script quand ils n’avaient rien à répondre
- Effacer un personnage supprimait aussi les sanctions et les notes qu’un ancien membre du staff avait données à d’autres joueurs
- Effacer ou déplacer les données d’un joueur connecté : le framework les réécrivait ; le joueur est maintenant déconnecté d’abord
- Un remboursement pouvait être donné deux fois si la base de données était coupée au mauvais moment
- L’inventaire mis de côté pendant le service staff pouvait être perdu si le joueur partait ou si le serveur s’arrêtait au mauvais moment
- Un inventaire n’est plus jamais vidé si sa sauvegarde n’a pas pu être écrite
- Un modérateur pouvait changer la vie d’un grade supérieur, ou le déplacer
- Les montants trafiqués envoyés par un tricheur (pas un nombre, infini) sont refusés partout
- Copier l’apparence d’un autre joueur l’appliquait au mauvais personnage
- Les recherches avec un « - » ou un « [ » ne trouvaient rien
- Panneau web : un champ de texte vidé gardait son ancienne valeur
- Soigner, Réanimer, Tuer et Éteindre disent maintenant ce qui s’est vraiment passé
- Premier démarrage et mises à jour : plus d’erreur au sujet des tables du menu
- Panneau web : la durée 1mo (un mois), donnée en exemple pour un bannissement, était refuséenew
- Une première connexion est comptée une fois le joueur vraiment en jeu, et son alerte affiche le bon ID

</details>

</details>


<details>
<summary><strong>v1.2.101</strong> – 2025-05-23 13:15</summary>

## Changelog for v1.2.101

client/custom/weather/cd_easytime.lua: Update cd_easytime.lua by jumalley
client/custom/weather/qb-weathersync.lua: Update qb-weathersync.lua by jumalley
client/custom/weather/vSync.lua: Update vSync.lua by jumalley


</details>

<details>
<summary><strong>v1.2.102</strong> – 2025-05-27 06:35</summary>

## Changelog for v1.2.102

client/modules/car.lua: Update car.lua by jumalley



</details>

<details>
<summary><strong>v1.2.103</strong> – 2025-05-27 06:43</summary>

## Changelog for v1.2.103

client/modules/car.lua: Update car.lua by jumalley



</details>

<details>
<summary><strong>v1.2.104</strong> – 2025-05-27 06:53</summary>

## Changelog for v1.2.104

client/modules/devtools.lua: Update devtools.lua by jumalley



</details>

<details>
<summary><strong>v1.2.105</strong> – 2025-05-27 07:40</summary>

## Changelog for v1.2.105

config/garages.lua: Update garages.lua by jumalley



</details>

<details>
<summary><strong>v1.2.106</strong> – 2025-06-03 17:50</summary>

## Changelog for v1.2.106

server/modules/settings/cfg.lua: natives by jumalley



</details>

<details>
<summary><strong>v1.2.107</strong> – 2025-06-03 18:01</summary>

## Changelog for v1.2.107

server/modules/settings/cfg.lua: cfg creation by jumalley



</details>

<details>
<summary><strong>v1.2.108</strong> – 2025-06-03 19:06</summary>

## Changelog for v1.2.108

server/modules/commands.lua: Update commands.lua by jumalley



</details>

<details>
<summary><strong>v1.2.109</strong> – 2025-06-07 18:28</summary>

## Changelog for v1.2.109

IMPROVEMENTS_SUMMARY.md: version bump logic by jumalley



</details>

<details>
<summary><strong>v1.2.110</strong> – 2025-06-07 18:41</summary>

## Changelog for v1.2.110

server/modules/connectqueue.lua: Update connectqueue.lua by jumalley



</details>

<details>
<summary><strong>v1.2.111</strong> – 2025-06-07 19:02</summary>

## Changelog for v1.2.111

server/modules/callbacks.lua: restoring functions by jumalley



</details>

<details>
<summary><strong>v1.2.112</strong> – 2025-06-07 19:42</summary>

## Changelog for v1.2.112

client/modules/callbacks.lua: restored missing callbacks by jumalley

server/modules/callbacks.lua: restored missing callbacks by jumalley



</details>

<details>
<summary><strong>v1.2.113</strong> – 2025-06-07 20:07</summary>

## Changelog for v1.2.113

client/modules/adminduty.lua: clean + fixes by jumalley

client/modules/show.lua: clean + fixes by jumalley

config/detect.lua: clean + fixes by jumalley



</details>

<details>
<summary><strong>v1.2.114</strong> – 2025-06-07 20:24</summary>

## Changelog for v1.2.114

client/modules/modes/modes.lua: appearance typo by jumalley

client/modules/showdata/appearance.lua: appearance typo by jumalley



</details>

<details>
<summary><strong>v1.2.115</strong> – 2025-06-07 20:32</summary>

## Changelog for v1.2.115

client/modules/onlineplayers.lua: most popular jobs fixes by jumalley

locales/en.lua: most popular jobs fixes by jumalley

locales/fr.lua: most popular jobs fixes by jumalley



</details>

<details>
<summary><strong>v1.2.116</strong> – 2025-06-09 15:45</summary>

## Changelog for v1.2.116

client/modules/settings/resources.lua: entities by jumalley

locales/en.lua: entities by jumalley

locales/fr.lua: entities by jumalley



</details>

<details>
<summary><strong>v1.2.117</strong> – 2025-06-30 07:16</summary>

## Changelog for v1.2.117

server/modules/logs/logs.lua: Add files via upload by jumalley



</details>

<details>
<summary><strong>v1.2.118</strong> – 2025-06-30 07:18</summary>

## Changelog for v1.2.118

client/modules/showdata/logs.lua: Add files via upload by jumalley

locales/en.lua: Add files via upload by jumalley

locales/fr.lua: Add files via upload by jumalley



</details>

<details>
<summary><strong>v1.2.119</strong> – 2025-06-30 20:57</summary>

## Changelog for v1.2.119

IMPROVEMENTS_SUMMARY.md: logs by jumalley

client/custom/framework/esx.lua: logs by jumalley

client/custom/framework/qb.lua: logs by jumalley

server/modules/logs/logs.lua: logs by jumalley



</details>

<details>
<summary><strong>v1.2.120</strong> – 2025-07-01 18:54</summary>

## Changelog for v1.2.120

client/modules/adminduty.lua: Add new feature to user profile page by jumalley

client/modules/showdata/inventory.lua: Add new feature to user profile page by jumalley

locales/en.lua: Add new feature to user profile page by jumalley

locales/fr.lua: Add new feature to user profile page by jumalley

server/database.lua: Add new feature to user profile page by jumalley

server/modules/inventory.lua: Add new feature to user profile page by jumalley

sql/adminmenu.sql: Add new feature to user profile page by jumalley



</details>

<details>
<summary><strong>v1.2.121</strong> – 2025-07-01 19:53</summary>

## Changelog for v1.2.121

server/database.lua: Improve database table creation and error handling by jumalley



</details>

<details>
<summary><strong>v1.2.122</strong> – 2025-07-01 19:59</summary>

## Changelog for v1.2.122

client/modules/adminduty.lua: Refactor admin pistol text UI handling by jumalley

client/modules/modes/modes.lua: Refactor admin pistol text UI handling by jumalley



</details>

<details>
<summary><strong>v1.2.123</strong> – 2025-07-01 20:47</summary>

## Changelog for v1.2.123

client/modules/adminduty.lua: Improve admin duty pistol UI and entity handling by jumalley

client/modules/modes/modes.lua: Improve admin duty pistol UI and entity handling by jumalley



</details>

<details>
<summary><strong>v1.2.124</strong> – 2025-07-01 20:54</summary>

## Changelog for v1.2.124

client/modules/onlineplayers.lua: Add config option to enable or disable job features by jumalley

config/config.lua: Add config option to enable or disable job features by jumalley

server/modules/callbacks.lua: Add config option to enable or disable job features by jumalley



</details>

<details>
<summary><strong>v1.2.125</strong> – 2025-07-04 16:22</summary>

## Changelog for v1.2.125

client/modules/adminduty.lua: Fix entity highlight handling in admin duty module by jumalley



</details>

<details>
<summary><strong>v1.2.126</strong> – 2025-07-04 17:02</summary>

## Changelog for v1.2.126

client/modules/adminduty.lua: Enhance inventory UI with icon colors and kit logging by jumalley

client/modules/showdata/inventory.lua: Enhance inventory UI with icon colors and kit logging by jumalley



</details>

<details>
<summary><strong>v1.2.127</strong> – 2025-07-04 17:14</summary>

## Changelog for v1.2.127

client/modules/showdata/inventory.lua: Enhance admin kit management and logging by jumalley

locales/en.lua: Enhance admin kit management and logging by jumalley

server/modules/inventory.lua: Enhance admin kit management and logging by jumalley



</details>

<details>
<summary><strong>v1.2.128</strong> – 2025-07-04 17:21</summary>

## Changelog for v1.2.128

client/modules/showdata/inventory.lua: Make inventory utility functions globally accessible by jumalley



</details>

<details>
<summary><strong>v1.2.129</strong> – 2025-07-16 13:03</summary>

## Changelog for v1.2.129

client/modules/callbacks.lua: vehicle presets by jumalley

client/modules/vehiclepresets.lua: Update vehiclepresets.lua by jumalley

config/options.lua: vehicle presets by jumalley

config/perms.lua: vehicle presets by jumalley

locales/en.lua: vehicle presets by jumalley

locales/fr.lua: vehicle presets by jumalley

server/database.lua: vehicle presets by jumalley

server/modules/callbacks.lua: vehicle presets by jumalley

sql/adminmenu.sql: vehicle presets by jumalley



</details>

<details>
<summary><strong>v1.2.130</strong> – 2025-07-18 04:02</summary>

## Changelog for v1.2.130

locales/en.lua: Improve database integrity check and localization by jumalley

locales/fr.lua: Improve database integrity check and localization by jumalley

server/database.lua: Improve database integrity check and localization by jumalley



</details>

<details>
<summary><strong>v1.2.131</strong> – 2025-07-18 21:28</summary>

## Changelog for v1.2.131

client/modules/showdata/inventory.lua: Integrate centralized logger and refactor logging by jumalley

client/modules/weapons.lua: Integrate centralized logger and refactor logging by jumalley

client/utils.lua: Integrate centralized logger and refactor logging by jumalley

config/detect.lua: Integrate centralized logger and refactor logging by jumalley

server/database.lua: Integrate centralized logger and refactor logging by jumalley

server/events.lua: Integrate centralized logger and refactor logging by jumalley

server/modules/settings/cfg.lua: Integrate centralized logger and refactor logging by jumalley

server/startup_summary.lua: Integrate centralized logger and refactor logging by jumalley

shared/logger.lua: Integrate centralized logger and refactor logging by jumalley



</details>

<details>
<summary><strong>v1.2.132</strong> – 2025-07-18 21:35</summary>

## Changelog for v1.2.132

server/database.lua: Replace Logger with print for version and startup messages by jumalley

server/startup_summary.lua: Replace Logger with print for version and startup messages by jumalley



</details>

<details>
<summary><strong>v1.2.133</strong> – 2025-07-18 21:45</summary>

## Changelog for v1.2.133

config/detect.lua: Enhance detection summary and logging features by jumalley

server/startup_summary.lua: Enhance detection summary and logging features by jumalley

shared/logger.lua: Enhance detection summary and logging features by jumalley



</details>

<details>
<summary><strong>v1.2.134</strong> – 2025-07-18 21:56</summary>

## Changelog for v1.2.134

config/detect.lua: Refactor startup sequence with StartupManager by jumalley

server/database.lua: Refactor startup sequence with StartupManager by jumalley

server/events.lua: Refactor startup sequence with StartupManager by jumalley

server/modules/settings/cfg.lua: Refactor startup sequence with StartupManager by jumalley

server/startup_manager.lua: Refactor startup sequence with StartupManager by jumalley

server/startup_summary.lua: Refactor startup sequence with StartupManager by jumalley



</details>

<details>
<summary><strong>v1.2.135</strong> – 2025-07-18 22:06</summary>

## Changelog for v1.2.135

STARTUP_IMPROVEMENTS.md: Enhance startup sequence and detection summary by jumalley

config/detect.lua: Enhance startup sequence and detection summary by jumalley

server/database.lua: Enhance startup sequence and detection summary by jumalley

server/startup_manager.lua: Enhance startup sequence and detection summary by jumalley

shared/logger.lua: Enhance startup sequence and detection summary by jumalley



</details>

<details>
<summary><strong>v1.2.136</strong> – 2025-07-18 22:13</summary>

## Changelog for v1.2.136

config/detect.lua: Refactor startup sequence with StartupManager by jumalley

server/database.lua: Refactor startup sequence with StartupManager by jumalley

server/events.lua: Refactor startup sequence with StartupManager by jumalley

server/modules/settings/cfg.lua: Refactor startup sequence with StartupManager by jumalley

server/startup_manager.lua: Refactor startup sequence with StartupManager by jumalley



</details>

<details>
<summary><strong>v1.2.137</strong> – 2025-07-18 22:18</summary>

## Changelog for v1.2.137

STARTUP_IMPROVEMENTS.md: Remove deprecated startup files and cleanup manager by jumalley

server/startup_manager.lua: Remove deprecated startup files and cleanup manager by jumalley

server/startup_summary.lua: Remove deprecated startup files and cleanup manager by jumalley



</details>

<details>
<summary><strong>v1.2.138</strong> – 2025-07-18 22:24</summary>

## Changelog for v1.2.138

server/database.lua: Refactor startup sequence to use StartupManager by jumalley

server/modules/settings/cfg.lua: Refactor startup sequence to use StartupManager by jumalley

server/startup_manager.lua: Refactor startup sequence to use StartupManager by jumalley



</details>

<details>
<summary><strong>v1.2.139</strong> – 2025-07-18 22:35</summary>

## Changelog for v1.2.139

config/detect.lua: Move detection summary to startup manager step 3 by jumalley

server/database.lua: Move detection summary to startup manager step 3 by jumalley

server/modules/settings/cfg.lua: Improve logging and feedback for config and startup by jumalley

server/startup_manager.lua: Move detection summary to startup manager step 3 by jumalley

shared/logger.lua: Improve logging and feedback for config and startup by jumalley



</details>

<details>
<summary><strong>v1.2.140</strong> – 2025-07-18 22:51</summary>

## Changelog for v1.2.140

server/database.lua: Improve startup logging and debug output control by jumalley

server/startup_manager.lua: Improve startup logging and debug output control by jumalley

shared/logger.lua: Improve startup logging and debug output control by jumalley



</details>

<details>
<summary><strong>v1.2.141</strong> – 2025-07-18 22:57</summary>

## Changelog for v1.2.141

server/startup_manager.lua: Refactor startup step progression logic by jumalley



</details>

<details>
<summary><strong>v1.2.142</strong> – 2025-07-18 23:07</summary>

## Changelog for v1.2.142

server/startup_manager.lua: Improve logging and add enhanced log function by jumalley

shared/logger.lua: Improve logging and add enhanced log function by jumalley



</details>

<details>
<summary><strong>v1.2.143</strong> – 2025-07-18 23:14</summary>

## Changelog for v1.2.143

server/database.lua: Improve logger category color handling and cleanup by jumalley

server/startup_manager.lua: Improve logger category color handling and cleanup by jumalley

shared/logger.lua: Improve logger category color handling and cleanup by jumalley



</details>

<details>
<summary><strong>v1.2.144</strong> – 2025-07-19 01:24</summary>

## Changelog for v1.2.144

server/startup_manager.lua: Clean up startup manager logging and comments by jumalley



</details>

<details>
<summary><strong>v1.2.145</strong> – 2025-07-21 20:12</summary>

## Changelog for v1.2.145

client/custom/framework/esx.lua: Add greenscreener image generation module by jumalley

client/custom/framework/qb.lua: Add greenscreener image generation module by jumalley

client/functions.lua: Add greenscreener image generation module by jumalley

client/modules/announce.lua: Add greenscreener image generation module by jumalley

client/modules/greenscreener.lua: Add greenscreener image generation module by jumalley

client/modules/greenscreener_menu.lua: Add greenscreener image generation module by jumalley

client/modules/main.lua: Add greenscreener image generation module by jumalley

client/modules/showdata/houses.lua: Add greenscreener image generation module by jumalley

client/modules/showdata/vehicles.lua: Add greenscreener image generation module by jumalley

config/config.lua: Add greenscreener image generation module by jumalley

config/perms.lua: Add greenscreener image generation module by jumalley

locales/en.lua: Add greenscreener image generation module by jumalley

locales/fr.lua: Add greenscreener image generation module by jumalley

server/modules/greenscreener.lua: Add greenscreener image generation module by jumalley



</details>

<details>
<summary><strong>v1.2.146</strong> – 2025-07-21 20:25</summary>

## Changelog for v1.2.146

client/custom/framework/esx.lua: Refactor notification handling to use lib.notify by jumalley

client/custom/framework/qb.lua: Refactor notification handling to use lib.notify by jumalley



</details>

<details>
<summary><strong>v1.2.147</strong> – 2025-07-21 21:47</summary>

## Changelog for v1.2.147

client/events.lua: Add admin command to open greenscreener menu by jumalley

config/config.lua: Add admin command to open greenscreener menu by jumalley

locales/en.lua: Add admin command to open greenscreener menu by jumalley

server/modules/commands.lua: Add admin command to open greenscreener menu by jumalley



</details>

<details>
<summary><strong>v1.2.148</strong> – 2025-07-21 22:09</summary>

## Changelog for v1.2.148

server/modules/greenscreener.lua: Add greenscreener server module for image handling by jumalley



</details>

<details>
<summary><strong>v1.2.149</strong> – 2025-07-21 22:15</summary>

## Changelog for v1.2.149

server/modules/greenscreener.lua: Normalize resource path by removing trailing slash by jumalley



</details>

<details>
<summary><strong>v1.2.150</strong> – 2025-07-21 23:13</summary>

## Changelog for v1.2.150

client/greenscreener.js: Add greenscreener modules with JS processing by jumalley

client/modules/greenscreener.lua: Add greenscreener modules with JS processing by jumalley

client/modules/greenscreener_menu.lua: Add greenscreener modules with JS processing by jumalley

config.json: Add greenscreener modules with JS processing by jumalley

config/config.lua: Add greenscreener modules with JS processing by jumalley

locales/fr.lua: Add greenscreener modules with JS processing by jumalley

package.json: Add greenscreener modules with JS processing by jumalley

server/greenscreener.js: Add greenscreener modules with JS processing by jumalley

server/modules/greenscreener.lua: Add greenscreener modules with JS processing by jumalley

server/modules/greenscreener_simple.lua: Add greenscreener modules with JS processing by jumalley



</details>

<details>
<summary><strong>v1.2.151</strong> – 2025-07-22 11:37</summary>

## Changelog for v1.2.151

client/modules/greenscreener_menu.lua: remove falback text on locales by jumalley

client/modules/modes/modes.lua: remove falback text on locales by jumalley

client/modules/showdata/logs.lua: remove falback text on locales by jumalley

locales/en.lua: remove falback text on locales by jumalley

locales/fr.lua: remove falback text on locales by jumalley

server/modules/commands.lua: remove falback text on locales by jumalley



</details>

<details>
<summary><strong>v1.2.152</strong> – 2025-07-22 13:11</summary>

## Changelog for v1.2.152

config/config.lua: merge config json into config.lua by jumalley



</details>

<details>
<summary><strong>v1.2.153</strong> – 2025-07-22 16:46</summary>

## Changelog for v1.2.153

client/modules/greenscreener.lua: vehicle screenshot enhanced by jumalley

client/modules/greenscreener_menu.lua: vehicle screenshot enhanced by jumalley



</details>

<details>
<summary><strong>v1.2.154</strong> – 2025-07-22 17:26</summary>

## Changelog for v1.2.154

client/modules/greenscreener_menu.lua: clothing logic by jumalley

config/config.lua: clothing logic by jumalley

locales/en.lua: clothing logic by jumalley



</details>

<details>
<summary><strong>v1.2.155</strong> – 2025-07-22 19:54</summary>

## Changelog for v1.2.155

client/modules/car.lua: Refactor greenscreener menu and vehicle spawn logic by jumalley

client/modules/greenscreener_menu.lua: Refactor greenscreener menu and vehicle spawn logic by jumalley

client/modules/show.lua: Refactor greenscreener menu and vehicle spawn logic by jumalley

client/modules/showdata/vehicles.lua: Refactor greenscreener menu and vehicle spawn logic by jumalley

client/utils.lua: Refactor greenscreener menu and vehicle spawn logic by jumalley



</details>

<details>
<summary><strong>v1.2.156</strong> – 2025-07-22 21:51</summary>

## Changelog for v1.2.156

client/functions.lua: Add vehicle flip option to admin menu by jumalley

config.json: Add vehicle flip option to admin menu by jumalley

locales/en.lua: Add vehicle flip option to admin menu by jumalley



</details>

<details>
<summary><strong>v1.2.157</strong> – 2025-07-22 22:24</summary>

## Changelog for v1.2.157

locales/en.lua: Remove section comments from locale files by jumalley

locales/fr.lua: Remove section comments from locale files by jumalley



</details>

<details>
<summary><strong>v1.2.158</strong> – 2025-07-22 22:43</summary>

## Changelog for v1.2.158

locales/en.lua: Remove unused and duplicate admin menu locale strings by jumalley



</details>

<details>
<summary><strong>v1.2.159</strong> – 2025-07-23 11:00</summary>

## Changelog for v1.2.159

server/startup_manager.lua: Update startup_manager.lua by jumalley



</details>

<details>
<summary><strong>v1.2.160</strong> – 2025-07-23 11:02</summary>

## Changelog for v1.2.160

server/database.lua: Update database.lua by jumalley



</details>

<details>
<summary><strong>v1.2.161</strong> – 2025-07-23 11:03</summary>

## Changelog for v1.2.161

server/events.lua: Update events.lua by jumalley



</details>

<details>
<summary><strong>v1.2.162</strong> – 2025-07-23 11:05</summary>

## Changelog for v1.2.162

server/modules/greenscreener_simple.lua: Delete server/modules/greenscreener_simple.lua by jumalley



</details>

<details>
<summary><strong>v1.2.163</strong> – 2025-07-23 11:08</summary>

## Changelog for v1.2.163

server/modules/greenscreener.lua: Update greenscreener.lua by jumalley



</details>

<details>
<summary><strong>v1.2.164</strong> – 2025-07-23 21:21</summary>

## Changelog for v1.2.164

client/modules/greenscreener.lua: Add greenscreen processing method and target color config by jumalley

config/config.lua: Add greenscreen processing method and target color config by jumalley



</details>

<details>
<summary><strong>v1.2.165</strong> – 2025-07-23 22:20</summary>

## Changelog for v1.2.165

locales/en.lua: Remove BOM from English locale file by jumalley



</details>

<details>
<summary><strong>v1.2.166</strong> – 2025-07-24 16:24</summary>

## Changelog for v1.2.166

client/modules/greenscreener.lua: fixes by jumalley

client/modules/greenscreener_menu.lua: fixes by jumalley

config/config.lua: fixes by jumalley



</details>

<details>
<summary><strong>v1.2.167</strong> – 2025-07-24 16:33</summary>

## Changelog for v1.2.167

client/modules/greenscreener.lua: removing comments by jumalley

client/modules/greenscreener_menu.lua: removing comments by jumalley



</details>

<details>
<summary><strong>v1.2.168</strong> – 2025-07-24 23:10</summary>

## Changelog for v1.2.168

config/config.lua: Update config.lua by jumalley



</details>

<details>
<summary><strong>v1.2.169</strong> – 2025-07-26 16:43</summary>

## Changelog for v1.2.169

client/modules/greenscreener_menu.lua: Improve vehicle selection and add localization strings by jumalley

locales/en.lua: Improve vehicle selection and add localization strings by jumalley



</details>

<details>
<summary><strong>v1.2.170</strong> – 2025-07-26 16:49</summary>

## Changelog for v1.2.170

client/custom/framework/esx.lua: Improve vehicle selection and detection summary by jumalley

client/custom/framework/qb.lua: Improve vehicle selection and detection summary by jumalley

client/modules/greenscreener_menu.lua: Improve vehicle selection and detection summary by jumalley

server/startup_manager.lua: Improve vehicle selection and detection summary by jumalley



</details>

<details>
<summary><strong>v1.2.171</strong> – 2025-07-26 16:54</summary>

## Changelog for v1.2.171

client/functions.lua: Refactor vehicle selection to use entity IDs by jumalley

client/modules/greenscreener_menu.lua: Refactor vehicle selection to use entity IDs by jumalley



</details>

<details>
<summary><strong>v1.2.172</strong> – 2025-07-26 16:59</summary>

## Changelog for v1.2.172

client/functions.lua: Add debug logging to getVehicleSelection function by jumalley



</details>

<details>
<summary><strong>v1.2.173</strong> – 2025-07-26 17:03</summary>

## Changelog for v1.2.173

client/functions.lua: Add robust error handling to getVehicleSelection by jumalley



</details>

<details>
<summary><strong>v1.2.174</strong> – 2025-07-26 17:07</summary>

## Changelog for v1.2.174

client/functions.lua: Improve vehicle entity extraction and debugging by jumalley



</details>

<details>
<summary><strong>v1.2.175</strong> – 2025-07-26 17:13</summary>

## Changelog for v1.2.175

client/functions.lua: Refactor getVehicleSelection to remove debug logs by jumalley



</details>

<details>
<summary><strong>v1.2.176</strong> – 2025-07-26 17:20</summary>

## Changelog for v1.2.176

client/modules/greenscreener_menu.lua: Use server timestamp for greenscreener filenames by jumalley

locales/en.lua: Use server timestamp for greenscreener filenames by jumalley

server/modules/callbacks.lua: Use server timestamp for greenscreener filenames by jumalley



</details>

<details>
<summary><strong>v1.2.177</strong> – 2025-07-26 17:26</summary>

## Changelog for v1.2.177

client/modules/greenscreener.lua: Use server timestamp for filenames and logs by jumalley

client/modules/greenscreener_menu.lua: Use server timestamp for filenames and logs by jumalley

client/modules/showdata/logs.lua: Use server timestamp for filenames and logs by jumalley



</details>

<details>
<summary><strong>v1.2.178</strong> – 2025-07-26 17:38</summary>

## Changelog for v1.2.178

client/modules/greenscreener.lua: Refactor greenscreener camera logic and update config positions by jumalley

config/config.lua: Refactor greenscreener camera logic and update config positions by jumalley



</details>

<details>
<summary><strong>v1.2.179</strong> – 2025-07-26 17:41</summary>

## Changelog for v1.2.179

config/config.lua: Update config.lua by jumalley



</details>

<details>
<summary><strong>v1.2.180</strong> – 2025-07-26 17:50</summary>

## Changelog for v1.2.180

client/greenscreener.js: Improve logging and update screenshot trigger flow by jumalley

client/modules/greenscreener.lua: Improve logging and update screenshot trigger flow by jumalley

server/greenscreener.js: Improve logging and update screenshot trigger flow by jumalley



</details>

<details>
<summary><strong>v1.2.181</strong> – 2025-07-26 17:57</summary>

## Changelog for v1.2.181

server/greenscreener.js: Improve logging and error handling in greenscreener.js by jumalley



</details>

<details>
<summary><strong>v1.2.182</strong> – 2025-07-26 22:00</summary>

## Changelog for v1.2.182

server/greenscreener.js: Add greenscreener server-side test and validation tools by jumalley

server/modules/greenscreener_quick_test.lua: Add greenscreener server-side test and validation tools by jumalley

server/modules/greenscreener_test.lua: Add greenscreener server-side test and validation tools by jumalley

server/modules/greenscreener_validation.lua: Add greenscreener server-side test and validation tools by jumalley



</details>

<details>
<summary><strong>v1.2.183</strong> – 2025-08-02 14:22</summary>

## Changelog for v1.2.183

client/events.lua: Remove greenscreener feature and related files by jumalley

client/greenscreener.js: Remove greenscreener feature and related files by jumalley

client/modules/greenscreener.lua: Remove greenscreener feature and related files by jumalley

client/modules/greenscreener_menu.lua: Remove greenscreener feature and related files by jumalley

client/modules/main.lua: Remove greenscreener feature and related files by jumalley

config/config.lua: Remove greenscreener feature and related files by jumalley

config/perms.lua: Remove greenscreener feature and related files by jumalley

locales/en.lua: Remove greenscreener feature and related files by jumalley

locales/fr.lua: Remove greenscreener feature and related files by jumalley

package.json: Remove greenscreener feature and related files by jumalley

server/greenscreener.js: Remove greenscreener feature and related files by jumalley

server/modules/callbacks.lua: Remove greenscreener feature and related files by jumalley

server/modules/commands.lua: Remove greenscreener feature and related files by jumalley

server/modules/greenscreener.lua: Remove greenscreener feature and related files by jumalley

server/modules/greenscreener_quick_test.lua: Remove greenscreener feature and related files by jumalley

server/modules/greenscreener_test.lua: Remove greenscreener feature and related files by jumalley

server/modules/greenscreener_validation.lua: Remove greenscreener feature and related files by jumalley



</details>

<details>
<summary><strong>v1.2.184</strong> – 2025-08-02 16:27</summary>

## Changelog for v1.2.184\n\nNo significant changes in this release.

</details>

<details>
<summary><strong>v1.2.185</strong> – 2025-08-02 21:13</summary>

## Changelog for v1.2.185

client/modules/showdata/vehicles.lua: Remove redundant back button from vehicle context menus by jumalley



</details>

<details>
<summary><strong>v1.2.186</strong> – 2025-08-02 21:28</summary>

## Changelog for v1.2.186

client/custom/garage/cd_garage.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/jg-advancedgarages.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/loaf_garage.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/okokGarage.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/qb-garages.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/qs-advancedgarages.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/qs-garages.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/rcore_garage.lua: Rename Config.Garage to Config.Garages by jumalley

client/custom/garage/zerio-garage.lua: Rename Config.Garage to Config.Garages by jumalley

client/modules/build.lua: Rename Config.Garage to Config.Garages by jumalley

client/modules/showdata/vehicles.lua: Rename Config.Garage to Config.Garages by jumalley

config/detect.lua: Rename Config.Garage to Config.Garages by jumalley

server/custom/garage/qs-advancedgarages.lua: Rename Config.Garage to Config.Garages by jumalley

server/startup_manager.lua: Rename Config.Garage to Config.Garages by jumalley



</details>

<details>
<summary><strong>v1.2.187</strong> – 2025-08-02 21:35</summary>

## Changelog for v1.2.187

client/modules/showdata/vehicles.lua: Rename Config.Garages to Config.GaragesList by jumalley

config/garages.lua: Rename Config.Garages to Config.GaragesList by jumalley



</details>

<details>
<summary><strong>v1.2.188</strong> – 2025-08-02 23:56</summary>

## Changelog for v1.2.188

client/modules/settings/admins.lua: Refactor multicharacter slot management system by jumalley

client/modules/showdata/general.lua: Add Unique ID system for player management by jumalley

client/modules/showdata/miscs.lua: Refactor multicharacter slot management system by jumalley

client/modules/showdata/multicharacter.lua: Refactor multicharacter slot management system by jumalley

client/modules/uniqueid.lua: Add Unique ID system for player management by jumalley

config/config.lua: Add Unique ID system for player management by jumalley

config/detect.lua: Refactor multicharacter slot management system by jumalley

locales/en.lua: Add Unique ID system for player management by jumalley

locales/fr.lua: Add Unique ID system for player management by jumalley

server/custom/multicharacter/multicharacter.lua: Refactor multicharacter slot management system by jumalley

server/database.lua: Add Unique ID system for player management by jumalley

server/modules/commands.lua: Add Unique ID system for player management by jumalley

server/modules/uniqueid.lua: Add Unique ID system for player management by jumalley



</details>

<details>
<summary><strong>v1.2.189</strong> – 2025-08-03 14:49</summary>

## Changelog for v1.2.189

config/config.lua: Remove legacy config options and notes file by jumalley



</details>

<details>
<summary><strong>v1.2.192</strong> – 2025-08-15 18:00</summary>

## Changelog for v1.2.192

client/functions.lua: Add null checks for player objects in admin functions by jumalley

client/modules/build.lua: Add null checks for player objects in admin functions by jumalley

server/custom/framework/esx.lua: Add null checks for player objects in admin functions by jumalley

server/modules/callbacks.lua: Add null checks for player objects in admin functions by jumalley



</details>

<details>
<summary><strong>v1.2.193</strong> – 2025-08-21 16:58</summary>

## Changelog for v1.2.193\n\nNo significant changes in this release.

</details>

<details>
<summary><strong>v1.2.194</strong> – 2025-09-01 15:18</summary>

## Changelog for v1.2.194

client/modules/onlineplayers.lua: Improve ESX compatibility and add debug logging by jumalley

server/custom/framework/esx.lua: Improve ESX compatibility and add debug logging by jumalley

server/database.lua: Improve ESX compatibility and add debug logging by jumalley

server/modules/callbacks.lua: Improve ESX compatibility and add debug logging by jumalley



</details>

<details>
<summary><strong>v1.2.195</strong> – 2025-09-01 16:24</summary>

## Changelog for v1.2.195

client/functions.lua: Add safety checks for player appearance restoration by jumalley

client/modules/adminduty.lua: Add safety checks for player appearance restoration by jumalley

client/modules/onlineplayers.lua: Add safety checks for player appearance restoration by jumalley



</details>

<details>
<summary><strong>v1.2.196</strong> – 2025-09-10 18:34</summary>

## Changelog for v1.2.196

client/modules/adminduty.lua: Refactor admin group callback usage and logic by jumalley

client/modules/build.lua: Refactor admin group callback usage and logic by jumalley

client/modules/showdata/general.lua: Refactor admin group callback usage and logic by jumalley

server/modules/callbacks.lua: Refactor admin group callback usage and logic by jumalley



</details>

<details>
<summary><strong>v1.2.197</strong> – 2025-09-10 18:44</summary>

## Changelog for v1.2.197

client/modules/build.lua: Add debug logging to player fetch callback by jumalley

server/modules/callbacks.lua: Add debug logging to player fetch callback by jumalley



</details>

<details>
<summary><strong>v1.2.198</strong> – 2025-09-10 18:58</summary>

## Changelog for v1.2.198

server/modules/callbacks.lua: Add debug logs for player info in fetchOnlinePlayers by jumalley



</details>

<details>
<summary><strong>v1.2.199</strong> – 2025-09-10 19:18</summary>

## Changelog for v1.2.199

server/custom/multicharacter/multicharacter.lua: Refactor player ID helper and callback usage by jumalley

server/modules/callbacks.lua: Refactor player ID helper and callback usage by jumalley



</details>

<details>
<summary><strong>v1.2.200</strong> – 2025-09-10 19:21</summary>

## Changelog for v1.2.200

server/custom/multicharacter/multicharacter.lua: Remove debug comments and prints from server modules by jumalley

server/modules/callbacks.lua: Remove debug comments and prints from server modules by jumalley



</details>

<details>
<summary><strong>v1.2.201</strong> – 2025-09-10 19:36</summary>

## Changelog for v1.2.201

client/modules/onlineplayers.lua: Refactor online players context for filtered views by jumalley

locales/en.lua: Refactor online players context for filtered views by jumalley



</details>

<details>
<summary><strong>v1.2.202</strong> – 2025-09-10 19:45</summary>

## Changelog for v1.2.202

client/modules/onlineplayers.lua: Refactor context ID handling in player menu by jumalley



</details>

<details>
<summary><strong>v1.2.203</strong> – 2025-09-10 20:01</summary>

## Changelog for v1.2.203

client/modules/onlineplayers.lua: Add search results header and clear search option by jumalley

locales/en.lua: Add search results header and clear search option by jumalley

locales/fr.lua: Add search results header and clear search option by jumalley



</details>

<details>
<summary><strong>v1.2.204</strong> – 2025-09-10 20:32</summary>

## Changelog for v1.2.204

client/modules/offlineplayers.lua: Add unique ID support to player management by jumalley

client/modules/onlineplayers.lua: Add unique ID support to player management by jumalley

client/modules/showdata/general.lua: Add unique ID support to player management by jumalley

locales/en.lua: Add unique ID support to player management by jumalley

server/modules/callbacks.lua: Add unique ID support to player management by jumalley



</details>

<details>
<summary><strong>v1.2.205</strong> – 2025-09-12 20:52</summary>

## Changelog for v1.2.205

server/functions.lua: Replace debug print statements with DebugPrint function by jumalley



</details>

<details>
<summary><strong>v1.2.206</strong> – 2025-09-13 00:29</summary>

## Changelog for v1.2.206

client/custom/inventory/codem.lua: Add jail system and inventory block for sanctions by jumalley

client/custom/inventory/core.lua: Add jail system and inventory block for sanctions by jumalley

client/custom/inventory/origen.lua: Add jail system and inventory block for sanctions by jumalley

client/custom/inventory/ox.lua: Add jail system and inventory block for sanctions by jumalley

client/custom/inventory/qb.lua: Add jail system and inventory block for sanctions by jumalley

client/custom/inventory/qs.lua: Add jail system and inventory block for sanctions by jumalley

client/custom/inventory/tgiann.lua: Add jail system and inventory block for sanctions by jumalley

client/modules/jail.lua: Add jail system and inventory block for sanctions by jumalley

client/modules/showdata/manage.lua: Add jail system and inventory block for sanctions by jumalley

config/perms.lua: Add jail system and inventory block for sanctions by jumalley

locales/en.lua: Add jail system and inventory block for sanctions by jumalley

locales/fr.lua: Add jail system and inventory block for sanctions by jumalley

server/database.lua: Add jail system and inventory block for sanctions by jumalley

server/modules/jail.lua: Add jail system and inventory block for sanctions by jumalley

server/modules/sanctions.lua: Add jail system and inventory block for sanctions by jumalley

sql/adminmenu.sql: Add jail system and inventory block for sanctions by jumalley



</details>

<details>
<summary><strong>v1.2.207</strong> – 2025-09-13 17:34</summary>

## Changelog for v1.2.207

server/modules/jail.lua: Add error handling for missing jail DB tables by jumalley



</details>

<details>
<summary><strong>v1.2.208</strong> – 2025-09-13 19:20</summary>

## Changelog for v1.2.208

config/detect.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley

locales/en.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley

locales/fr.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley

server/database.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley

server/functions.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley

shared/database/mysql-async.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley

shared/database/oxmysql.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley

shared/mysql_compat.lua: Add MySQL compatibility layer for oxmysql and mysql-async by jumalley



</details>

<details>
<summary><strong>v1.2.210</strong> – 2025-09-13 20:50</summary>

## Changelog for v1.2.210

client/modules/jail.lua: Refactor jail zone sync and MySQL usage by jumalley

config/detect.lua: Refactor to use mysql-async exclusively by jumalley

locales/en.lua: Refactor to use mysql-async exclusively by jumalley

locales/fr.lua: Refactor to use mysql-async exclusively by jumalley

server/database.lua: Refactor to use mysql-async exclusively by jumalley

server/functions.lua: Refactor to use mysql-async exclusively by jumalley

server/modules/jail.lua: Refactor jail zone sync and MySQL usage by jumalley

shared/database/mysql-async.lua: Refactor to use mysql-async exclusively by jumalley

shared/database/oxmysql.lua: Refactor to use mysql-async exclusively by jumalley

shared/mysql_compat.lua: Refactor to use mysql-async exclusively by jumalley



</details>

<details>
<summary><strong>v1.2.211</strong> – 2025-09-14 02:39</summary>

## Changelog for v1.2.211

client/modules/adminduty.lua: Add jail management UI and improve admin tools by jumalley

client/modules/jail.lua: Add jail management UI and improve admin tools by jumalley

client/modules/main.lua: Add jail management UI and improve admin tools by jumalley

client/modules/modes/modes.lua: Add jail management UI and improve admin tools by jumalley

client/modules/modes/spectate.lua: Add jail management UI and improve admin tools by jumalley

client/modules/onlineplayers.lua: Add jail management UI and improve admin tools by jumalley

client/modules/settings/main.lua: Add jail management UI and improve admin tools by jumalley

client/modules/settings/server.lua: Add jail management UI and improve admin tools by jumalley

client/modules/show.lua: Add jail management UI and improve admin tools by jumalley

client/modules/showdata/general.lua: Add jail management UI and improve admin tools by jumalley

client/modules/showdata/inventory.lua: Add jail management UI and improve admin tools by jumalley

client/modules/showdata/manage.lua: Add jail management UI and improve admin tools by jumalley

client/modules/showdata/miscs.lua: Add jail management UI and improve admin tools by jumalley

client/modules/uniqueid.lua: Add jail management UI and improve admin tools by jumalley

client/modules/weapons.lua: Add jail management UI and improve admin tools by jumalley

client/modules/wiki.lua: Add jail management UI and improve admin tools by jumalley

locales/en.lua: Add jail management UI and improve admin tools by jumalley

locales/fr.lua: Add jail management UI and improve admin tools by jumalley

server/database.lua: Add jail management UI and improve admin tools by jumalley

server/modules/callbacks.lua: Add jail management UI and improve admin tools by jumalley

server/modules/commands.lua: Add jail management UI and improve admin tools by jumalley

server/modules/uniqueid.lua: Add jail management UI and improve admin tools by jumalley



</details>

<details>
<summary><strong>v1.2.212</strong> – 2025-09-14 03:05</summary>

## Changelog for v1.2.212

client/modules/modes/modes.lua: Improve mode text UI and add new mode translations by jumalley

locales/en.lua: Improve mode text UI and add new mode translations by jumalley

locales/fr.lua: Improve mode text UI and add new mode translations by jumalley



</details>

<details>
<summary><strong>v1.2.213</strong> – 2025-09-14 22:03</summary>

## Changelog for v1.2.213

client/custom/inventory/ox.lua: Remove unused cache variable from client scripts by jumalley

client/modules/jail.lua: Remove unused cache variable from client scripts by jumalley

client/modules/modes/modes.lua: Remove unused cache variable from client scripts by jumalley



</details>

<details>
<summary><strong>v1.2.214</strong> – 2025-09-14 22:20</summary>

## Changelog for v1.2.214

client/modules/jail.lua: Improve jail dialog error handling and UI text formatting by jumalley

client/modules/modes/modes.lua: Improve jail dialog error handling and UI text formatting by jumalley

client/modules/showdata/manage.lua: Improve jail dialog error handling and UI text formatting by jumalley

server/modules/jail.lua: Improve jail dialog error handling and UI text formatting by jumalley



</details>

<details>
<summary><strong>v1.2.215</strong> – 2025-09-14 22:40</summary>

## Changelog for v1.2.215

client/modules/jail.lua: Improve jail UI and error handling, update timestamp formatting by jumalley

client/modules/modes/modes.lua: Improve jail UI and error handling, update timestamp formatting by jumalley

client/modules/modes/noclip.lua: Improve jail UI and error handling, update timestamp formatting by jumalley

client/modules/showdata/manage.lua: Improve jail UI and error handling, update timestamp formatting by jumalley

locales/en.lua: Improve jail UI and error handling, update timestamp formatting by jumalley



</details>

<details>
<summary><strong>v1.2.216</strong> – 2025-09-14 22:48</summary>

## Changelog for v1.2.216

client/modules/modes/modes.lua: Improve jail handling and UI updates by jumalley

client/modules/modes/noclip.lua: Improve jail handling and UI updates by jumalley

server/modules/jail.lua: Improve jail handling and UI updates by jumalley



</details>

<details>
<summary><strong>v1.2.217</strong> – 2025-09-14 22:54</summary>

## Changelog for v1.2.217

client/modules/jail.lua: Add time unit selector to jail duration input by jumalley

client/modules/modes/noclip.lua: Add time unit selector to jail duration input by jumalley

locales/en.lua: Add time unit selector to jail duration input by jumalley



</details>

<details>
<summary><strong>v1.2.218</strong> – 2025-09-14 23:01</summary>

## Changelog for v1.2.218

client/modules/modes/noclip.lua: Optimize noclip invisibility checks by jumalley



</details>

<details>
<summary><strong>v1.2.219</strong> – 2025-09-14 23:08</summary>

## Changelog for v1.2.219

client/modules/modes/noclip.lua: Add error handling to noclip mode for enabled modes by jumalley



</details>

<details>
<summary><strong>v1.2.220</strong> – 2025-09-14 23:14</summary>

## Changelog for v1.2.220

client/modules/modes/modes.lua: Refactor noclip to use isInvisibleModeActive helper by jumalley

client/modules/modes/noclip.lua: Refactor noclip to use isInvisibleModeActive helper by jumalley



</details>

<details>
<summary><strong>v1.2.221</strong> – 2025-09-14 23:23</summary>

## Changelog for v1.2.221

client/modules/jail.lua: Improve ground Z detection and remove debug logs by jumalley

client/modules/modes/noclip.lua: Improve ground Z detection and remove debug logs by jumalley

server/modules/jail.lua: Improve ground Z detection and remove debug logs by jumalley



</details>

<details>
<summary><strong>v1.2.222</strong> – 2025-09-14 23:28</summary>

## Changelog for v1.2.222

server/modules/jail.lua: Remove server-side ground Z calculation for jail props by jumalley



</details>

<details>
<summary><strong>v1.2.223</strong> – 2025-09-14 23:34</summary>

## Changelog for v1.2.223

server/events.lua: Add debug logging to staff and jail modules by jumalley

server/functions.lua: Add debug logging to staff and jail modules by jumalley

server/modules/jail.lua: Add debug logging to staff and jail modules by jumalley



</details>

<details>
<summary><strong>v1.2.224</strong> – 2025-09-14 23:40</summary>

## Changelog for v1.2.224

server/modules/jail.lua: Improve jail prop and barrier creation logic by jumalley



</details>

<details>
<summary><strong>v1.2.225</strong> – 2025-09-14 23:44</summary>

## Changelog for v1.2.225

server/modules/jail.lua: Improve jail prop creation and fallback logic by jumalley



</details>

<details>
<summary><strong>v1.2.226</strong> – 2025-09-15 23:33</summary>

## Changelog for v1.2.226

client/modules/jail.lua: Add config flag to enable or disable jail system by jumalley

client/modules/showdata/manage.lua: Add config flag to enable or disable jail system by jumalley

config/config.lua: Add config flag to enable or disable jail system by jumalley

server/modules/jail.lua: Add config flag to enable or disable jail system by jumalley

server/modules/sanctions.lua: Add config flag to enable or disable jail system by jumalley



</details>

<details>
<summary><strong>v1.2.227</strong> – 2025-09-16 01:19</summary>

## Changelog for v1.2.227

server/events.lua: Add staff weapon cleanup and validation logic by jumalley

server/functions.lua: Add staff weapon cleanup and validation logic by jumalley

server/modules/callbacks.lua: Add staff weapon cleanup and validation logic by jumalley

server/modules/logs/logs.lua: Add staff weapon cleanup and validation logic by jumalley



</details>

<details>
<summary><strong>v1.2.228</strong> – 2025-09-16 01:40</summary>

## Changelog for v1.2.228

client/modules/car.lua: Refactor vehicle tuning to use server-side synchronization by jumalley

client/modules/vehiclepresets.lua: Refactor vehicle tuning to use server-side synchronization by jumalley

server/events.lua: Refactor vehicle tuning to use server-side synchronization by jumalley



</details>

<details>
<summary><strong>v1.2.229</strong> – 2025-09-18 19:14</summary>

## Changelog for v1.2.229

server/custom/framework/esx.lua: Improve account money functions with validation and error handling by jumalley

server/custom/framework/qb.lua: Improve account money functions with validation and error handling by jumalley

server/modules/callbacks.lua: Improve account money functions with validation and error handling by jumalley



</details>

<details>
<summary><strong>v1.2.230</strong> – 2025-09-20 10:34</summary>

## Changelog for v1.2.230

client/modules/adminduty.lua: Remove debug and info print statements from admin scripts by jumalley

server/custom/framework/esx.lua: Remove debug and info print statements from admin scripts by jumalley

server/custom/framework/qb.lua: Remove debug and info print statements from admin scripts by jumalley

server/functions.lua: Remove debug and info print statements from admin scripts by jumalley

server/modules/callbacks.lua: Remove debug and info print statements from admin scripts by jumalley



</details>

<details>
<summary><strong>v1.2.231</strong> – 2025-09-21 20:30</summary>

## Changelog for v1.2.231

client/modules/modes/modes.lua: Update admin mode logic and French locale entries by jumalley

config/config.lua: Update admin mode logic and French locale entries by jumalley

locales/fr.lua: Update admin mode logic and French locale entries by jumalley



</details>

<details>
<summary><strong>v1.2.232</strong> – 2025-09-21 22:37</summary>

## Changelog for v1.2.232

client/modules/modes/spectate.lua: Add sex field to player search and random spectate by jumalley

client/modules/onlineplayers.lua: Add sex field to player search and random spectate by jumalley

locales/en.lua: Add sex field to player search and random spectate by jumalley

locales/fr.lua: Add sex field to player search and random spectate by jumalley

server/modules/callbacks.lua: Add sex field to player search and random spectate by jumalley



</details>

<details>
<summary><strong>v1.2.233</strong> – 2025-09-22 00:17</summary>

## Changelog for v1.2.233

client/modules/showdata/inventory.lua: Add direct item input to kit editor with validation by jumalley

config/detect.lua: Add direct item input to kit editor with validation by jumalley

locales/en.lua: Add direct item input to kit editor with validation by jumalley

locales/fr.lua: Add direct item input to kit editor with validation by jumalley

server/modules/inventory.lua: Add direct item input to kit editor with validation by jumalley



</details>

<details>
<summary><strong>v1.2.234</strong> – 2025-09-23 23:17</summary>

## Changelog for v1.2.234

client/events.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

client/modules/adminduty.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

client/modules/modes/menu.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

client/modules/modes/modes.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

client/modules/modes/noclip.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

client/modules/modes/utils.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

client/modules/showdata/inventory.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

locales/en.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

locales/fr.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

server/functions.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

server/modules/callbacks.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

server/modules/inventory.lua: Add crash recovery, infinite ammo, and kit logs features by jumalley

sql/adminmenu.sql: Add crash recovery, infinite ammo, and kit logs features by jumalley



</details>

<details>
<summary><strong>v1.2.235</strong> – 2025-09-24 18:51</summary>

## Changelog for v1.2.235

client/events.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/functions.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/adminduty.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/callbacks.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/modes/modes.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/modes/spectate.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/rcore_integration.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/settings/preferences.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/showdata/manage.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

client/modules/showdata/vehicles.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

config/config.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

config/detect.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

locales/en.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

locales/fr.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

server/custom/report/rcore_report.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

server/events.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

server/functions.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

server/modules/callbacks.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

server/modules/rcore_integration.lua: Add convar config, rcore_report integration, and enhanced spectate by jumalley

sql/adminmenu.sql: Add convar config, rcore_report integration, and enhanced spectate by jumalley



</details>

<details>
<summary><strong>v1.2.236</strong> – 2025-09-24 19:54</summary>

## Changelog for v1.2.236

client/modules/adminduty.lua: Add invincible admin preference and report script menu by jumalley

client/modules/onlineplayers.lua: Add invincible admin preference and report script menu by jumalley

client/modules/settings/modules.lua: Add invincible admin preference and report script menu by jumalley

client/modules/settings/preferences.lua: Add invincible admin preference and report script menu by jumalley

locales/en.lua: Add invincible admin preference and report script menu by jumalley

locales/fr.lua: Add invincible admin preference and report script menu by jumalley

server/events.lua: Add invincible admin preference and report script menu by jumalley

server/modules/uniqueid.lua: Add invincible admin preference and report script menu by jumalley



</details>

<details>
<summary><strong>v1.2.237</strong> – 2025-09-24 20:27</summary>

## Changelog for v1.2.237

client/modules/adminduty.lua: Show enabled admin preferences in duty notification by jumalley

locales/en.lua: Show enabled admin preferences in duty notification by jumalley

locales/fr.lua: Show enabled admin preferences in duty notification by jumalley



</details>

<details>
<summary><strong>v1.2.238</strong> – 2025-09-24 20:35</summary>

## Changelog for v1.2.238

client/modules/adminduty.lua: Remove auto-invincible admin duty preference by jumalley

client/modules/main.lua: Remove auto-invincible admin duty preference by jumalley

client/modules/settings/preferences.lua: Remove auto-invincible admin duty preference by jumalley

locales/en.lua: Remove auto-invincible admin duty preference by jumalley

locales/fr.lua: Remove auto-invincible admin duty preference by jumalley



</details>

<details>
<summary><strong>v1.2.239</strong> – 2025-09-25 20:04</summary>

## Changelog for v1.2.239

client/events.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

client/modules/adminduty.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

client/modules/main.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

client/modules/modes/menu.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

client/modules/modes/modes.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

client/modules/modes/utils.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

config/perms.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

locales/en.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

locales/fr.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley

server/modules/callbacks.lua: Add Pistol Staff mode and keybinds for admin menu by jumalley



</details>

<details>
<summary><strong>v1.2.240</strong> – 2025-09-25 20:25</summary>

## Changelog for v1.2.240

client/modules/adminduty.lua: Add grouped mode notifications and auto-enable staff modes by jumalley

client/modules/modes/modes.lua: Add grouped mode notifications and auto-enable staff modes by jumalley

client/modules/modes/utils.lua: Add grouped mode notifications and auto-enable staff modes by jumalley

client/modules/settings/preferences.lua: Add grouped mode notifications and auto-enable staff modes by jumalley

locales/en.lua: Add grouped mode notifications and auto-enable staff modes by jumalley

locales/fr.lua: Add grouped mode notifications and auto-enable staff modes by jumalley



</details>

<details>
<summary><strong>v1.2.241</strong> – 2025-09-25 20:33</summary>

## Changelog for v1.2.241

client/modules/modes/modes.lua: Refactor pistol staff UI and key mapping logic by jumalley

client/modules/modes/utils.lua: Refactor pistol staff UI and key mapping logic by jumalley



</details>

<details>
<summary><strong>v1.2.242</strong> – 2025-09-25 20:56</summary>

## Changelog for v1.2.242

client/modules/adminduty.lua: Unify scaleform instructions for noclip and pistol staff by jumalley

client/modules/modes/modes.lua: Unify scaleform instructions for noclip and pistol staff by jumalley

client/modules/modes/noclip.lua: Unify scaleform instructions for noclip and pistol staff by jumalley

client/modules/modes/utils.lua: Unify scaleform instructions for noclip and pistol staff by jumalley

server/events.lua: Clear crash recovery state on normal disconnect by jumalley



</details>

<details>
<summary><strong>v1.2.243</strong> – 2025-09-25 21:04</summary>

## Changelog for v1.2.243

client/modules/adminduty.lua: Refactor admin instructions to unified scaleform system by jumalley

client/modules/modes/noclip.lua: Refactor admin instructions to unified scaleform system by jumalley

client/modules/modes/utils.lua: Refactor admin instructions to unified scaleform system by jumalley



</details>

<details>
<summary><strong>v1.2.244</strong> – 2025-09-25 21:22</summary>

## Changelog for v1.2.244

client/modules/adminduty.lua: Update pistol staff keybinds and remove TextUI instructions by jumalley

client/modules/modes/modes.lua: Update pistol staff keybinds and remove TextUI instructions by jumalley

client/modules/modes/utils.lua: Update pistol staff keybinds and remove TextUI instructions by jumalley

locales/en.lua: Update pistol staff keybinds and remove TextUI instructions by jumalley

locales/fr.lua: Update pistol staff keybinds and remove TextUI instructions by jumalley



</details>

<details>
<summary><strong>v1.2.245</strong> – 2025-09-25 21:26</summary>

## Changelog for v1.2.245

client/modules/modes/utils.lua: Restore E and G keys for pistol staff actions by jumalley

locales/en.lua: Restore E and G keys for pistol staff actions by jumalley

locales/fr.lua: Restore E and G keys for pistol staff actions by jumalley



</details>

<details>
<summary><strong>v1.2.246</strong> – 2025-09-26 14:27</summary>

## Changelog for v1.2.246

client/modules/adminduty.lua: Remove crash recovery system and update keybinds by jumalley

client/modules/modes/modes.lua: Remove crash recovery system and update keybinds by jumalley

client/modules/modes/noclip.lua: Remove crash recovery system and update keybinds by jumalley

client/modules/modes/spectate.lua: Remove crash recovery system and update keybinds by jumalley

client/modules/modes/utils.lua: Remove crash recovery system and update keybinds by jumalley

locales/en.lua: Remove crash recovery system and update keybinds by jumalley

locales/fr.lua: Remove crash recovery system and update keybinds by jumalley

server/events.lua: Remove crash recovery system and update keybinds by jumalley

server/functions.lua: Remove crash recovery system and update keybinds by jumalley

server/modules/callbacks.lua: Remove crash recovery system and update keybinds by jumalley



</details>

<details>
<summary><strong>v1.2.247</strong> – 2025-09-26 14:40</summary>

## Changelog for v1.2.247

client/modules/adminduty.lua: Add debug logging to admin duty and spectate modules by jumalley

client/modules/modes/spectate.lua: Add debug logging to admin duty and spectate modules by jumalley

client/modules/modes/utils.lua: Add debug logging to admin duty and spectate modules by jumalley

server/modules/modes/spectate.lua: Add debug logging to admin duty and spectate modules by jumalley



</details>

<details>
<summary><strong>v1.2.248</strong> – 2025-09-26 14:52</summary>

## Changelog for v1.2.248

client/modules/modes/spectate.lua: Improve spectate mode reliability and add debug logs by jumalley



</details>

<details>
<summary><strong>v1.2.249</strong> – 2025-09-26 15:01</summary>

## Changelog for v1.2.249

client/modules/modes/spectate.lua: Add spectate state export and improve scaleform handling by jumalley

client/modules/modes/utils.lua: Add spectate state export and improve scaleform handling by jumalley



</details>

<details>
<summary><strong>v1.2.250</strong> – 2025-09-26 15:20</summary>

## Changelog for v1.2.250

client/modules/adminduty.lua: Suppress mode notifications during admin duty changes by jumalley

client/modules/modes/modes.lua: Suppress mode notifications during admin duty changes by jumalley

client/modules/modes/spectate.lua: Suppress mode notifications during admin duty changes by jumalley



</details>

<details>
<summary><strong>v1.2.251</strong> – 2025-09-26 15:28</summary>

## Changelog for v1.2.251

client/modules/modes/modes.lua: Improve spectate mode UI handling and add debug logs by jumalley

client/modules/modes/spectate.lua: Improve spectate mode UI handling and add debug logs by jumalley



</details>

<details>
<summary><strong>v1.2.252</strong> – 2025-09-26 15:47</summary>

## Changelog for v1.2.252

client/modules/modes/modes.lua: Add robust spectate TextUI override and keybind handling by jumalley

client/modules/modes/spectate.lua: Add robust spectate TextUI override and keybind handling by jumalley

client/modules/modes/utils.lua: Add robust spectate TextUI override and keybind handling by jumalley

client/spectate_keybind_handler.lua: Add robust spectate TextUI override and keybind handling by jumalley

client/spectate_textui_patch.lua: Add robust spectate TextUI override and keybind handling by jumalley

client/spectate_ui_fix.lua: Add robust spectate TextUI override and keybind handling by jumalley

client/textui_style_comparison.lua: Add robust spectate TextUI override and keybind handling by jumalley



</details>

<details>
<summary><strong>v1.2.253</strong> – 2025-09-26 16:07</summary>

## Changelog for v1.2.253

client/modules/modes/modes.lua: Add isCurrentlySpectating fallback and test script by jumalley

client/test_spectate_function.lua: Add isCurrentlySpectating fallback and test script by jumalley



</details>

<details>
<summary><strong>v1.2.254</strong> – 2025-09-26 16:42</summary>

## Changelog for v1.2.254

client/modules/modes/spectate.lua: Refactor and unify spectate system logic by jumalley

client/spectate_keybind_handler.lua: Refactor and unify spectate system logic by jumalley

client/spectate_textui_patch.lua: Refactor and unify spectate system logic by jumalley

client/spectate_ui_fix.lua: Refactor and unify spectate system logic by jumalley

client/test_spectate_function.lua: Refactor and unify spectate system logic by jumalley

client/textui_style_comparison.lua: Refactor and unify spectate system logic by jumalley



</details>

<details>
<summary><strong>v1.2.255</strong> – 2025-09-26 17:18</summary>

## Changelog for v1.2.255

client/modules/callbacks.lua: Refactor spectate and voice data handling for pma-voice by jumalley

client/modules/modes/spectate.lua: Refactor spectate and voice data handling for pma-voice by jumalley

server/custom/voice/pma-voice.lua: Refactor spectate and voice data handling for pma-voice by jumalley

server/modules/callbacks.lua: Refactor spectate and voice data handling for pma-voice by jumalley



</details>

<details>
<summary><strong>v1.2.256</strong> – 2025-09-26 17:43</summary>

## Changelog for v1.2.256

client/modules/modes/spectate.lua: Add context-aware spectate controls and showdata integration by jumalley

client/modules/showdata/manage.lua: Add context-aware spectate controls and showdata integration by jumalley



</details>

<details>
<summary><strong>v1.2.257</strong> – 2025-09-26 17:57</summary>

## Changelog for v1.2.257

client/modules/modes/spectate.lua: Enhance spectate mode debug logging and TextUI handling by jumalley

client/modules/modes/utils.lua: Enhance spectate mode debug logging and TextUI handling by jumalley



</details>

<details>
<summary><strong>v1.2.258</strong> – 2025-09-26 18:07</summary>

## Changelog for v1.2.258

client/modules/modes/spectate.lua: Prevent R key conflict with staff weapon in spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.259</strong> – 2025-09-26 18:14</summary>

## Changelog for v1.2.259

client/modules/modes/spectate.lua: Improve spectate scaleform reliability and debugging by jumalley



</details>

<details>
<summary><strong>v1.2.260</strong> – 2025-09-26 18:19</summary>

## Changelog for v1.2.260

client/modules/modes/spectate.lua: Add debug logging to spectate mode functions by jumalley



</details>

<details>
<summary><strong>v1.2.261</strong> – 2025-09-26 18:29</summary>

## Changelog for v1.2.261

client/modules/modes/spectate.lua: Restore original noclip state after spectating by jumalley



</details>

<details>
<summary><strong>v1.2.262</strong> – 2025-09-26 18:40</summary>

## Changelog for v1.2.262

client/modules/modes/spectate.lua: Fix order of noclip restoration after spectate by jumalley



</details>

<details>
<summary><strong>v1.2.263</strong> – 2025-09-26 18:55</summary>

## Changelog for v1.2.263

client/modules/adminduty.lua: Improve admin entity actions and spectate camera cleanup by jumalley

client/modules/modes/spectate.lua: Improve admin entity actions and spectate camera cleanup by jumalley



</details>

<details>
<summary><strong>v1.2.264</strong> – 2025-09-26 19:17</summary>

## Changelog for v1.2.264

client/modules/adminduty.lua: Update key bindings for admin and spectate modes by jumalley

client/modules/modes/spectate.lua: Update key bindings for admin and spectate modes by jumalley

client/modules/modes/utils.lua: Update key bindings for admin and spectate modes by jumalley



</details>

<details>
<summary><strong>v1.2.265</strong> – 2025-09-26 19:39</summary>

## Changelog for v1.2.265

client/modules/modes/spectate.lua: Remove debug prints and enhance spectate UI by jumalley



</details>

<details>
<summary><strong>v1.2.266</strong> – 2025-09-26 19:49</summary>

## Changelog for v1.2.266

client/modules/modes/spectate.lua: Remove debug logging from spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.267</strong> – 2025-09-26 20:03</summary>

## Changelog for v1.2.267

client/modules/modes/spectate.lua: Improve scaleform cleanup in spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.268</strong> – 2025-09-26 20:16</summary>

## Changelog for v1.2.268

client/modules/modes/spectate.lua: Add debug print statements to spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.269</strong> – 2025-09-26 21:18</summary>

## Changelog for v1.2.269

client/modules/modes/spectate.lua: Improve spectate mode state and voice data handling by jumalley

server/custom/voice/pma-voice.lua: Improve spectate mode state and voice data handling by jumalley

server/modules/callbacks.lua: Improve spectate mode state and voice data handling by jumalley



</details>

<details>
<summary><strong>v1.2.270</strong> – 2025-09-26 21:28</summary>

## Changelog for v1.2.270

client/modules/modes/spectate.lua: Enable voice proximity mode in spectate settings by jumalley



</details>

<details>
<summary><strong>v1.2.271</strong> – 2025-09-26 21:44</summary>

## Changelog for v1.2.271

client/modules/modes/spectate.lua: Remove debug print statements from spectate modules by jumalley

client/modules/modes/utils.lua: Remove debug print statements from spectate modules by jumalley

server/modules/callbacks.lua: Remove debug print statements from spectate modules by jumalley



</details>

<details>
<summary><strong>v1.2.272</strong> – 2025-09-26 22:00</summary>

## Changelog for v1.2.272

client/modules/modes/spectate.lua: Localize spectate info and improve debug logging by jumalley

locales/en.lua: Localize spectate info and improve debug logging by jumalley

locales/fr.lua: Localize spectate info and improve debug logging by jumalley



</details>

<details>
<summary><strong>v1.2.273</strong> – 2025-09-26 22:21</summary>

## Changelog for v1.2.273

client/custom/textui/ox_lib.lua: Add real-time voice state sync for spectate mode by jumalley

client/custom/voice/pma-voice.lua: Add real-time voice state sync for spectate mode by jumalley

client/modules/modes/spectate.lua: Add real-time voice state sync for spectate mode by jumalley

server/custom/voice/pma-voice.lua: Add real-time voice state sync for spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.274</strong> – 2025-09-27 11:09</summary>

## Changelog for v1.2.274

client/modules/adminduty.lua: Refactor admin duty logic and clean up code by jumalley



</details>

<details>
<summary><strong>v1.2.275</strong> – 2025-09-27 11:24</summary>

## Changelog for v1.2.275

client/modules/modes/spectate.lua: Refactor spectate scaleform creation and cleanup debug logs by jumalley



</details>

<details>
<summary><strong>v1.2.276</strong> – 2025-09-27 12:20</summary>

## Changelog for v1.2.276

client/modules/modes/spectate.lua: Refactor admin duty checks and add player coords callback by jumalley

server/modules/callbacks.lua: Refactor admin duty checks and add player coords callback by jumalley

server/modules/rcore_integration.lua: Refactor admin duty checks and add player coords callback by jumalley



</details>

<details>
<summary><strong>v1.2.277</strong> – 2025-09-27 12:36</summary>

## Changelog for v1.2.277

client/custom/voice/pma-voice.lua: Enhance spectate mode voice and control features by jumalley

client/modules/modes/spectate.lua: Enhance spectate mode voice and control features by jumalley



</details>

<details>
<summary><strong>v1.2.278</strong> – 2025-09-27 13:42</summary>

## Changelog for v1.2.278

client/custom/voice/pma-voice.lua: Improve spectate mode controls and voice state sync by jumalley

client/modules/modes/spectate.lua: Improve spectate mode controls and voice state sync by jumalley



</details>

<details>
<summary><strong>v1.2.279</strong> – 2025-09-27 14:12</summary>

## Changelog for v1.2.279

client/custom/voice/pma-voice.lua: Improve voice and spectate UI synchronization by jumalley

client/modules/modes/spectate.lua: Improve voice and spectate UI synchronization by jumalley



</details>

<details>
<summary><strong>v1.2.280</strong> – 2025-09-27 14:24</summary>

## Changelog for v1.2.280

client/modules/modes/spectate.lua: Add debounce to spectate exit key and improve noclip restore by jumalley



</details>

<details>
<summary><strong>v1.2.281</strong> – 2025-09-27 15:02</summary>

## Changelog for v1.2.281

client/custom/voice/pma-voice.lua: Refactor spectate and voice modules for clarity by jumalley

client/modules/modes/spectate.lua: Refactor spectate and voice modules for clarity by jumalley

client/modules/showdata/manage.lua: Refactor spectate and voice modules for clarity by jumalley



</details>

<details>
<summary><strong>v1.2.282</strong> – 2025-09-27 15:14</summary>

## Changelog for v1.2.282

client/modules/modes/spectate.lua: Improve spectate exit handling and prevent double processing by jumalley



</details>

<details>
<summary><strong>v1.2.283</strong> – 2025-09-27 15:20</summary>

## Changelog for v1.2.283

client/modules/modes/spectate.lua: Switch to legacy scaleform API for spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.284</strong> – 2025-09-27 15:33</summary>

## Changelog for v1.2.284

client/modules/modes/spectate.lua: Update instructional buttons to use native controls by jumalley



</details>

<details>
<summary><strong>v1.2.285</strong> – 2025-09-27 15:50</summary>

## Changelog for v1.2.285

client/modules/modes/spectate.lua: Improve spectate mode exit handling and data callback by jumalley

server/modules/callbacks.lua: Improve spectate mode exit handling and data callback by jumalley



</details>

<details>
<summary><strong>v1.2.286</strong> – 2025-09-27 15:56</summary>

## Changelog for v1.2.286

client/modules/modes/spectate.lua: Improve spectate exit logic and add debug logs by jumalley



</details>

<details>
<summary><strong>v1.2.287</strong> – 2025-09-27 16:25</summary>

## Changelog for v1.2.287

client/custom/voice/pma-voice.lua: Improve spectate voice debug and UI feedback by jumalley

client/modules/modes/modes.lua: Improve spectate voice debug and UI feedback by jumalley

client/modules/modes/spectate.lua: Improve spectate voice debug and UI feedback by jumalley

locales/en.lua: Improve spectate voice debug and UI feedback by jumalley

locales/fr.lua: Improve spectate voice debug and UI feedback by jumalley

server/custom/voice/pma-voice.lua: Improve spectate voice debug and UI feedback by jumalley

server/modules/callbacks.lua: Improve spectate voice debug and UI feedback by jumalley



</details>

<details>
<summary><strong>v1.2.288</strong> – 2025-09-27 16:55</summary>

## Changelog for v1.2.288

client/modules/modes/spectate.lua: Improve spectate UI and voice debug logging by jumalley

server/custom/voice/pma-voice.lua: Improve spectate UI and voice debug logging by jumalley



</details>

<details>
<summary><strong>v1.2.289</strong> – 2025-09-27 17:58</summary>

## Changelog for v1.2.289

client/custom/voice/pma-voice.lua: Remove debug print statements from voice and spectate modules by jumalley

client/modules/callbacks.lua: Remove debug print statements from voice and spectate modules by jumalley

client/modules/modes/spectate.lua: Remove debug print statements from voice and spectate modules by jumalley

server/custom/voice/pma-voice.lua: Remove debug print statements from voice and spectate modules by jumalley

server/modules/callbacks.lua: Remove debug print statements from voice and spectate modules by jumalley



</details>

<details>
<summary><strong>v1.2.290</strong> – 2025-09-27 18:27</summary>

## Changelog for v1.2.290

client/modules/callbacks.lua: Refactor voice data callbacks and improve spectate mode by jumalley

client/modules/modes/spectate.lua: Refactor voice data callbacks and improve spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.291</strong> – 2025-09-27 18:45</summary>

## Changelog for v1.2.291

server/modules/callbacks.lua: Validate player existence in spectate callback by jumalley



</details>

<details>
<summary><strong>v1.2.292</strong> – 2025-09-27 19:14</summary>

## Changelog for v1.2.292

client/modules/modes/modes.lua: Improve spectate mode reliability and add debug logging by jumalley

client/modules/modes/spectate.lua: Improve spectate mode reliability and add debug logging by jumalley

server/modules/callbacks.lua: Improve spectate mode reliability and add debug logging by jumalley



</details>

<details>
<summary><strong>v1.2.293</strong> – 2025-09-27 19:35</summary>

## Changelog for v1.2.293

client/modules/modes/spectate.lua: Add debug logging for spectate mode and callbacks by jumalley

server/modules/callbacks.lua: Add debug logging for spectate mode and callbacks by jumalley



</details>

<details>
<summary><strong>v1.2.294</strong> – 2025-09-27 20:12</summary>

## Changelog for v1.2.294

client/modules/jail.lua: Refactor spectate and jail logic, remove debug prints by jumalley

client/modules/modes/spectate.lua: Refactor spectate and jail logic, remove debug prints by jumalley

client/modules/showdata/manage.lua: Refactor spectate and jail logic, remove debug prints by jumalley



</details>

<details>
<summary><strong>v1.2.295</strong> – 2025-09-27 20:20</summary>

## Changelog for v1.2.295

client/modules/showdata/manage.lua: Improve freeze button logic in sanction menu by jumalley



</details>

<details>
<summary><strong>v1.2.296</strong> – 2025-09-27 20:34</summary>

## Changelog for v1.2.296

client/modules/showdata/manage.lua: Improve sanction menu safety and enable jail system by jumalley

config/config.lua: Improve sanction menu safety and enable jail system by jumalley



</details>

<details>
<summary><strong>v1.2.297</strong> – 2025-09-27 22:25</summary>

## Changelog for v1.2.297

client/modules/jail.lua: Fix jail and spectate player handling, update config by jumalley

client/modules/modes/spectate.lua: Fix jail and spectate player handling, update config by jumalley

config/config.lua: Fix jail and spectate player handling, update config by jumalley



</details>

<details>
<summary><strong>v1.2.298</strong> – 2025-09-28 02:01</summary>

## Changelog for v1.2.298

client/custom/zombies/hrs_zombiesV2.lua: Add admin option to spawn zombie horde by jumalley

client/modules/showdata/zombie.lua: Add admin option to spawn zombie horde by jumalley

locales/en.lua: Add admin option to spawn zombie horde by jumalley

locales/fr.lua: Add admin option to spawn zombie horde by jumalley

server/modules/callbacks.lua: Add admin option to spawn zombie horde by jumalley



</details>

<details>
<summary><strong>v1.2.299</strong> – 2025-09-28 15:44</summary>

## Changelog for v1.2.299\n\nNo significant changes in this release.

</details>

<details>
<summary><strong>v1.2.300</strong> – 2025-09-28 16:01</summary>

## Changelog for v1.2.300\n\nNo significant changes in this release.

</details>

<details>
<summary><strong>v1.2.301</strong> – 2025-09-28 17:24</summary>

## Changelog for v1.2.301

client/modules/crew.lua: Add HRS Base Building crew management integration by jumalley

client/modules/main.lua: Add HRS Base Building crew management integration by jumalley

client/modules/onlineplayers.lua: Add HRS Base Building crew management integration by jumalley

client/modules/settings/modules.lua: Add HRS Base Building crew management integration by jumalley

config/detect.lua: Add HRS Base Building crew management integration by jumalley

locales/en.lua: Add HRS Base Building crew management integration by jumalley

locales/fr.lua: Add HRS Base Building crew management integration by jumalley

server/custom/gangs/hrs_base_building.lua: Add HRS Base Building crew management integration by jumalley

server/modules/crew.lua: Add HRS Base Building crew management integration by jumalley

server/utils.lua: Add HRS Base Building crew management integration by jumalley



</details>

<details>
<summary><strong>v1.2.302</strong> – 2025-09-28 18:02</summary>

## Changelog for v1.2.302

client/functions.lua: Add HRS Base Building crew management integration by jumalley

client/modules/main.lua: Add HRS Base Building crew management integration by jumalley

client/modules/onlineplayers.lua: Add HRS Base Building crew management integration by jumalley

client/modules/showdata/crew.lua: Add HRS Base Building crew management integration by jumalley

client/modules/showdata/main.lua: Add HRS Base Building crew management integration by jumalley

locales/en.lua: Add HRS Base Building crew management integration by jumalley

locales/fr.lua: Add HRS Base Building crew management integration by jumalley

server/custom/framework/esx.lua: Add HRS Base Building crew management integration by jumalley

server/custom/framework/qb.lua: Add HRS Base Building crew management integration by jumalley

server/custom/gangs/hrs_base_building.lua: Add HRS Base Building crew management integration by jumalley

server/functions.lua: Add HRS Base Building crew management integration by jumalley

server/modules/callbacks.lua: Add HRS Base Building crew management integration by jumalley

server/modules/crew.lua: Add HRS Base Building crew management integration by jumalley



</details>

<details>
<summary><strong>v1.2.303</strong> – 2025-09-28 19:46</summary>

## Changelog for v1.2.303

client/functions.lua: Add airdrop and vehicle modification modules by jumalley

client/modules/adminduty.lua: Add airdrop and vehicle modification modules by jumalley

client/modules/airdrop.lua: Add airdrop and vehicle modification modules by jumalley

client/modules/build.lua: Add airdrop and vehicle modification modules by jumalley

client/modules/settings/modules.lua: Add airdrop and vehicle modification modules by jumalley

client/modules/vehiclemodifications.lua: Add airdrop and vehicle modification modules by jumalley

config/airdrop.lua: Add airdrop and vehicle modification modules by jumalley

config/detect.lua: Add airdrop and vehicle modification modules by jumalley

config/options.lua: Add airdrop and vehicle modification modules by jumalley

config/perms.lua: Add airdrop and vehicle modification modules by jumalley

locales/en.lua: Add airdrop and vehicle modification modules by jumalley

server/modules/airdrop.lua: Add airdrop and vehicle modification modules by jumalley

server/modules/vehiclemodifications.lua: Add airdrop and vehicle modification modules by jumalley



</details>

<details>
<summary><strong>v1.2.304</strong> – 2025-09-29 00:01</summary>

## Changelog for v1.2.304

client/modules/showdata/main.lua: Add player permissions viewer to admin menu by jumalley

client/modules/showdata/permissions.lua: Add player permissions viewer to admin menu by jumalley

config/perms.lua: Add player permissions viewer to admin menu by jumalley

locales/en.lua: Add player permissions viewer to admin menu by jumalley

locales/fr.lua: Add player permissions viewer to admin menu by jumalley

server/modules/permissions.lua: Add player permissions viewer to admin menu by jumalley



</details>

<details>
<summary><strong>v1.2.305</strong> – 2025-10-03 21:01</summary>

## Changelog for v1.2.305

server/modules/crew.lua: Update player retrieval function in GetPlayerCrew by jumalley



</details>

<details>
<summary><strong>v1.2.306</strong> – 2025-10-03 21:05</summary>

## Changelog for v1.2.306

client/modules/settings/modules.lua: Merge branch 'main' of https://github.com/jumalley/adminmenu by jumalley



</details>

<details>
<summary><strong>v1.2.307</strong> – 2025-10-03 21:38</summary>

## Changelog for v1.2.307

client/events.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley

client/modules/adminduty.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley

client/modules/airdrop.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley

client/modules/onlineplayers.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley

locales/en.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley

server/events.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley

server/modules/callbacks.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley

server/modules/rcore_integration.lua: Refactor vehicle tuning and improve crew/airdrop features by jumalley



</details>

<details>
<summary><strong>v1.2.308</strong> – 2025-10-03 21:44</summary>

## Changelog for v1.2.308

client/modules/modes/spectate.lua: Sync admin radio with spectated player in spectate mode by jumalley



</details>

<details>
<summary><strong>v1.2.309</strong> – 2025-10-03 21:50</summary>

## Changelog for v1.2.309

config/hrs_airdrop.lua: Rename airdrop.lua to hrs_airdrop.lua by jumalley



</details>

<details>
<summary><strong>v1.2.310</strong> – 2025-10-03 22:11</summary>

## Changelog for v1.2.310

server/modules/callbacks.lua: Refactor crew retrieval to use direct DB query by jumalley

server/modules/crew.lua: Refactor crew retrieval to use direct DB query by jumalley



</details>

<details>
<summary><strong>v1.2.311</strong> – 2025-10-03 22:52</summary>

## Changelog for v1.2.311

client/events.lua: Refactor admin menu integration and improve validation by jumalley

client/modules/main.lua: Refactor admin menu integration and improve validation by jumalley

client/modules/modes/menu.lua: Refactor admin menu integration and improve validation by jumalley

client/modules/rcore_integration.lua: Refactor admin menu integration and improve validation by jumalley

server/custom/crew/hrs_base_building.lua: Refactor admin menu integration and improve validation by jumalley

server/modules/rcore_integration.lua: Refactor admin menu integration and improve validation by jumalley



</details>

<details>
<summary><strong>v1.2.312</strong> – 2025-10-04 12:18</summary>

## Changelog for v1.2.312

client/modules/onlineplayers.lua: Add advanced crew management and smart search by jumalley

client/modules/showdata/crew.lua: Add advanced crew management and smart search by jumalley

client/modules/showdata/permissions.lua: Add advanced crew management and smart search by jumalley

locales/en.lua: Add advanced crew management and smart search by jumalley

locales/fr.lua: Add advanced crew management and smart search by jumalley

server/custom/crew/hrs_base_building.lua: Add advanced crew management and smart search by jumalley

server/modules/crew.lua: Add advanced crew management and smart search by jumalley



</details>

<details>
<summary><strong>v1.2.313</strong> – 2025-10-04 23:08</summary>

## Changelog for v1.2.313

client/modules/airdrop.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

client/modules/onlineplayers.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

client/modules/showdata/general.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

client/modules/showdata/main.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

client/modules/showdata/permissions.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

client/modules/vehiclemodifications.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

config/config.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

config/options.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

config/perms.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

locales/en.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

locales/fr.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

server/custom/inventory/ox.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

server/modules/airdrop.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley

server/modules/callbacks.lua: Enhance admin menu: airdrop, permissions, and crew support by jumalley



</details>

<details>
<summary><strong>v1.2.314</strong> – 2025-10-05 00:05</summary>

## Changelog for v1.2.314

client/functions.lua: Enhance vehicle upgrade and god mode features by jumalley

client/modules/modes/modes.lua: Enhance vehicle upgrade and god mode features by jumalley

client/modules/onlineplayers.lua: Enhance vehicle upgrade and god mode features by jumalley

config/options.lua: Enhance vehicle upgrade and god mode features by jumalley

locales/en.lua: Enhance vehicle upgrade and god mode features by jumalley

locales/fr.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/crew/hrs_base_building.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/inventory/ox.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/inventory/qs.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/multicharacter/multicharacter.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/phone/lb-phone.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/phone/qs-smartphone-pro.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/phone/qs-smartphone.lua: Enhance vehicle upgrade and god mode features by jumalley

server/custom/report/rcore_report.lua: Enhance vehicle upgrade and god mode features by jumalley

server/functions.lua: Enhance vehicle upgrade and god mode features by jumalley

server/modules/crew.lua: Enhance vehicle upgrade and god mode features by jumalley



</details>

<details>
<summary><strong>v1.2.315</strong> – 2025-10-05 00:26</summary>

## Changelog for v1.2.315

client/modules/onlineplayers.lua: Improve crew detection and add debug tools by jumalley

client/modules/showdata/permissions.lua: Improve crew detection and add debug tools by jumalley

locales/en.lua: Improve crew detection and add debug tools by jumalley

locales/fr.lua: Improve crew detection and add debug tools by jumalley

server/modules/callbacks.lua: Improve crew detection and add debug tools by jumalley

server/modules/commands.lua: Improve crew detection and add debug tools by jumalley

server/modules/crew.lua: Improve crew detection and add debug tools by jumalley

server/modules/rcore_integration.lua: Improve crew detection and add debug tools by jumalley



</details>

<details>
<summary><strong>v1.2.316</strong> – 2025-10-05 00:43</summary>

## Changelog for v1.2.316

.gitignore: Improve validation and database integration for crew and admin duty by jumalley

client/modules/adminduty.lua: Improve validation and database integration for crew and admin duty by jumalley

server/custom/inventory/ox.lua: Improve validation and database integration for crew and admin duty by jumalley

server/modules/crew.lua: Improve validation and database integration for crew and admin duty by jumalley

server/modules/rcore_integration.lua: Improve validation and database integration for crew and admin duty by jumalley



</details>

<details>
<summary><strong>v1.2.317</strong> – 2025-10-05 01:49</summary>

## Changelog for v1.2.317

server/custom/crew/hrs_base_building.lua: Refactor HRS crew management and unify MySQL usage by jumalley

server/modules/callbacks.lua: Refactor HRS crew management and unify MySQL usage by jumalley

server/modules/crew.lua: Refactor HRS crew management and unify MySQL usage by jumalley



</details>

<details>
<summary><strong>v1.2.318</strong> – 2025-10-14 22:18</summary>

## Changelog for v1.2.318

TESTING_CHECKLIST.md: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/custom/doorlock/ox_doorlock.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/custom/target/ox_target.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/adminduty.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/airdrop.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/callbacks.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/doorlock_handlers.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/ped_preview.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/rcore_drunk.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/rcore_integration.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/settings/modules.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/settings/preferences.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/showdata/appearance.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/showdata/crew.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/showdata/health.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

client/modules/showdata/miscs.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

config/detect.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

config/options.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

config/perms.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

locales/en.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

locales/fr.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

server/custom/doorlock/ox_doorlock.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

server/custom/target/ox_target.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

server/events.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

server/modules/callbacks.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

server/modules/crew.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley

server/modules/rcore_integration.lua: Integrate ox_doorlock and ox_target with adminmenu by jumalley



</details>

<details>
<summary><strong>v1.2.319</strong> – 2025-10-14 22:33</summary>

## Changelog for v1.2.319

config/options.lua: Update crew module to use hrs_base_building by jumalley

server/modules/crew.lua: Update crew module to use hrs_base_building by jumalley



</details>

<details>
<summary><strong>v1.2.320</strong> – 2025-10-15 18:12</summary>

## Changelog for v1.2.320

client/modules/adminduty.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

client/modules/airdrop.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

client/modules/doorlock_handlers.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

config/hrs_airdrop.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

config/perms.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

locales/en.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

locales/fr.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

server/events.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley

server/modules/airdrop.lua: Add advanced doorlock admin management and airdrop rate limiting by jumalley



</details>

<details>
<summary><strong>v1.2.321</strong> – 2025-10-16 19:52</summary>

## Changelog for v1.2.321

client/modules/showdata/crew.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

config/config.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/custom/crew/fallback.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/custom/crew/hrs_base_building.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/custom/framework/esx.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/custom/framework/qb.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/custom/inventory/ox.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/functions.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/modules/callbacks.lua: Improve crew and admin weapon handling, add fallbacks by jumalley

server/modules/crew.lua: Improve crew and admin weapon handling, add fallbacks by jumalley



</details>

<details>
<summary><strong>v1.2.322</strong> – 2025-10-16 20:12</summary>

## Changelog for v1.2.322

client/modules/adminduty.lua: Enhance admin menu with crew and entity debug features by jumalley

client/modules/onlineplayers.lua: Enhance admin menu with crew and entity debug features by jumalley

config/config.lua: Enhance admin menu with crew and entity debug features by jumalley

locales/en.lua: Enhance admin menu with crew and entity debug features by jumalley

server/custom/crew/hrs_base_building.lua: Enhance admin menu with crew and entity debug features by jumalley

server/modules/callbacks.lua: Enhance admin menu with crew and entity debug features by jumalley



</details>

<details>
<summary><strong>v1.2.323</strong> – 2025-10-16 20:29</summary>

## Changelog for v1.2.323

client/modules/adminduty.lua: Add sk_halloween troll options and callbacks by jumalley

client/modules/showdata/troll.lua: Add sk_halloween troll options and callbacks by jumalley

config/detect.lua: Add sk_halloween troll options and callbacks by jumalley

config/perms.lua: Add sk_halloween troll options and callbacks by jumalley

locales/en.lua: Add sk_halloween troll options and callbacks by jumalley

locales/fr.lua: Add sk_halloween troll options and callbacks by jumalley

server/modules/airdrop.lua: Add sk_halloween troll options and callbacks by jumalley

server/modules/callbacks.lua: Add sk_halloween troll options and callbacks by jumalley

server/modules/vehiclemodifications.lua: Add sk_halloween troll options and callbacks by jumalley



</details>

<details>
<summary><strong>v1.2.324</strong> – 2025-10-16 21:18</summary>

## Changelog for v1.2.324

client/modules/adminduty.lua: Enhance airdrop and door integration, add sk_halloween support by jumalley

client/modules/airdrop.lua: Enhance airdrop and door integration, add sk_halloween support by jumalley

client/modules/settings/modules.lua: Enhance airdrop and door integration, add sk_halloween support by jumalley

locales/en.lua: Enhance airdrop and door integration, add sk_halloween support by jumalley

locales/fr.lua: Enhance airdrop and door integration, add sk_halloween support by jumalley

server/modules/airdrop.lua: Enhance airdrop and door integration, add sk_halloween support by jumalley



</details>

<details>
<summary><strong>v1.2.325</strong> – 2025-10-16 21:40</summary>

## Changelog for v1.2.325

client/modules/airdrop.lua: Refactor airdrop and ped preview integration, improve doorlock handling by jumalley

client/modules/doorlock_handlers.lua: Refactor airdrop and ped preview integration, improve doorlock handling by jumalley

client/modules/ped_preview.lua: Refactor airdrop and ped preview integration, improve doorlock handling by jumalley

locales/en.lua: Refactor airdrop and ped preview integration, improve doorlock handling by jumalley

server/modules/airdrop.lua: Refactor airdrop and ped preview integration, improve doorlock handling by jumalley



</details>

<details>
<summary><strong>v1.2.326</strong> – 2025-10-16 22:04</summary>

## Changelog for v1.2.326

client/functions.lua: Improve handling of non-networked entities in admin tools by jumalley

client/modules/adminduty.lua: Improve handling of non-networked entities in admin tools by jumalley

client/modules/airdrop.lua: Improve handling of non-networked entities in admin tools by jumalley

client/modules/devtools.lua: Improve handling of non-networked entities in admin tools by jumalley

client/modules/doorlock_handlers.lua: Improve handling of non-networked entities in admin tools by jumalley

client/modules/settings/preferences.lua: Improve handling of non-networked entities in admin tools by jumalley

locales/en.lua: Improve handling of non-networked entities in admin tools by jumalley

locales/fr.lua: Improve handling of non-networked entities in admin tools by jumalley

server/modules/callbacks.lua: Improve handling of non-networked entities in admin tools by jumalley



</details>

<details>
<summary><strong>v1.2.327</strong> – 2025-10-16 22:27</summary>

## Changelog for v1.2.327

client/modules/airdrop.lua: Enhance crew member info and rcore integration feedback by jumalley

client/modules/crew.lua: Enhance crew member info and rcore integration feedback by jumalley

client/modules/doorlock_handlers.lua: Enhance crew member info and rcore integration feedback by jumalley

client/modules/rcore_integration.lua: Enhance crew member info and rcore integration feedback by jumalley

locales/en.lua: Enhance crew member info and rcore integration feedback by jumalley

locales/fr.lua: Enhance crew member info and rcore integration feedback by jumalley

server/custom/crew/hrs_base_building.lua: Enhance crew member info and rcore integration feedback by jumalley



</details>

<details>
<summary><strong>v1.2.328</strong> – 2025-10-21 20:29</summary>

## Changelog for v1.2.328

TESTING_CHECKLIST.md: Add HRS Crew integration and improve inventory blocking by jumalley

client/custom/crew/hrs_crew.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/custom/inventory/core.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/custom/inventory/ox.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/custom/inventory/qs.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/functions.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/adminduty.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/crew.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/main.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/modes/modes.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/modes/spectate.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/onlineplayers.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/ped_preview.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/rcore_integration.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/settings/preferences.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/show.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/showdata/crew.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/showdata/houses.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/showdata/inventory.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/modules/showdata/main.lua: Add HRS Crew integration and improve inventory blocking by jumalley

client/utils.lua: Add HRS Crew integration and improve inventory blocking by jumalley

config/cfg/server.cfg.example: Add HRS Crew integration and improve inventory blocking by jumalley

config/config.lua: Add HRS Crew integration and improve inventory blocking by jumalley

config/detect.lua: Add HRS Crew integration and improve inventory blocking by jumalley

config/perms.lua: Add HRS Crew integration and improve inventory blocking by jumalley

config/webhooks.lua: Add HRS Crew integration and improve inventory blocking by jumalley

locales/en.lua: Add HRS Crew integration and improve inventory blocking by jumalley

locales/fr.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/custom/crew/fallback.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/custom/crew/hrs_base_building.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/custom/framework/esx.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/custom/framework/qb.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/custom/inventory/core.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/custom/inventory/ox.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/custom/inventory/qs.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/events.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/functions.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/modules/callbacks.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/modules/commands.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/modules/inventory.lua: Add HRS Crew integration and improve inventory blocking by jumalley

server/startup_manager.lua: Add HRS Crew integration and improve inventory blocking by jumalley



</details>

<details>
<summary><strong>v1.2.329</strong> – 2025-10-22 18:10</summary>

## Changelog for v1.2.329

client/custom/crew/hrs_crew.lua: Integrate HRS crew management with admin menu by jumalley

client/modules/onlineplayers.lua: Integrate HRS crew management with admin menu by jumalley

locales/en.lua: Integrate HRS crew management with admin menu by jumalley

locales/fr.lua: Integrate HRS crew management with admin menu by jumalley

server/custom/crew/hrs_base_building.lua: Integrate HRS crew management with admin menu by jumalley



</details>

<details>
<summary><strong>v1.2.330</strong> – 2025-10-22 19:40</summary>

## Changelog for v1.2.330

client/modules/main.lua: Remove HRS Crew integration and fix weapon key logging by jumalley

server/modules/callbacks.lua: Remove HRS Crew integration and fix weapon key logging by jumalley



</details>

<details>
<summary><strong>v1.2.331</strong> – 2025-10-22 20:20</summary>

## Changelog for v1.2.331

client/custom/crew/hrs_crew.lua: Enhance HRS Base Building admin integration by jumalley

config/config.lua: Enhance HRS Base Building admin integration by jumalley

config/hrs_airdrop.lua: Enhance HRS Base Building admin integration by jumalley

locales/en.lua: Enhance HRS Base Building admin integration by jumalley

locales/fr.lua: Enhance HRS Base Building admin integration by jumalley

server/custom/crew/hrs_base_building.lua: Enhance HRS Base Building admin integration by jumalley

server/custom/report/rcore_report.lua: Enhance HRS Base Building admin integration by jumalley

server/modules/airdrop.lua: Enhance HRS Base Building admin integration by jumalley



</details>

<details>
<summary><strong>v1.2.332</strong> – 2025-10-22 22:19</summary>

## Changelog for v1.2.332

client/custom/crew/hrs_crew.lua: Refactor and expand HRS crew management features by jumalley

client/modules/onlineplayers.lua: Refactor and expand HRS crew management features by jumalley

locales/en.lua: Refactor and expand HRS crew management features by jumalley

locales/fr.lua: Refactor and expand HRS crew management features by jumalley

server/custom/report/rcore_report.lua: Refactor and expand HRS crew management features by jumalley

server/modules/callbacks.lua: Refactor and expand HRS crew management features by jumalley



</details>

<details>
<summary><strong>v1.2.333</strong> – 2025-10-22 22:32</summary>

## Changelog for v1.2.333

client/modules/showdata/crew.lua: Refactor crew menu navigation and remove back buttons by jumalley



</details>

<details>
<summary><strong>v1.2.334</strong> – 2025-10-23 19:49</summary>

## Changelog for v1.2.334

client/custom/inventory/ox.lua: Enhance admin entity debug and inventory controls by jumalley

client/modules/adminduty.lua: Enhance admin entity debug and inventory controls by jumalley

client/modules/doorlock_handlers.lua: Enhance admin entity debug and inventory controls by jumalley

client/modules/ped_preview.lua: Enhance admin entity debug and inventory controls by jumalley

locales/en.lua: Enhance admin entity debug and inventory controls by jumalley

locales/fr.lua: Enhance admin entity debug and inventory controls by jumalley

server/custom/inventory/ox.lua: Enhance admin entity debug and inventory controls by jumalley



</details>

<details>
<summary><strong>v1.2.335</strong> – 2025-10-23 20:48</summary>

## Changelog for v1.2.335

client/custom/crew/hrs_crew.lua: Enhance HRS prop detection and activation handling by jumalley

client/modules/adminduty.lua: Enhance HRS prop detection and activation handling by jumalley

server/custom/crew/hrs_base_building.lua: Enhance HRS prop detection and activation handling by jumalley



</details>

<details>
<summary><strong>v1.2.336</strong> – 2025-10-24 20:49</summary>

## Changelog for v1.2.336

client/modules/adminduty.lua: Add granular permission checks to admin features by jumalley

client/modules/ped_preview.lua: Add granular permission checks to admin features by jumalley

client/modules/showdata/inventory.lua: Add granular permission checks to admin features by jumalley

config/perms.lua: Add granular permission checks to admin features by jumalley

locales/en.lua: Add granular permission checks to admin features by jumalley

locales/fr.lua: Add granular permission checks to admin features by jumalley

server/modules/commands.lua: Add granular permission checks to admin features by jumalley



</details>

<details>
<summary><strong>v1.2.337</strong> – 2025-10-24 22:08</summary>

## Changelog for v1.2.337

locales/fr.lua: Update admin menu translations and simplify Halloween troll logic by jumalley

server/modules/callbacks.lua: Update admin menu translations and simplify Halloween troll logic by jumalley



</details>

<details>
<summary><strong>v1.2.338</strong> – 2025-10-24 22:43</summary>

## Changelog for v1.2.338

client/modules/doorlock_handlers.lua: Refactor doorlock handlers to use door IDs only by jumalley

server/custom/doorlock/ox_doorlock.lua: Refactor doorlock handlers to use door IDs only by jumalley



</details>

<details>
<summary><strong>v1.2.339</strong> – 2025-10-24 22:58</summary>

## Changelog for v1.2.339

server/custom/crew/hrs_base_building.lua: Add debug logs and fix AUTO_INCREMENT migrations by jumalley

server/database.lua: Add debug logs and fix AUTO_INCREMENT migrations by jumalley

sql/adminmenu.sql: Add debug logs and fix AUTO_INCREMENT migrations by jumalley



</details>

<details>
<summary><strong>v1.2.340</strong> – 2025-10-24 23:10</summary>

## Changelog for v1.2.340

config/cfg/adminmenu_main_perms.cfg: Add detailed admin permissions and permission checks by jumalley

server/modules/callbacks.lua: Add detailed admin permissions and permission checks by jumalley



</details>

<details>
<summary><strong>v1.2.341</strong> – 2025-10-25 14:09</summary>

## Changelog for v1.2.341

server/database.lua: Improve AUTO_INCREMENT migration for id columns by jumalley



</details>

<details>
<summary><strong>v1.2.342</strong> – 2025-10-25 14:43</summary>

## Changelog for v1.2.342

server/database.lua: Add flag to control AUTO_INCREMENT migration by jumalley



</details>

<details>
<summary><strong>v1.2.343</strong> – 2025-10-25 15:39</summary>

## Changelog for v1.2.343

config/config.lua: Improve crew integration and database migrations by jumalley

config/perms.lua: Improve crew integration and database migrations by jumalley

server/custom/crew/hrs_base_building.lua: Improve crew integration and database migrations by jumalley

server/database.lua: Improve crew integration and database migrations by jumalley



</details>

<details>
<summary><strong>v1.2.344</strong> – 2025-10-25 15:59</summary>

## Changelog for v1.2.344

client/modules/doorlock_handlers.lua: Refactor doorlock menu and add French translations by jumalley

locales/fr.lua: Refactor doorlock menu and add French translations by jumalley



</details>

<details>
<summary><strong>v1.2.345</strong> – 2025-10-27 18:38</summary>

## Changelog for v1.2.345

client/dataview.lua: Add entity gizmo and stinky troll features by jumalley

client/modules/object_gizmo.lua: Add entity gizmo and stinky troll features by jumalley

client/modules/onlineplayers.lua: Add entity gizmo and stinky troll features by jumalley

client/modules/showdata/troll.lua: Add entity gizmo and stinky troll features by jumalley

client/modules/stinky_troll.lua: Add entity gizmo and stinky troll features by jumalley

config/perms.lua: Add entity gizmo and stinky troll features by jumalley

locales/en.lua: Add entity gizmo and stinky troll features by jumalley

locales/fr.lua: Add entity gizmo and stinky troll features by jumalley

server/modules/callbacks.lua: Add entity gizmo and stinky troll features by jumalley

server/modules/commands.lua: Add entity gizmo and stinky troll features by jumalley

server/modules/dragon.lua: Add entity gizmo and stinky troll features by jumalley

server/modules/object_gizmo.lua: Add entity gizmo and stinky troll features by jumalley

server/modules/stinky_troll.lua: Add entity gizmo and stinky troll features by jumalley



</details>

<details>
<summary><strong>v1.2.346</strong> – 2025-10-27 21:15</summary>

## Changelog for v1.2.346

client/modules/object_gizmo.lua: Add staff inventory system and entity gizmo config by jumalley

client/modules/staff_inventory.lua: Add staff inventory system and entity gizmo config by jumalley

config/config.lua: Add staff inventory system and entity gizmo config by jumalley

locales/en.lua: Add staff inventory system and entity gizmo config by jumalley

locales/fr.lua: Add staff inventory system and entity gizmo config by jumalley

server/database.lua: Add staff inventory system and entity gizmo config by jumalley

server/modules/commands.lua: Add staff inventory system and entity gizmo config by jumalley

server/modules/object_gizmo.lua: Add staff inventory system and entity gizmo config by jumalley

server/modules/staff_inventory.lua: Add staff inventory system and entity gizmo config by jumalley



</details>

<details>
<summary><strong>v1.2.347</strong> – 2025-10-28 21:32</summary>

## Changelog for v1.2.347

config/config.lua: Update database schema and inventory logging settings by jumalley

server/database.lua: Update database schema and inventory logging settings by jumalley



</details>

<details>
<summary><strong>v1.2.348</strong> – 2025-10-28 21:48</summary>

## Changelog for v1.2.348

server/custom/crew/hrs_base_building.lua: Improve door lock state handling and cleanup events by jumalley

server/custom/doorlock/ox_doorlock.lua: Improve door lock state handling and cleanup events by jumalley

server/events.lua: Improve door lock state handling and cleanup events by jumalley



</details>

<details>
<summary><strong>v1.2.349</strong> – 2025-10-28 22:03</summary>

## Changelog for v1.2.349

config/perms.lua: Remove dragon transformation system by jumalley

locales/en.lua: Remove dragon transformation system by jumalley

locales/fr.lua: Remove dragon transformation system by jumalley

server/events.lua: Remove dragon transformation system by jumalley

server/modules/callbacks.lua: Remove dragon transformation system by jumalley

server/modules/dragon.lua: Remove dragon transformation system by jumalley



</details>

<details>
<summary><strong>v1.2.350</strong> – 2025-10-30 16:56</summary>

## Changelog for v1.2.350

server/custom/crew/hrs_base_building.lua: Remove crew exports and add fallback GetPlayerCrew by jumalley

server/functions.lua: Remove crew exports and add fallback GetPlayerCrew by jumalley



</details>

<details>
<summary><strong>v1.2.351</strong> – 2025-10-30 17:17</summary>

## Changelog for v1.2.351

server/functions.lua: Remove fallback GetPlayerCrew function by jumalley



</details>

<details>
<summary><strong>v1.2.352</strong> – 2025-10-30 17:42</summary>

## Changelog for v1.2.352

client/modules/showdata/crew.lua: Refactor crew management navigation and parameters by jumalley



</details>

<details>
<summary><strong>v1.2.353</strong> – 2025-10-30 19:07</summary>

## Changelog for v1.2.353

client/modules/doorlock_handlers.lua: Remove debug prints and legacy commands for menu-only access by jumalley

client/modules/object_gizmo.lua: Remove debug prints and legacy commands for menu-only access by jumalley

client/modules/onlineplayers.lua: Remove debug prints and legacy commands for menu-only access by jumalley

client/modules/stinky_troll.lua: Remove debug prints and legacy commands for menu-only access by jumalley

server/custom/doorlock/ox_doorlock.lua: Remove debug prints and legacy commands for menu-only access by jumalley

server/modules/commands.lua: Remove debug prints and legacy commands for menu-only access by jumalley

server/modules/object_gizmo.lua: Remove debug prints and legacy commands for menu-only access by jumalley

server/modules/stinky_troll.lua: Remove debug prints and legacy commands for menu-only access by jumalley



</details>

<details>
<summary><strong>v1.2.354</strong> – 2025-10-30 21:43</summary>

## Changelog for v1.2.354

client/modules/doorlock_handlers.lua: Enhance admin menu UI and permissions display by jumalley

client/modules/ped_preview.lua: Enhance admin menu UI and permissions display by jumalley

client/modules/showdata/appearance.lua: Enhance admin menu UI and permissions display by jumalley

client/modules/showdata/crew.lua: Enhance admin menu UI and permissions display by jumalley

client/modules/showdata/inventory.lua: Enhance admin menu UI and permissions display by jumalley

client/modules/showdata/permissions.lua: Enhance admin menu UI and permissions display by jumalley

config/options.lua: Enhance admin menu UI and permissions display by jumalley

locales/en.lua: Enhance admin menu UI and permissions display by jumalley

locales/fr.lua: Enhance admin menu UI and permissions display by jumalley

server/modules/inventory.lua: Enhance admin menu UI and permissions display by jumalley



</details>

<details>
<summary><strong>v1.2.355</strong> – 2025-10-31 00:04</summary>

## Changelog for v1.2.355

client/modules/doorlock_handlers.lua: Replace print statements with DebugPrint for logging by jumalley

client/modules/ped_preview.lua: Replace print statements with DebugPrint for logging by jumalley

client/modules/showdata/appearance.lua: Replace print statements with DebugPrint for logging by jumalley

client/modules/showdata/crew.lua: Replace print statements with DebugPrint for logging by jumalley

config/perms.lua: Replace print statements with DebugPrint for logging by jumalley

locales/en.lua: Replace print statements with DebugPrint for logging by jumalley

locales/fr.lua: Replace print statements with DebugPrint for logging by jumalley

server/modules/commands.lua: Replace print statements with DebugPrint for logging by jumalley

server/modules/inventory.lua: Replace print statements with DebugPrint for logging by jumalley

server/utils.lua: Replace print statements with DebugPrint for logging by jumalley



</details>

<details>
<summary><strong>v1.2.356</strong> – 2025-10-31 13:28</summary>

## Changelog for v1.2.356

client/modules/doorlock_handlers.lua: Refactor crew management and doorlock handlers by jumalley

client/modules/showdata/crew.lua: Refactor crew management and doorlock handlers by jumalley



</details>

<details>
<summary><strong>v1.2.357</strong> – 2025-10-31 13:58</summary>

## Changelog for v1.2.357

client/modules/adminduty.lua: Update door controls labels and add crew management FR locale by jumalley

client/modules/doorlock_handlers.lua: Update door controls labels and add crew management FR locale by jumalley

locales/en.lua: Update door controls labels and add crew management FR locale by jumalley

locales/fr.lua: Update door controls labels and add crew management FR locale by jumalley



</details>

<details>
<summary><strong>v1.2.358</strong> – 2025-10-31 15:07</summary>

## Changelog for v1.2.358

client/modules/adminduty.lua: Add HRS base building integration and crew member checks by jumalley

client/modules/showdata/crew.lua: Add HRS base building integration and crew member checks by jumalley

locales/en.lua: Add HRS base building integration and crew member checks by jumalley

locales/fr.lua: Add HRS base building integration and crew member checks by jumalley



</details>

<details>
<summary><strong>v1.2.359</strong> – 2025-10-31 16:01</summary>

## Changelog for v1.2.359

client/modules/showdata/crew.lua: Refactor crew management UI and enhance debug logging by jumalley

locales/en.lua: Refactor crew management UI and enhance debug logging by jumalley

locales/fr.lua: Refactor crew management UI and enhance debug logging by jumalley



</details>

<details>
<summary><strong>v1.2.360</strong> – 2025-10-31 16:23</summary>

## Changelog for v1.2.360

client/modules/adminduty.lua: Refactor HRS prop admin menu and enhance crew info by jumalley

locales/en.lua: Refactor HRS prop admin menu and enhance crew info by jumalley

locales/fr.lua: Refactor HRS prop admin menu and enhance crew info by jumalley

server/custom/crew/hrs_base_building.lua: Refactor HRS prop admin menu and enhance crew info by jumalley



</details>

<details>
<summary><strong>v1.2.361</strong> – 2025-10-31 16:46</summary>

## Changelog for v1.2.361

client/modules/adminduty.lua: Enhance HRS prop submenu permission checks by jumalley

locales/en.lua: Enhance HRS prop submenu permission checks by jumalley

locales/fr.lua: Enhance HRS prop submenu permission checks by jumalley

server/custom/crew/hrs_base_building.lua: Enhance HRS prop submenu permission checks by jumalley



</details>

<details>
<summary><strong>v1.2.362</strong> – 2025-10-31 17:51</summary>

## Changelog for v1.2.362

client/custom/inventory/admin_duty_stash.lua: Add admin duty stash and ox inventory integration by jumalley

client/custom/inventory/ox_inventory_integration.lua: Add admin duty stash and ox inventory integration by jumalley

client/modules/adminduty.lua: Add admin duty stash and ox inventory integration by jumalley

locales/en.lua: Add admin duty stash and ox inventory integration by jumalley

locales/fr.lua: Add admin duty stash and ox inventory integration by jumalley

server/custom/crew/hrs_base_building.lua: Add admin duty stash and ox inventory integration by jumalley

server/custom/inventory/ox_inventory_hooks.lua: Add admin duty stash and ox inventory integration by jumalley



</details>

<details>
<summary><strong>v1.2.363</strong> – 2025-10-31 18:28</summary>

## Changelog for v1.2.363

client/modules/adminduty.lua: Enhance admin duty and HRS prop management features by jumalley

client/modules/settings/preferences.lua: Enhance admin duty and HRS prop management features by jumalley

client/modules/staff_inventory.lua: Enhance admin duty and HRS prop management features by jumalley

config/perms.lua: Enhance admin duty and HRS prop management features by jumalley

locales/en.lua: Enhance admin duty and HRS prop management features by jumalley

locales/fr.lua: Enhance admin duty and HRS prop management features by jumalley

server/custom/crew/hrs_base_building.lua: Enhance admin duty and HRS prop management features by jumalley

server/modules/object_gizmo.lua: Enhance admin duty and HRS prop management features by jumalley

server/modules/staff_inventory.lua: Enhance admin duty and HRS prop management features by jumalley



</details>

<details>
<summary><strong>v1.2.364</strong> – 2025-11-01 01:25</summary>

## Changelog for v1.2.364

client/modules/adminduty.lua: Improve HRS prop detection and update permissions by jumalley

client/modules/showdata/crew.lua: Improve HRS prop detection and update permissions by jumalley

config/config.lua: Improve HRS prop detection and update permissions by jumalley

config/perms.lua: Improve HRS prop detection and update permissions by jumalley



</details>

<details>
<summary><strong>v1.2.365</strong> – 2025-11-04 20:20</summary>

## Changelog for v1.2.365

client/modules/showdata/crew.lua: Improve crew member error handling and add debug tools by jumalley

debug_crew.lua: Improve crew member error handling and add debug tools by jumalley

debug_crew_client.lua: Improve crew member error handling and add debug tools by jumalley

server/custom/crew/hrs_base_building.lua: Improve crew member error handling and add debug tools by jumalley



</details>

<details>
<summary><strong>v1.2.366</strong> – 2025-11-04 20:50</summary>

## Changelog for v1.2.366

debug_crew.lua: Remove debug crew scripts and references by jumalley

debug_crew_client.lua: Remove debug crew scripts and references by jumalley



</details>

<details>
<summary><strong>v1.2.367</strong> – 2025-11-04 21:36</summary>

## Changelog for v1.2.367

server/database.lua: Add staff inventory and crash recovery database tables by jumalley

server/modules/staff_inventory.lua: Add staff inventory and crash recovery database tables by jumalley

sql/adminmenu.sql: Add staff inventory and crash recovery database tables by jumalley



</details>

<details>
<summary><strong>v1.2.368</strong> – 2025-11-05 20:08</summary>

## Changelog for v1.2.368

server/custom/crew/hrs_base_building.lua: Add functions to get crew name and members by identifier by jumalley



</details>

<details>
<summary><strong>v1.2.369</strong> – 2025-11-05 20:24</summary>

## Changelog for v1.2.369

client/modules/showdata/crew.lua: Add new crew member lookup by label and UI option by jumalley

server/custom/crew/fallback.lua: Add new crew member lookup by label and UI option by jumalley



</details>

<details>
<summary><strong>v1.2.370</strong> – 2025-11-05 21:33</summary>

## Changelog for v1.2.370

client/modules/adminduty.lua: Refactor adminduty module into submodules by jumalley

client/modules/adminduty/appearance.lua: Refactor adminduty module into submodules by jumalley

client/modules/adminduty/core.lua: Refactor adminduty module into submodules by jumalley

client/modules/adminduty/entity_debug.lua: Refactor adminduty module into submodules by jumalley

client/modules/adminduty/hrs_integration.lua: Refactor adminduty module into submodules by jumalley

client/modules/adminduty/main.lua: Refactor adminduty module into submodules by jumalley

client/modules/adminduty/pistol.lua: Refactor adminduty module into submodules by jumalley

client/modules/adminduty/preferences.lua: Refactor adminduty module into submodules by jumalley

client/modules/integrations/airdrop.lua: Refactor adminduty module into submodules by jumalley

client/modules/integrations/crew.lua: Refactor adminduty module into submodules by jumalley

client/modules/integrations/doorlock_handlers.lua: Refactor adminduty module into submodules by jumalley

client/modules/integrations/rcore_drunk.lua: Refactor adminduty module into submodules by jumalley

client/modules/integrations/rcore_integration.lua: Refactor adminduty module into submodules by jumalley

client/modules/miscs/bones.lua: Refactor adminduty module into submodules by jumalley

client/modules/onlineplayers.lua: Refactor adminduty module into submodules by jumalley

server/modules/callbacks.lua: Refactor adminduty module into submodules by jumalley



</details>

<details>
<summary><strong>v1.2.371</strong> – 2025-11-08 11:47</summary>

## Changelog for v1.2.371

client/custom/crew/hrs_crew.lua: Integrate HRS Base Building with admin menu by jumalley

client/modules/adminduty/pistol.lua: Integrate HRS Base Building with admin menu by jumalley

server/custom/crew/hrs_crew.lua: Integrate HRS Base Building with admin menu by jumalley



</details>

<details>
<summary><strong>v1.2.372</strong> – 2025-11-18 20:03</summary>

## Changelog for v1.2.372

client/custom/inventory/admin_duty_stash.lua: Refactor admin and staff duty exports and stash logic by jumalley

client/custom/inventory/ox_inventory_integration.lua: Refactor admin and staff duty exports and stash logic by jumalley

client/modules/adminduty/hrs_integration.lua: Refactor admin and staff duty exports and stash logic by jumalley

client/modules/adminduty/main.lua: Refactor admin and staff duty exports and stash logic by jumalley

client/modules/staff_inventory.lua: Refactor admin and staff duty exports and stash logic by jumalley

client/modules/stinky_troll.lua: Refactor admin and staff duty exports and stash logic by jumalley

client/modules/uniqueid.lua: Refactor admin and staff duty exports and stash logic by jumalley

client/modules/vehiclemodifications.lua: Refactor admin and staff duty exports and stash logic by jumalley

server/modules/staff_inventory.lua: Refactor admin and staff duty exports and stash logic by jumalley



</details>

<details>
<summary><strong>v1.2.373</strong> – 2025-11-18 20:13</summary>

## Changelog for v1.2.373

client/modules/adminduty/core.lua: Remove redundant export for isOnAdminDuty function by jumalley



</details>

<details>
<summary><strong>v1.2.374</strong> – 2025-11-18 20:22</summary>

## Changelog for v1.2.374

client/custom/inventory/admin_duty_stash.lua: Refactor admin duty and crew modules for clarity by jumalley

client/modules/adminduty/main.lua: Refactor admin duty and crew modules for clarity by jumalley

client/modules/settings/modules.lua: Refactor admin duty and crew modules for clarity by jumalley

client/modules/showdata/crew.lua: Refactor admin duty and crew modules for clarity by jumalley



</details>

<details>
<summary><strong>v1.2.375</strong> – 2025-11-18 21:54</summary>

## Changelog for v1.2.375

client/modules/showdata/crew.lua: Add resource state checks for crew system integration by jumalley

config/config.lua: Add resource state checks for crew system integration by jumalley

server/custom/crew/hrs_base_building.lua: Add resource state checks for crew system integration by jumalley

server/functions.lua: Add resource state checks for crew system integration by jumalley



</details>

<details>
<summary><strong>v1.2.376</strong> – 2026-10-11 19:19</summary>

## Changelog for v1.2.376

.dockerignore: Make the demo deploy on Railway with zero configuration by claude

demo/Dockerfile: Make the demo deploy on Railway with zero configuration by claude

demo/package.json: Add interactive demo website and rewrite README by claude

demo/public/assets/css/style.css: Add interactive demo website and rewrite README by claude

demo/public/assets/js/app.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/config.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/docs.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/fr.generated.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/fr.manual.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/i18n.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/menus-core.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/menus-player.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/menus-settings.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/mock.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/oxlib.js: Add interactive demo website and rewrite README by claude

demo/public/assets/js/site-data.js: Add interactive demo website and rewrite README by claude

demo/public/assets/media/favicon.svg: Add interactive demo website and rewrite README by claude

demo/public/index.html: Add interactive demo website and rewrite README by claude

demo/server.js: Add interactive demo website and rewrite README by claude

demo/tools/build_i18n.py: Add interactive demo website and rewrite README by claude

railway.json: Make the demo deploy on Railway with zero configuration by claude



</details>

<details>
<summary><strong>v1.2.377</strong> – 2026-10-11 20:37</summary>

## Changelog for v1.2.377

demo/public/assets/css/style.css: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/assets/js/app.js: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/assets/js/docs.js: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/assets/js/i18n.js: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/assets/js/menus-core.js: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/assets/js/menus-player.js: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/assets/js/menus-settings.js: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/assets/js/site-data.js: Redesign demo site: separate pages, transitions, new scene, no beta by claude

demo/public/index.html: Redesign demo site: separate pages, transitions, new scene, no beta by claude



</details>

<details>
<summary><strong>v1.2.378</strong> – 2026-10-12 07:24</summary>

## Changelog for v1.2.378

.dockerignore: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

.gitignore: Demo: harden the site against copying/reverse engineering, new header by claude

demo/Dockerfile: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/assets/css/style.css: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/assets/js/app.js: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/assets/js/config.js: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/assets/js/console-art.js: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/assets/js/docs.js: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/assets/js/guides.js: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/assets/js/i18n.js: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/assets/js/media.js: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/js/menus-core.js: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/assets/js/oxlib.js: Demo: fix squashed menu options, add videos page and per-feature media by claude

demo/public/assets/js/site-data.js: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/assets/media/features/.gitkeep: Demo: fix squashed menu options, add videos page and per-feature media by claude

demo/public/assets/media/features/aduty-effects.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/aduty-settings.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/invisible.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/locations-manage.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/locations-teleport.mp4: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/online-players.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/p-appearance.webp: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/p-health.webp: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/p-misc.webp: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/p-money.webp: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/p-vehicles.webp: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/p-voice.webp: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/permissions-add.mp4: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/permissions-edit.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/permissions-preview.mp4: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/assets/media/features/player-outfits.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/player-vehicle.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/spawncar.mp4: Demo: attach GitBook GIFs and playlist videos to features by jumalley

demo/public/assets/media/features/staff-options.webp: Demo: every GitBook/YouTube example per feature, keyed cut-outs, new transition by jumalley

demo/public/index.html: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/source/config/cfg/server.cfg.example: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/config.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/detect.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/garages.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/hrs_airdrop.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/indexes.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/options.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/peds.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/perms.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/weapons.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/config/webhooks.lua: Demo: harden the site against copying/reverse engineering, new header by claude

demo/public/source/locales/en.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/locales/fr.lua: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/public/source/manifest.json: Demo: harden the site against copying/reverse engineering, new header by claude

demo/server.js: Demo: harden the site against copying/reverse engineering, new header by claude

demo/tools/build-dist.js: Demo: harden the site against copying/reverse engineering, new header by claude

demo/tools/build-gitbook.js: Demo: console page, tutorials, open-code viewer and performance highlights by claude

demo/tools/sync_source.py: Demo: harden the site against copying/reverse engineering, new header by claude

gitbook/en/.gitbook.yaml: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/.gitbook/assets/p-appearance.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/.gitbook/assets/p-health.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/.gitbook/assets/p-misc.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/.gitbook/assets/p-money.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/.gitbook/assets/p-vehicles.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/.gitbook/assets/p-voice.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/.gitbook/assets/staff-options.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/SUMMARY.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/features/admin-duty-staff-modes.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/features/developer-tools.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/features/in-game-settings.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/features/inventory-kits.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/features/options-catalog.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/features/player-list-search.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/features/player-management.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/features/sanctions-moderation.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/features/vehicles.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/getting-started/cfx-asset-protection-guide.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/getting-started/installation.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/guides/add-option.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/convars.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/gizmo.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/logs.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/noclip.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/perms-ingame.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/pistol.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/staff-inv.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/staff-look.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/txadmin.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/guides/uid.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/reference/commands-and-keybinds.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/reference/compatibility.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/reference/configuration/config.lua.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/reference/console.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/en/reference/faq.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/reference/permissions.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/en/videos.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook.yaml: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook/assets/p-appearance.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook/assets/p-health.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook/assets/p-misc.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook/assets/p-money.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook/assets/p-vehicles.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook/assets/p-voice.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/.gitbook/assets/staff-options.webp: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/SUMMARY.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/features/catalogue-d-options.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/features/gestion-d-un-joueur.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/features/inventaire-kits.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/features/liste-recherche-de-joueurs.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/features/outils-developpeur.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/features/parametres-en-jeu.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/features/sanctions-moderation.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/features/service-admin-modes-staff.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/features/vehicules.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/getting-started/cfx-asset-protection-guide.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/getting-started/installation.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/guides/add-option.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/convars.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/gizmo.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/logs.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/noclip.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/perms-ingame.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/pistol.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/staff-inv.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/staff-look.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/txadmin.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/guides/uid.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/reference/commands-and-keybinds.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/reference/compatibility.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/reference/configuration/config.lua.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/reference/console.md: Demo: console page, tutorials, open-code viewer and performance highlights by claude

gitbook/fr/reference/faq.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/reference/permissions.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley

gitbook/fr/videos.md: Docs: generate the GitBook (EN + FR) from the demo site's data by jumalley



</details>

<details>
<summary><strong>v1.2.379</strong> – 2026-10-18 02:52</summary>

## Changelog for v1.2.379

config/perms.lua: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/assets/css/style.css: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/app.js: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/assets/js/config.js: Demo: changelog page, GitHub version, signature footer, lowercase adminmenu brand by claude

demo/public/assets/js/guides.js: Demo: changelog page, GitHub version, signature footer, lowercase adminmenu brand by claude

demo/public/assets/js/i18n.js: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/assets/js/media.js: Demo: the site replaces the GitBook — remove GitBook links by claude

demo/public/assets/js/oxlib.js: Demo: identifiers wrap only at separators, one badge per permission, stacked tables on mobile by claude

demo/public/assets/js/perms-data.js: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/assets/js/site-data.js: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/index.html: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/source/config/perms.lua: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/public/source/manifest.json: Permissions: complete defaults, redesigned page with custom roles and .cfg generator by claude

demo/tools/build_changelog.py: Demo: changelog page, GitHub version, signature footer, lowercase adminmenu brand by claude

demo/tools/build_perms.py: Demo: permissions page shows exactly what each grade can do by claude

docs-archive/gitbook-live/config.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/config_config.lua.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_admin-duty.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_admin-modes.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_keybinds.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_locations.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_online-players.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_permissions.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_player-data.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/features_vehicle-spawning.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/installation.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/installation_cfx-asset-protection-guide.md: Archive the live GitBook pages for the docs audit by jumalley

docs-archive/gitbook-live/readme.md: Archive the live GitBook pages for the docs audit by jumalley

server/events.lua: Security: server-side permission guard on every client-callable entry point by claude

server/modules/callbacks.lua: Security: server-side permission guard on every client-callable entry point by claude

server/modules/settings/cfg.lua: Security (WIP): server guard skeleton, permission editor limited to config/cfg/*.cfg by claude

server/security/guard.lua: Security: server-side permission guard on every client-callable entry point by claude

server/security/policy.lua: Security: server-side permission guard on every client-callable entry point by claude



</details>

<details>
<summary><strong>v1.2.380</strong> – 2026-10-18 03:00</summary>

## Changelog for v1.2.380

client/custom/inventory/codem.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

client/custom/inventory/core.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

client/custom/inventory/origen.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

client/custom/inventory/qb.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

client/custom/inventory/tgiann.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

config/detect.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/assets/css/style.css: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/app.js: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/assets/js/i18n.js: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/assets/js/integrations.js: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/assets/js/menus-settings.js: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/assets/js/site-data.js: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/index.html: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/source/config/detect.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

demo/public/source/manifest.json: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

server/custom/inventory/codem.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

server/custom/inventory/core.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

server/custom/inventory/origen.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

server/custom/inventory/tgiann.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

server/events.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude

server/modules/callbacks.lua: Compatibility: fivestats.io popularity, custom integration guide, working bridges by claude



</details>

<details>
<summary><strong>v1.2.381</strong> – 2026-10-18 03:23</summary>

## Changelog for v1.2.381

client/custom/framework/qb.lua: Fix features found broken by the audit by claude

client/custom/inventory/admin_duty_stash.lua: Fix features found broken by the audit by claude

client/functions.lua: Fix show names/blips on duty and sanction history; align feature docs by claude

client/modules/adminduty/core.lua: Fix features found broken by the audit by claude

client/modules/build.lua: Fix features found broken by the audit by claude

client/modules/modes/modes.lua: Fix features found broken by the audit by claude

client/modules/onlineplayers.lua: Fix features found broken by the audit by claude

client/modules/show.lua: Fix show names/blips on duty and sanction history; align feature docs by claude

client/modules/showdata/health.lua: Fix features found broken by the audit by claude

client/modules/showdata/main.lua: Fix features found broken by the audit by claude

config/options.lua: Fix features found broken by the audit by claude

demo/public/assets/css/style.css: Site: integrate the features category bar as a rounded glass panel by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Fix show names/blips on duty and sanction history; align feature docs by claude

demo/public/assets/js/guides.js: Docs: install steps, FAQ, guides, console and logs aligned with the code; GitBook content migrated by claude

demo/public/assets/js/i18n.js: Docs: install steps, FAQ, guides, console and logs aligned with the code; GitBook content migrated by claude

demo/public/assets/js/menus-player.js: Fix show names/blips on duty and sanction history; align feature docs by claude

demo/public/assets/js/menus-settings.js: Fix show names/blips on duty and sanction history; align feature docs by claude

demo/public/assets/js/site-data.js: Docs: install steps, FAQ, guides, console and logs aligned with the code; GitBook content migrated by claude

demo/public/index.html: Docs: install steps, FAQ, guides, console and logs aligned with the code; GitBook content migrated by claude

demo/public/source/config/options.lua: Fix features found broken by the audit by claude

demo/public/source/locales/en.lua: Fix features found broken by the audit by claude

demo/public/source/locales/fr.lua: Fix features found broken by the audit by claude

demo/public/source/manifest.json: Fix features found broken by the audit by claude

locales/en.lua: Fix features found broken by the audit by claude

locales/fr.lua: Fix features found broken by the audit by claude

server/custom/crew/hrs_base_building.lua: Fix features found broken by the audit by claude

server/custom/crew/hrs_crew.lua: Fix features found broken by the audit by claude

server/custom/framework/qb.lua: Fix features found broken by the audit by claude

server/functions.lua: Fix features found broken by the audit by claude

server/modules/callbacks.lua: Fix features found broken by the audit by claude

server/modules/commands.lua: Fix features found broken by the audit by claude

server/modules/sanctions.lua: Fix show names/blips on duty and sanction history; align feature docs by claude

server/modules/staff_inventory.lua: Fix features found broken by the audit by claude



</details>

<details>
<summary><strong>v1.2.382</strong> – 2026-10-19 06:25</summary>

## Changelog for v1.2.382

client/custom/ambulance/wasabi_ambulance.lua: Licenses & ID cards, screencapture support, hunger/thirst fixed on ESX/QBCore/Qbox by claude

client/custom/appearance/esx_skin.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/appearance/fivem-appearance.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/appearance/illenium-appearance.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/appearance/native_fallback.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/appearance/qb-clothing.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/appearance/rcore_clothing.lua: Re-verified integrations against vendor docs by claude

client/custom/dispatch/lb-tablet.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/dispatch/ps-dispatch.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/doorlock/ox_doorlock.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/doorlock/qb-doorlock.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/emotemenu/dpemotes.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/emotemenu/rpemotes-reborn.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/emotemenu/rpemotes.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/emotemenu/scully_emotemenu.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/framework/esx.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/framework/qb.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/fuel/BigDaddy-Fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/LegacyFuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/Renewed-Fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/cdn-fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/esx-sna-fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/hrs_fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/lc_fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/lj-fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/native.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/okokGasStation.lua: Re-verified integrations against vendor docs by claude

client/custom/fuel/ox_fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/ps-fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/qb-fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/fuel/qs-fuelstations.lua: Re-verified integrations against vendor docs by claude

client/custom/fuel/ti_fuel.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/garage/jg-advancedgarages.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/garage/qs-advancedgarages.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/custom/inventory/ak47.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

client/custom/inventory/codem.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/inventory/common.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

client/custom/inventory/core.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/inventory/jaksam.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

client/custom/inventory/origen.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/inventory/ox.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/inventory/ox_inventory_integration.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/inventory/qb.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

client/custom/inventory/qs.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/custom/inventory/tgiann.lua: Prison scripts (xt-prison, qb-prison, qbx_prison, esx_jail), jg-vehiclemileage, jg-mechanic / qb-mechanicjob servicing; built-in jail save fix by claude

client/custom/notify/esx_notify.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/notify/lation_ui.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/notify/mythic_notify.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/notify/okokNotify.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/notify/ox_lib.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/notify/pNotify.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/custom/phone/qs-smartphone.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/custom/screenshot/screenshot.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/custom/target/ox_target.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/target/qb-target.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/textui/cd_drawtextui.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/textui/jg-textui.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/textui/okokTextUI.lua: Re-verified integrations against vendor docs by claude

client/custom/textui/qb-core.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/vehiclekeys/MrNewbVehicleKeys.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/Renewed-Vehiclekeys.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/cd_garage.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/default.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/mono_carkeys.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/okokGarage.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/qb-vehiclekeys.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/qbx_vehiclekeys.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/qs-vehiclekeys.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/custom/vehiclekeys/t1ger_keys.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/ti_vehicleKeys.lua: Re-verified integrations against vendor docs by claude

client/custom/vehiclekeys/vehicles_keys.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/vehiclekeys/wasabi_carlock.lua: Licenses & ID cards, screencapture support, hunger/thirst fixed on ESX/QBCore/Qbox by claude

client/custom/vehiclekeys/xd_locksystem.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

client/custom/voice/mumble-voip.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/voice/pma-voice.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/voice/saltychat.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/weather/Renewed-Weathersync.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/weather/cd_easytime.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/weather/qb-weathersync.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/weather/vSync.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/custom/zombies/hrs_zombiesV2.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

client/functions.lua: Prison scripts (xt-prison, qb-prison, qbx_prison, esx_jail), jg-vehiclemileage, jg-mechanic / qb-mechanicjob servicing; built-in jail save fix by claude

client/modules/adminduty/hrs_integration.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

client/modules/adminduty/pistol.lua: Add vehicle trunk / glovebox opening for admins by claude

client/modules/announce.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/callbacks.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/dev/interiors.lua: Dev tools: Zone Creator (PolyZone / ox_lib): create poly/box/circle zones in game with live preview, copy as code, save/list/preview/teleport/rename/delete; jail zones fixed (lib.zones) by claude

client/modules/dev/zones.lua: Dev tools: Zone Creator (PolyZone / ox_lib): create poly/box/circle zones in game with live preview, copy as code, save/list/preview/teleport/rename/delete; jail zones fixed (lib.zones) by claude

client/modules/dispatch.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/integrations/crew.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/integrations/drunk_common.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/integrations/esx_optionalneeds.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/integrations/rcore_drunk.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/jail.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/notify.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/onlineplayers.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/prison.lua: Prison scripts (xt-prison, qb-prison, qbx_prison, esx_jail), jg-vehiclemileage, jg-mechanic / qb-mechanicjob servicing; built-in jail save fix by claude

client/modules/reports.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/modules/settings/server.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/modules/showdata/appearance.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/modules/showdata/health.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/showdata/houses.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/showdata/inventory.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/modules/showdata/licenses.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/modules/showdata/main.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

client/modules/showdata/manage.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/showdata/money.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/showdata/multicharacter.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/modules/showdata/permissions.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/showdata/vehicles.lua: Prison scripts (xt-prison, qb-prison, qbx_prison, esx_jail), jg-vehiclemileage, jg-mechanic / qb-mechanicjob servicing; built-in jail save fix by claude

client/modules/showdata/voice.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

client/modules/showdata/zombie.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

client/modules/society.lua: Integrations round 2 (in progress) by claude

client/modules/vehicle_extras.lua: Prison scripts (xt-prison, qb-prison, qbx_prison, esx_jail), jg-vehiclemileage, jg-mechanic / qb-mechanicjob servicing; built-in jail save fix by claude

client/modules/vehicle_storage.lua: Add vehicle trunk / glovebox opening for admins by claude

client/utils.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

config/cfg/adminmenu_main_perms.cfg: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

config/cfg/server.cfg.example: Remove real identifiers and keys; read them from server.cfg convars by claude

config/detect.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

config/options.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

config/perms.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

config/webhooks.lua: Remove real identifiers and keys; read them from server.cfg convars by claude

demo/public/assets/css/style.css: Site: per-category integration guides for all 32 categories, grouped tabs, detected list and counts updated by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/app.js: Site: fivestats.io top 100 (18 Oct 2026), guides for 43 integration categories, new features (societies, bank history, licenses, prison, mileage, zone creator, interiors), permissions and counts by claude

demo/public/assets/js/docs.js: Site: fivestats.io top 200, guides for housing / ID cards / dispatch / notifications / drunk, new permissions, 160 detected resources by claude

demo/public/assets/js/fr.manual.js: Site: fivestats.io top 100 (18 Oct 2026), guides for 43 integration categories, new features (societies, bank history, licenses, prison, mileage, zone creator, interiors), permissions and counts by claude

demo/public/assets/js/guides.js: Remove real identifiers and keys; read them from server.cfg convars by claude

demo/public/assets/js/i18n.js: Site: fivestats.io top 200, guides for housing / ID cards / dispatch / notifications / drunk, new permissions, 160 detected resources by claude

demo/public/assets/js/integrations.js: Site: fivestats.io top 200, guides for housing / ID cards / dispatch / notifications / drunk, new permissions, 160 detected resources by claude

demo/public/assets/js/media.js: Site: fivestats.io top 200, guides for housing / ID cards / dispatch / notifications / drunk, new permissions, 160 detected resources by claude

demo/public/assets/js/menus-player.js: Add vehicle trunk / glovebox opening for admins by claude

demo/public/assets/js/menus-settings.js: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

demo/public/assets/js/perms-data.js: Site: fivestats.io top 200, guides for housing / ID cards / dispatch / notifications / drunk, new permissions, 160 detected resources by claude

demo/public/assets/js/site-data.js: Site: fivestats.io top 200, guides for housing / ID cards / dispatch / notifications / drunk, new permissions, 160 detected resources by claude

demo/public/index.html: Site: fivestats.io top 200, guides for housing / ID cards / dispatch / notifications / drunk, new permissions, 160 detected resources by claude

demo/public/source/config/cfg/server.cfg.example: Remove real identifiers and keys; read them from server.cfg convars by claude

demo/public/source/config/perms.lua: Remove real identifiers and keys; read them from server.cfg convars by claude

demo/public/source/config/webhooks.lua: Remove real identifiers and keys; read them from server.cfg convars by claude

demo/public/source/manifest.json: Remove real identifiers and keys; read them from server.cfg convars by claude

locales/en.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

locales/fr.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/ambulance/esx_ambulancejob.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/ambulance/qb-ambulancejob.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/ambulance/qbx_medical.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/ambulance/wasabi_ambulance.lua: Licenses & ID cards, screencapture support, hunger/thirst fixed on ESX/QBCore/Qbox by claude

server/custom/appearance/illenium-appearance.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/banking/Renewed-Banking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/banking/esx_banking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/banking/okokBanking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/banking/qb-banking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/doorlock/ox_doorlock.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/doorlock/qb-doorlock.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/framework/qb.lua: Integrations: fix framework, inventory and multicharacter bridges; add ps-inventory and Qbox characters by claude

server/custom/gangs/qs-gangs.lua: Society funds & player bank history (Renewed-Banking, okokBanking, qb-banking, qb-management, esx_addonaccount, qs/kartik-banking); detection blocks by claude

server/custom/garage/default.lua: Integrations: fix fuel, vehicle keys and garage bridges; add qb-fuel, Renewed-Fuel, lc_fuel, Renewed/MrNewb/t1ger/cd_garage/okokGarage keys by claude

server/custom/garage/qs-advancedgarages.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/housing/bcs_housing.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/housing/esx_property.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/housing/nolag_properties.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/housing/ps-housing.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/housing/qb-apartments.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/housing/qb-houses.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/housing/qbx_properties.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/idcard/bl_idcard.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/idcard/qb-cityhall.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/custom/idcard/qbx_idcard.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/idcard/um-idcard.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/inventory/ak47.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

server/custom/inventory/codem.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/inventory/common.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

server/custom/inventory/core.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/inventory/jaksam.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

server/custom/inventory/origen.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/inventory/ox.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

server/custom/inventory/ox_inventory_hooks.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/inventory/qb.lua: Vehicle trunk/glovebox per inventory; add jaksam_inventory and ak47_inventory by claude

server/custom/inventory/qs.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/inventory/tgiann.lua: Prison scripts (xt-prison, qb-prison, qbx_prison, esx_jail), jg-vehiclemileage, jg-mechanic / qb-mechanicjob servicing; built-in jail save fix by claude

server/custom/licenses/esx_license.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/licenses/qb_metadata.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/multicharacter/multicharacter.lua: Integrations round 2 (in progress) by claude

server/custom/phone/_fallback.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/phone/gksphone.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/phone/lb-phone.lua: Integrations round 2 (in progress): prison, vehicle extras, interiors, zones, re-verification by claude

server/custom/phone/npwd.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/phone/okokPhone.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/phone/qb-phone.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/phone/qs-smartphone-pro.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/phone/qs-smartphone.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/phone/yseries.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/prison/esx_jail.lua: Integrations round 2 (in progress) by claude

server/custom/prison/qb-prison.lua: Integrations round 2 (in progress) by claude

server/custom/prison/qbx_prison.lua: Integrations round 2 (in progress) by claude

server/custom/prison/xt-prison.lua: Integrations round 2 (in progress) by claude

server/custom/report/rcore_report.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/custom/screenshot/screencapture.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/society/Renewed-Banking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/society/esx_addonaccount.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/society/kartik-banking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/society/okokBanking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/society/qb-banking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/society/qb-management.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/society/qs-banking.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/custom/voice/mumble-voip.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/custom/voice/saltychat.lua: Integrations (in progress): framework, inventory, multicharacter, appearance, emotes, text UI, target, doorlock, weather and voice bridges by claude

server/events.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/functions.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/modules/callbacks.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/modules/dev/interiors.lua: Dev tools: Zone Creator (PolyZone / ox_lib): create poly/box/circle zones in game with live preview, copy as code, save/list/preview/teleport/rename/delete; jail zones fixed (lib.zones) by claude

server/modules/dev/zones.lua: Prison scripts (xt-prison, qb-prison, qbx_prison, esx_jail), jg-vehiclemileage, jg-mechanic / qb-mechanicjob servicing; built-in jail save fix by claude

server/modules/discord.lua: Remove real identifiers and keys; read them from server.cfg convars by claude

server/modules/dispatch.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/modules/drunk_esx.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/modules/housing.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/modules/inventory.lua: Add vehicle trunk / glovebox opening for admins by claude

server/modules/jail.lua: Licenses & ID cards, screencapture support, hunger/thirst fixed on ESX/QBCore/Qbox by claude

server/modules/licenses.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/modules/mail.lua: Integrations: fix phone, housing, ambulance, drunk, report, zombies, crew and screenshot integrations; add npwd, qb-phone, gksphone, okokPhone, yseries, ps-housing, qbx_properties, qbx_medical by claude

server/modules/needs.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/modules/prison.lua: Society funds & player bank history (Renewed-Banking, okokBanking, qb-banking, qb-management, esx_addonaccount, qs/kartik-banking); detection blocks by claude

server/modules/sanctions.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/modules/settings/cfg.lua: Remove real identifiers and keys; read them from server.cfg convars by claude

server/modules/society.lua: Integrations round 2 (in progress): re-verified bridges, society/banking, licenses, prison, vehicle extras, interiors, zones by claude

server/modules/vehicle_extras.lua: Integrations round 2 (in progress): prison, vehicle extras, interiors, zones, re-verification by claude

server/security/policy.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

server/startup_manager.lua: City hall ID cards (qb-cityhall), crypto account, dispatch alerts (ps-dispatch, lb-tablet); money menu fixes by claude

shared/bob74_interiors.lua: Re-verified integrations against vendor docs by claude



</details>

<details>
<summary><strong>v1.2.383</strong> – 2026-10-19 11:55</summary>

## Changelog for v1.2.383

client/custom/phone/roadphone.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

client/modules/settings/server.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

client/modules/showdata/billing.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

client/modules/showdata/general.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

client/modules/showdata/main.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

client/modules/showdata/multicharacter.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

client/modules/showdata/permissions.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

client/modules/showdata/records.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

client/modules/weather.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

config/cfg/adminmenu_main_perms.cfg: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

config/detect.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

config/options.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

config/perms.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Site: round 4 integration guides (bills, weather & time, police records, phones, characters, ambulance, gangs), new permission labels, 169 detected resources by claude

demo/public/assets/js/integrations.js: Site: round 4 integration guides (bills, weather & time, police records, phones, characters, ambulance, gangs), new permission labels, 169 detected resources by claude

demo/public/assets/js/menus-settings.js: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

demo/public/assets/js/perms-data.js: Site: round 4 integration guides (bills, weather & time, police records, phones, characters, ambulance, gangs), new permission labels, 169 detected resources by claude

demo/public/assets/js/site-data.js: Site: round 4 integration guides (bills, weather & time, police records, phones, characters, ambulance, gangs), new permission labels, 169 detected resources by claude

demo/public/index.html: Site: round 4 integration guides (bills, weather & time, police records, phones, characters, ambulance, gangs), new permission labels, 169 detected resources by claude

locales/en.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

locales/fr.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/custom/ambulance/ars_ambulancejob.lua: Bills: list / cancel / create player bills (esx_billing, okokBilling, qs-billing, wasabi_billing, qb-phone invoices) by claude

server/custom/ambulance/osp_ambulance.lua: Bills: list / cancel / create player bills (esx_billing, okokBilling, qs-billing, wasabi_billing, qb-phone invoices) by claude

server/custom/billing/esx_billing.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/billing/okokBilling.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/billing/qb-phone.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/billing/qs-billing.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/billing/wasabi_billing.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/gangs/qb-core.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/custom/gangs/rcore_gangs.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/custom/mdt/lb-tablet.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/custom/mdt/ps-mdt.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/custom/multicharacter/multicharacter.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/phone/roadphone.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/phone/sd-phone.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/phone/sky_phone.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/weather/Renewed-Weathersync.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/weather/cd_easytime.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/weather/qb-weathersync.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/custom/weather/vSync.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/modules/billing.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/modules/gangs.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/modules/mdt.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/modules/weather.lua: Integrations round 4 (in progress): weather & time control, bills, phones, characters, ambulance, gangs, MDT by claude

server/security/policy.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude

server/startup_manager.lua: Phones (sd-phone, sky_phone, roadphone), um-multicharacter, osp/ars ambulance, QBCore/Qbox gangs + rcore_gangs, police records (ps-mdt, lb-tablet) by claude



</details>

<details>
<summary><strong>v1.2.384</strong> – 2026-10-19 16:24</summary>

## Changelog for v1.2.384

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]



</details>

<details>
<summary><strong>v1.2.385</strong> – 2026-10-19 17:24</summary>

## Changelog for v1.2.385

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]



</details>

<details>
<summary><strong>v1.2.386</strong> – 2026-10-19 17:31</summary>

## Changelog for v1.2.386

client/custom/appearance/tgiann-clothing.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/custom/dispatch/cd_dispatch.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/custom/dispatch/origen_police.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/custom/dispatch/qs-dispatch.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/custom/dispatch/rcore_dispatch.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/custom/notify/brutal_notify.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/custom/notify/wasabi_notify.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/custom/weather/esx_weather.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/modules/dispatch.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/modules/heists.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

client/modules/jobduty.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

client/modules/radio.lua: Integrations round 5 (in progress) by claude

client/modules/settings/server.lua: Integrations round 5 (in progress) by claude

client/modules/showdata/cuffs.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/modules/showdata/discord.lua: Integrations round 5 (in progress) by claude

client/modules/showdata/health.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

client/modules/showdata/main.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

client/modules/showdata/multijob.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

client/modules/showdata/vehicles.lua: Society (wasabi/tgg/fd/snipe banking), dispatch (cd, rcore, qs, origen, tk, wasabi_mdt, redutzu-mdt), rcore_prison, wasabi/brutal notify, tgiann-clothing, loaf_housing, esx_weather; detect qbx_ambulancejob by claude

client/modules/showdata/voice.lua: Integrations round 5 (in progress) by claude

client/modules/stress.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

config/detect.lua: Integrations round 5 (in progress) by claude

config/options.lua: Society (wasabi/tgg/fd/snipe banking), dispatch (cd, rcore, qs, origen, tk, wasabi_mdt, redutzu-mdt), rcore_prison, wasabi/brutal notify, tgiann-clothing, loaf_housing, esx_weather; detect qbx_ambulancejob by claude

config/perms.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Site: round 5 guides (multi-job, job duty, robberies, stress, radio, Discord, handcuffs, esx_garage, new society/dispatch/prison/notify scripts), permission labels, 206 detected resources by claude

demo/public/assets/js/integrations.js: Site: round 5 guides (multi-job, job duty, robberies, stress, radio, Discord, handcuffs, esx_garage, new society/dispatch/prison/notify scripts), permission labels, 206 detected resources by claude

demo/public/assets/js/menus-settings.js: Society (wasabi/tgg/fd/snipe banking), dispatch (cd, rcore, qs, origen, tk, wasabi_mdt, redutzu-mdt), rcore_prison, wasabi/brutal notify, tgiann-clothing, loaf_housing, esx_weather; detect qbx_ambulancejob by claude

demo/public/assets/js/perms-data.js: Site: round 5 guides (multi-job, job duty, robberies, stress, radio, Discord, handcuffs, esx_garage, new society/dispatch/prison/notify scripts), permission labels, 206 detected resources by claude

demo/public/assets/js/site-data.js: Site: round 5 guides (multi-job, job duty, robberies, stress, radio, Discord, handcuffs, esx_garage, new society/dispatch/prison/notify scripts), permission labels, 206 detected resources by claude

demo/public/index.html: Site: round 5 guides (multi-job, job duty, robberies, stress, radio, Discord, handcuffs, esx_garage, new society/dispatch/prison/notify scripts), permission labels, 206 detected resources by claude

locales/en.lua: Society (wasabi/tgg/fd/snipe banking), dispatch (cd, rcore, qs, origen, tk, wasabi_mdt, redutzu-mdt), rcore_prison, wasabi/brutal notify, tgiann-clothing, loaf_housing, esx_weather; detect qbx_ambulancejob by claude

locales/fr.lua: Society (wasabi/tgg/fd/snipe banking), dispatch (cd, rcore, qs, origen, tk, wasabi_mdt, redutzu-mdt), rcore_prison, wasabi/brutal notify, tgiann-clothing, loaf_housing, esx_weather; detect qbx_ambulancejob by claude

server/custom/discord/Badger_Discord_API.lua: Integrations round 5 (in progress) by claude

server/custom/dispatch/redutzu-mdt.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/dispatch/tk_dispatch.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/dispatch/wasabi_mdt.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/garage/esx_garage.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/housing/loaf_housing.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/multijob/ps-multijob.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

server/custom/multijob/qbx_core.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

server/custom/police/esx_policejob.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/police/qb-policejob.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/prison/rcore_prison.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/society/fd_banking.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/society/snipe-banking.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/society/tgg-banking.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/society/wasabi_banking.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/custom/weather/esx_weather.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/functions.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/modules/callbacks.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/modules/cuffs.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude

server/modules/discord_roles.lua: Integrations round 5 (in progress) by claude

server/modules/dispatch.lua: Society (wasabi/tgg/fd/snipe banking), dispatch (cd, rcore, qs, origen, tk, wasabi_mdt, redutzu-mdt), rcore_prison, wasabi/brutal notify, tgiann-clothing, loaf_housing, esx_weather; detect qbx_ambulancejob by claude

server/modules/heists.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

server/modules/jobduty.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

server/modules/multijob.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

server/modules/radio.lua: Integrations round 5 (in progress) by claude

server/modules/stress.lua: Integrations round 5 (in progress): heists, job duty, multi-job, stress by claude

server/modules/vehicles.lua: Integrations round 5 (in progress) by claude

server/security/policy.lua: Society (wasabi/tgg/fd/snipe banking), dispatch (cd, rcore, qs, origen, tk, wasabi_mdt, redutzu-mdt), rcore_prison, wasabi/brutal notify, tgiann-clothing, loaf_housing, esx_weather; detect qbx_ambulancejob by claude

server/startup_manager.lua: Robberies & heists overview, job duty, stress, remove from radio; drop duplicate setPlayerRadio callback by claude



</details>

<details>
<summary><strong>v1.2.387</strong> – 2026-10-21 09:17</summary>

## Changelog for v1.2.387

client/modules/buffs.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

client/modules/showdata/health.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

config/detect.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

config/perms.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

demo/public/assets/js/integrations.js: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

demo/public/assets/js/menus-settings.js: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

demo/public/assets/js/perms-data.js: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

demo/public/assets/js/site-data.js: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

demo/public/index.html: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

locales/en.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

locales/fr.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

server/modules/buffs.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

server/security/policy.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude

server/startup_manager.lua: Buffs (ps-buffs): see a player's buffs, give one for a duration (with its effect) or remove it by claude



</details>

<details>
<summary><strong>v1.2.388</strong> – 2026-10-21 12:57</summary>

## Changelog for v1.2.388

client/functions.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/adminduty/hrs_integration.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/adminduty/pistol.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/build.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/heists.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/jobduty.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/onlineplayers.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/reports.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/settings/server.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/showdata/appearance.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/showdata/health.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/showdata/manage.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/showdata/miscs.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/showdata/multicharacter.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/showdata/vehicles.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/showdata/voice.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/stress.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/vehicle_storage.lua: Hide every integration option, command and sub-action when its script is not detected by claude

client/modules/weather.lua: Hide every integration option, command and sub-action when its script is not detected by claude

config/options.lua: Hide every integration option, command and sub-action when its script is not detected by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Hide every integration option, command and sub-action when its script is not detected by claude

demo/public/assets/js/integrations.js: Hide every integration option, command and sub-action when its script is not detected by claude

demo/public/index.html: Hide every integration option, command and sub-action when its script is not detected by claude

server/modules/airdrop.lua: Hide every integration option, command and sub-action when its script is not detected by claude

server/modules/commands.lua: Hide every integration option, command and sub-action when its script is not detected by claude



</details>

<details>
<summary><strong>v1.2.389</strong> – 2026-10-21 17:03</summary>

## Changelog for v1.2.389

client/custom/fuel/rcore_fuel.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/heists.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/medical_aids.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/radio.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/showdata/cuffs.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/showdata/general.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/showdata/health.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/showdata/multicharacter.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

client/modules/showdata/permissions.lua: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

client/modules/showdata/vehicles.lua: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

client/modules/vehicle_finance.lua: Integrations round 6 (in progress) by claude

config/detect.lua: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

config/perms.lua: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Vehicle financing, rtx/vms housing, ps-banking history & bills, rcore_fuel, qbx_vehicleshop; site: round 6 guides and docs, 221 detected resources by claude

demo/public/assets/js/integrations.js: Vehicle financing, rtx/vms housing, ps-banking history & bills, rcore_fuel, qbx_vehicleshop; site: round 6 guides and docs, 221 detected resources by claude

demo/public/assets/js/menus-settings.js: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

demo/public/assets/js/perms-data.js: Vehicle financing, rtx/vms housing, ps-banking history & bills, rcore_fuel, qbx_vehicleshop; site: round 6 guides and docs, 221 detected resources by claude

demo/public/assets/js/site-data.js: Vehicle financing, rtx/vms housing, ps-banking history & bills, rcore_fuel, qbx_vehicleshop; site: round 6 guides and docs, 221 detected resources by claude

demo/public/index.html: Vehicle financing, rtx/vms housing, ps-banking history & bills, rcore_fuel, qbx_vehicleshop; site: round 6 guides and docs, 221 detected resources by claude

locales/en.lua: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

locales/fr.lua: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

server/custom/ambulance/p_ambulancejob.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/banking/ps-banking.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/billing/ps-banking.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/dispatch/p_mdt.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/gangs/op-crime.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/housing/rtx_housing.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/housing/vms_housing.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/multicharacter/multicharacter.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/police/p_policejob.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/custom/police/qbx_police.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/modules/cuffs.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/modules/gangs.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/modules/medical_aids.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/modules/radio.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude

server/modules/vehicle_finance.lua: Integrations round 6 (in progress) by claude

server/security/policy.lua: Handcuffs (p_policejob, qbx_police), p_ambulancejob, p_mdt dispatch, op-crime gangs (read only), 17mov / vms characters by claude

server/startup_manager.lua: Medical aids (wasabi_crutch), lation_247robbery state, zerio-radio removal; round 6 in progress by claude



</details>

<details>
<summary><strong>v1.2.390</strong> – 2026-10-21 21:50</summary>

## Changelog for v1.2.390

client/custom/ambulance/ak47_ambulancejob.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/ambulance/brutal_ambulancejob.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/appearance/17mov_CharacterSystem.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/appearance/ak47_clothing.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/appearance/rcore_clothes.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/appearance/rcore_clothing.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/dispatch/cd_dispatch.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/dispatch/origen_police.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/dispatch/qs-dispatch.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/dispatch/rcore_dispatch.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/doorlock/cd_doorlock.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/fuel/qs-fuelstations.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/fuel/rcore_fuel.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/garage/cd_garage.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/garage/qs-advancedgarages.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/garage/rcore_garage.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/inventory/ak47.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/inventory/origen.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/notify/brutal_notify.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/notify/origen_notify.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/notify/rtx_notify.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/police/brutal_policejob.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/textui/cd_drawtextui.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/vehiclekeys/ak47_vehiclekeys.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/vehiclekeys/brutal_keys.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/vehiclekeys/cd_garage.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/vehiclekeys/qs-vehiclekeys.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/custom/weather/cd_easytime.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/casino.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/settings/modules.lua: Resource status lists every detection category (fix Garages / Crew keys); site: round 7 guides, casino / tattoos docs, 246 detected resources by claude

client/modules/settings/server.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/showdata/appearance.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/showdata/cuffs.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/showdata/general.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/showdata/multicharacter.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/showdata/records.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/showdata/vehicles.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

client/modules/tattoos.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

config/detect.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

config/options.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

config/perms.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Resource status lists every detection category (fix Garages / Crew keys); site: round 7 guides, casino / tattoos docs, 246 detected resources by claude

demo/public/assets/js/integrations.js: Resource status lists every detection category (fix Garages / Crew keys); site: round 7 guides, casino / tattoos docs, 246 detected resources by claude

demo/public/assets/js/menus-settings.js: Round 7 (in progress) by claude

demo/public/assets/js/perms-data.js: Resource status lists every detection category (fix Garages / Crew keys); site: round 7 guides, casino / tattoos docs, 246 detected resources by claude

demo/public/assets/js/site-data.js: Resource status lists every detection category (fix Garages / Crew keys); site: round 7 guides, casino / tattoos docs, 246 detected resources by claude

demo/public/index.html: Resource status lists every detection category (fix Garages / Crew keys); site: round 7 guides, casino / tattoos docs, 246 detected resources by claude

locales/en.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

locales/fr.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/ambulance/ak47_ambulancejob.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/ambulance/brutal_ambulancejob.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/billing/qs-billing.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/doorlock/cd_doorlock.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/gangs/ak47_gangs.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/gangs/brutal_gangs.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/gangs/op-crime.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/gangs/qs-crime-creator.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/gangs/rcore_gangs.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/garage/ak47_garage.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/garage/op-garages.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/garage/qs-advancedgarages.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/housing/ak47_housing.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/housing/nolag_properties.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/housing/qb-houses.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/housing/vms_housing.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/inventory/ak47.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/inventory/origen.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/inventory/qs.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/licenses/qs-licenses.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/mdt/origen_police.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/multicharacter/multicharacter.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/phone/17mov_Phone.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/phone/qs-smartphone-pro.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/phone/qs-smartphone.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/phone/yseries.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/police/brutal_policejob.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/prison/rcore_prison.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/society/ak47_banking.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/society/qs-banking.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/society/tgg-banking.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/society/vms_bossmenu.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/custom/weather/cd_easytime.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/modules/casino.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/modules/tattoos.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/security/policy.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude

server/startup_manager.lua: Round 7 (in progress): origen / ak47 inventory fixes, ak47 / op garages, brutal & ak47 jobs, gangs, keys, housing, origen records, rtx / origen notify by claude



</details>

<details>
<summary><strong>v1.2.391</strong> – 2026-10-22 06:15</summary>

## Changelog for v1.2.391

client/custom/appearance/qs-appearance.lua: Round 8 (in progress) by claude

client/custom/doorlock/rcore_doorlock.lua: Round 8 (in progress) by claude

client/custom/garage/jg-advancedgarages.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/custom/textui/jg-textui.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/functions.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/backpacks.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/chat.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/owned_vehicles.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/racing.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/settings/modules.lua: Round 8 (in progress): racing, EasyAdmin record, admin menu conflicts, DiscordAcePerms, log forwarding, rcore_doorlock, qs-appearance, vms_tattooshop by claude

client/modules/settings/server.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/showdata/appearance.lua: Skills (rtx / vms / brutal gyms, okokCrafting level), stress for jg-stress-addon / 17mov_Interface, wasabi_backpack viewer, okokChatV2 staff messages by claude

client/modules/showdata/discord.lua: Round 8 (in progress) by claude

client/modules/showdata/easyadmin.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/showdata/health.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/showdata/inventory.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/showdata/main.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/showdata/manage.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/showdata/permissions.lua: Security: owned-vehicle delete / plate / spawn need adminmenu.vehicle.owned.manage, garage moves need adminmenu.vehicle.move by claude

client/modules/showdata/vehicles.lua: Security: owned-vehicle delete / plate / spawn need adminmenu.vehicle.owned.manage, garage moves need adminmenu.vehicle.move by claude

client/modules/skills.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/stress.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/modules/tattoos_vms.lua: Round 8 (in progress) by claude

client/modules/vehicle_extras.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

client/utils.lua: Locales: add the ~200 texts missing in both languages and ~230 missing in French; Lang fills %{name} from a table by claude

config/detect.lua: Round 8 (in progress) by claude

config/options.lua: Round 8 (in progress) by claude

config/perms.lua: Skills (rtx / vms / brutal gyms, okokCrafting level), stress for jg-stress-addon / 17mov_Interface, wasabi_backpack viewer, okokChatV2 staff messages by claude

config/webhooks.lua: Round 8 (in progress) by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Site: round 8 guides (skills, racing, backpacks, staff chat, EasyAdmin, admin menu conflicts, log forwarding, handling), permission labels, 275 detected resources by claude

demo/public/assets/js/integrations.js: Site: round 8 guides (skills, racing, backpacks, staff chat, EasyAdmin, admin menu conflicts, log forwarding, handling), permission labels, 275 detected resources by claude

demo/public/assets/js/menus-settings.js: Round 8 (in progress): racing, EasyAdmin record, admin menu conflicts, DiscordAcePerms, log forwarding, rcore_doorlock, qs-appearance, vms_tattooshop by claude

demo/public/assets/js/perms-data.js: Site: round 8 guides (skills, racing, backpacks, staff chat, EasyAdmin, admin menu conflicts, log forwarding, handling), permission labels, 275 detected resources by claude

demo/public/assets/js/site-data.js: Site: round 8 guides (skills, racing, backpacks, staff chat, EasyAdmin, admin menu conflicts, log forwarding, handling), permission labels, 275 detected resources by claude

demo/public/index.html: Site: round 8 guides (skills, racing, backpacks, staff chat, EasyAdmin, admin menu conflicts, log forwarding, handling), permission labels, 275 detected resources by claude

locales/en.lua: Locales: add the ~200 texts missing in both languages and ~230 missing in French; Lang fills %{name} from a table by claude

locales/fr.lua: Locales: add the ~200 texts missing in both languages and ~230 missing in French; Lang fills %{name} from a table by claude

missing.json: Locales: add the ~200 texts missing in both languages and ~230 missing in French; Lang fills %{name} from a table by claude

server/custom/ambulance/esx_ambulancejob.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/custom/appearance/qs-appearance.lua: Round 8 (in progress) by claude

server/custom/doorlock/rcore_doorlock.lua: Round 8 (in progress) by claude

server/custom/garage/default.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/custom/garage/qbx_garages.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/functions.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/admin_conflicts.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/backpacks.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/chat.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/commands.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/discord_aceperms.lua: Round 8 (in progress) by claude

server/modules/easyadmin.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/esx_identity.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/logs/forward.lua: Round 8 (in progress) by claude

server/modules/logs/logs.lua: Round 8 (in progress) by claude

server/modules/owned_vehicles_qbx.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/racing.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/skills.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/stress.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/tattoos_vms.lua: Round 8 (in progress) by claude

server/modules/vehicle_extras.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/modules/vehicles.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude

server/security/policy.lua: Skills (rtx / vms / brutal gyms, okokCrafting level), stress for jg-stress-addon / 17mov_Interface, wasabi_backpack viewer, okokChatV2 staff messages by claude

server/startup_manager.lua: Round 8 (in progress) by claude

server/utils.lua: Locales: add the ~200 texts missing in both languages and ~230 missing in French; Lang fills %{name} from a table by claude

shared/admin_conflicts.lua: Round 8 (in progress): qbx_vehicles / qbx_garages, esx_identity, jg-handling / jg-vehiclestudio / jg-advancedgarages v4, kq_wheeldamage by claude



</details>

<details>
<summary><strong>v1.2.393</strong> – 2026-10-22 16:46</summary>

## Changelog for v1.2.393

client/custom/police/qs-police-creator.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/custom/vehiclekeys/okokGarage.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/functions.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/build.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/cityhall.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/heists.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/mail.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/settings/modules.lua: Round 10 (in progress): pickle_xp / qs-crafting skills, esx_whitelist, qs-robberies-creator, vms_cityhall, vms_hud stress, qs-shops-creator stock by claude

client/modules/settings/server.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/shops_qs.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/showdata/cuffs.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/showdata/licenses.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/showdata/manage.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/showdata/permissions.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/skills.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/stress.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/used_vehicles.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/vehicle_repair.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/vehicle_tuning.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

client/modules/whitelist.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

config/detect.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

config/options.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

config/perms.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs.js: Site: round 10 guides (mail, used vehicles, XP, whitelist, city hall, shop stock), permission labels, 305 detected resources by claude

demo/public/assets/js/integrations.js: Site: round 10 guides (mail, used vehicles, XP, whitelist, city hall, shop stock), permission labels, 305 detected resources by claude

demo/public/assets/js/menus-settings.js: Round 10 (in progress): pickle_xp / qs-crafting skills, esx_whitelist, qs-robberies-creator, vms_cityhall, vms_hud stress, qs-shops-creator stock by claude

demo/public/assets/js/perms-data.js: Site: round 10 guides (mail, used vehicles, XP, whitelist, city hall, shop stock), permission labels, 305 detected resources by claude

demo/public/assets/js/site-data.js: Site: round 10 guides (mail, used vehicles, XP, whitelist, city hall, shop stock), permission labels, 305 detected resources by claude

demo/public/index.html: Site: round 10 guides (mail, used vehicles, XP, whitelist, city hall, shop stock), permission labels, 305 detected resources by claude

locales/en.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

locales/fr.lua: Round 10 (in progress) by claude

server/custom/dispatch/qs-police-creator.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/garage/lunar_garage.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/multijob/wasabi_multijob.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/phone/codem-phone.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/phone/gksphone.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/phone/npwd.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/phone/okokPhone.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/phone/sky_phone.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/police/qs-police-creator.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/custom/police/rcore_police.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/cityhall.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/heists.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/mail.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/shops_qs.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/skills.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/stress.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/used_vehicles.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/modules/whitelist.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/security/policy.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude

server/startup_manager.lua: Round 10 (in progress): pickle_xp / qs-crafting skills, esx_whitelist, qs-robberies-creator, vms_cityhall, vms_hud stress, qs-shops-creator stock by claude

shared/admin_conflicts.lua: Round 10 (in progress): VehicleDeformation repair, okokTuning, lunar_garage, used vehicles (qb/qbx_vehiclesales, jg-usedvehicles) by claude



</details>

<details>
<summary><strong>v1.2.394</strong> – 2026-10-28 09:34</summary>

## Changelog for v1.2.394

.gitignore: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/custom/inventory/ox_inventory_integration.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/custom/screenshot/screenshot.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/functions.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/adminduty/entity_debug.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/adminduty/hrs_integration.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/adminduty/pistol.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/callbacks.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/car.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/coords.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/integrations/crew.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/integrations/doorlock_handlers.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/jail.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/mail.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/main.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/object_gizmo.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/offlineplayers.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/onlineplayers.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/reports.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/settings/main.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/settings/permissions.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/showdata/crew.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/showdata/discord.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/showdata/inventory.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/showdata/multicharacter.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/showdata/permissions.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

client/modules/staff_inventory.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

config/cfg/adminmenu_main_perms.cfg: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

config/cfg/server.cfg.example: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

config/config.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

config/perms.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

config/webhooks.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/assets/js/integrations.js: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/assets/js/menus-settings.js: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/assets/js/perms-data.js: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/assets/js/site-data.js: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/config/cfg/server.cfg.example: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/config/config.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/config/detect.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/config/options.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/config/perms.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/config/webhooks.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/locales/en.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/locales/fr.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/public/source/manifest.json: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

demo/tools/build_perms.py: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

gitbook/en/guides/perms-ingame.md: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

gitbook/fr/guides/perms-ingame.md: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

locales/en.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

locales/fr.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/custom/crew/hrs_base_building.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/custom/crew/hrs_crew.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/custom/inventory/ox.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/custom/inventory/tgiann.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/custom/screenshot/screencapture.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/custom/screenshot/screenshot.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/events.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/functions.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/callbacks.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/commands.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/crew.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/discord_aceperms.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/discord_roles.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/inventory.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/jail.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/mail.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/menu_tables.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/object_gizmo.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/permissions.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/reports.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/sanctions.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/settings/cfg.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/staff_inventory.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/stash.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/teleport.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/modules/wipe.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

server/security/policy.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

shared/permissions.lua: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley

sql/adminmenu.sql: Permissions rewrite, runtime and export audits, security fixes (#34) by jumalley



</details>

<details>
<summary><strong>v1.2.395</strong> – 2026-10-28 09:45</summary>

## Changelog for v1.2.395

client/modules/adminduty/pistol.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

config/config.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Staff pistol and staff inventory for every inventory script (#35) by jumalley

demo/public/assets/js/integrations.js: Staff pistol and staff inventory for every inventory script (#35) by jumalley

demo/public/source/config/config.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

demo/public/source/locales/en.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

demo/public/source/locales/fr.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

demo/public/source/manifest.json: Staff pistol and staff inventory for every inventory script (#35) by jumalley

gitbook/en/guides/staff-inv.md: Staff pistol and staff inventory for every inventory script (#35) by jumalley

gitbook/en/reference/configuration/config.lua.md: Staff pistol and staff inventory for every inventory script (#35) by jumalley

gitbook/fr/guides/staff-inv.md: Staff pistol and staff inventory for every inventory script (#35) by jumalley

gitbook/fr/reference/configuration/config.lua.md: Staff pistol and staff inventory for every inventory script (#35) by jumalley

locales/en.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

locales/fr.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

server/database.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

server/functions.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

server/modules/admin_weapon.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

server/modules/callbacks.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

server/modules/staff_inventory.lua: Staff pistol and staff inventory for every inventory script (#35) by jumalley

sql/adminmenu.sql: Staff pistol and staff inventory for every inventory script (#35) by jumalley



</details>

<details>
<summary><strong>v1.2.396</strong> – 2026-11-02 07:16</summary>

## Changelog for v1.2.396

client/modules/item_history.lua: Item history, inventory backups and vehicle history (#36) by jumalley

client/modules/showdata/inventory.lua: Item history, inventory backups and vehicle history (#36) by jumalley

client/modules/showdata/vehicles.lua: Item history, inventory backups and vehicle history (#36) by jumalley

client/modules/vehicle_extras.lua: Item history, inventory backups and vehicle history (#36) by jumalley

config/config.lua: Item history, inventory backups and vehicle history (#36) by jumalley

config/perms.lua: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/assets/js/perms-data.js: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/assets/js/site-data.js: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/source/config/config.lua: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/source/config/perms.lua: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/source/locales/en.lua: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/source/locales/fr.lua: Item history, inventory backups and vehicle history (#36) by jumalley

demo/public/source/manifest.json: Item history, inventory backups and vehicle history (#36) by jumalley

gitbook/en/SUMMARY.md: Item history, inventory backups and vehicle history (#36) by jumalley

gitbook/en/guides/item-history.md: Item history, inventory backups and vehicle history (#36) by jumalley

gitbook/fr/SUMMARY.md: Item history, inventory backups and vehicle history (#36) by jumalley

gitbook/fr/guides/item-history.md: Item history, inventory backups and vehicle history (#36) by jumalley

locales/en.lua: Item history, inventory backups and vehicle history (#36) by jumalley

locales/fr.lua: Item history, inventory backups and vehicle history (#36) by jumalley

server/modules/inventory.lua: Item history, inventory backups and vehicle history (#36) by jumalley

server/modules/inventory_backups.lua: Item history, inventory backups and vehicle history (#36) by jumalley

server/modules/item_history.lua: Item history, inventory backups and vehicle history (#36) by jumalley

server/modules/menu_tables.lua: Item history, inventory backups and vehicle history (#36) by jumalley

server/modules/vehicle_history.lua: Item history, inventory backups and vehicle history (#36) by jumalley

server/modules/vehiclemodifications.lua: Item history, inventory backups and vehicle history (#36) by jumalley

server/security/policy.lua: Item history, inventory backups and vehicle history (#36) by jumalley

sql/adminmenu.sql: Item history, inventory backups and vehicle history (#36) by jumalley



</details>

<details>
<summary><strong>v1.2.397</strong> – 2026-11-02 07:38</summary>

## Changelog for v1.2.397

client/modules/item_history.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

config/config.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

demo/public/source/config/config.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

demo/public/source/locales/en.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

demo/public/source/locales/fr.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

demo/public/source/manifest.json: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

gitbook/en/guides/item-history.md: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

gitbook/fr/guides/item-history.md: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

locales/en.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

locales/fr.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

server/modules/item_history.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

server/modules/purchase_tracking.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

server/modules/vehicle_history.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley

server/security/policy.lua: Log dealership and shop purchases from the scripts' own events (#37) by jumalley



</details>

<details>
<summary><strong>v1.2.398</strong> – 2026-11-02 07:49</summary>

## Changelog for v1.2.398

config/config.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

config/hooks.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

demo/public/source/config/config.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

demo/public/source/config/hooks.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

demo/public/source/manifest.json: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

gitbook/en/guides/item-history.md: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

gitbook/fr/guides/item-history.md: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

server/modules/event_hooks.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

server/modules/item_history.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

server/modules/purchase_tracking.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

server/modules/vehicle_history.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley

server/security/policy.lua: Event hooks: declarative interception of other scripts' events and callbacks (#38) by jumalley



</details>

<details>
<summary><strong>v1.2.399</strong> – 2026-11-02 15:12</summary>

## Changelog for v1.2.399

config/hooks.lua: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/assets/css/style.css: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/app.js: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/assets/js/docs-pages.js: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/assets/js/hooks-data.js: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/assets/js/i18n.js: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/index.html: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/source/config/hooks.lua: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/public/source/manifest.json: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/tools/build-gitbook.js: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/tools/build_changelog.py: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

demo/tools/build_hooks.py: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook.yaml: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook/assets/p-appearance.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook/assets/p-health.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook/assets/p-misc.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook/assets/p-money.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook/assets/p-vehicles.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook/assets/p-voice.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/.gitbook/assets/staff-options.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/SUMMARY.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/admin-duty-staff-modes.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/developer-tools.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/in-game-settings.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/inventory-kits.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/options-catalog.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/player-list-search.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/player-management.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/sanctions-moderation.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/features/vehicles.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/getting-started/cfx-asset-protection-guide.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/getting-started/installation.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/add-option.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/convars.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/gizmo.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/item-history.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/logs.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/noclip.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/perms-ingame.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/pistol.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/staff-inv.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/staff-look.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/txadmin.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/guides/uid.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/reference/commands-and-keybinds.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/reference/compatibility.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/reference/configuration/config.lua.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/reference/console.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/reference/faq.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/reference/permissions.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/en/videos.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook.yaml: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook/assets/p-appearance.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook/assets/p-health.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook/assets/p-misc.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook/assets/p-money.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook/assets/p-vehicles.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook/assets/p-voice.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/.gitbook/assets/staff-options.webp: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/SUMMARY.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/catalogue-d-options.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/gestion-d-un-joueur.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/inventaire-kits.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/liste-recherche-de-joueurs.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/outils-developpeur.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/parametres-en-jeu.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/sanctions-moderation.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/service-admin-modes-staff.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/features/vehicules.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/getting-started/cfx-asset-protection-guide.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/getting-started/installation.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/add-option.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/convars.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/gizmo.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/item-history.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/logs.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/noclip.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/perms-ingame.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/pistol.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/staff-inv.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/staff-look.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/txadmin.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/guides/uid.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/reference/commands-and-keybinds.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/reference/compatibility.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/reference/configuration/config.lua.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/reference/console.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/reference/faq.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/reference/permissions.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

gitbook/fr/videos.md: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

server/modules/event_hooks.lua: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley

server/modules/vehicle_history.lua: Docs page on the site, hooks per integration, GitBook retired (#39) by jumalley



</details>

<details>
<summary><strong>v1.2.400</strong> – 2026-11-02 15:25</summary>

## Changelog for v1.2.400

config/config.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

config/hooks.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/app.js: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/assets/js/docs-pages.js: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/assets/js/guides.js: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/assets/js/hooks-data.js: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/assets/js/i18n.js: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/source/config/config.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/source/config/hooks.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/public/source/manifest.json: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

demo/tools/build_hooks.py: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

server/custom/hooks/builtin.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

server/modules/event_hooks.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

server/modules/settings/cfg.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley

shared/autoconfig/resolve.lua: Automatic configuration: hooks from detect.lua, 'auto' settings (#40) by jumalley



</details>

<details>
<summary><strong>v1.2.401</strong> – 2026-11-02 15:38</summary>

## Changelog for v1.2.401

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]



</details>

<details>
<summary><strong>v1.2.402</strong> – 2026-11-02 20:08</summary>

## Changelog for v1.2.402

client/modules/devtools.lua: Security: permissions on 69 staff actions, remove misplaced client callbacks (#42) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

server/modules/callbacks.lua: Security: permissions on 69 staff actions, remove misplaced client callbacks (#42) by jumalley

server/security/policy.lua: Security: permissions on 69 staff actions, remove misplaced client callbacks (#42) by jumalley



</details>

<details>
<summary><strong>v1.2.403</strong> – 2026-11-03 06:22</summary>

## Changelog for v1.2.403

client/utils.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

config/cfg/server.cfg.example: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

config/webhooks.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

demo/public/assets/js/site-data.js: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

demo/public/source/config/cfg/server.cfg.example: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

demo/public/source/config/webhooks.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

demo/public/source/manifest.json: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/custom/doorlock/ox_doorlock.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/custom/framework/esx.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/custom/framework/qb.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/custom/garage/default.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/custom/garage/esx_garage.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/custom/inventory/common.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/database.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/events.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/functions.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/callbacks.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/commands.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/crew.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/jail.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/logs/logs.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/logs/webhooks.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/settings/resources.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/staff_inventory.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/stash.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/vehicles.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/modules/wipe.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley

server/security/policy.lua: Audit step 1: Discord webhooks server-only, oxmysql API, read permissions (#43) by jumalley



</details>

<details>
<summary><strong>v1.2.404</strong> – 2026-11-03 07:40</summary>

## Changelog for v1.2.404

client/custom/crew/hrs_crew.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/custom/framework/esx.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/custom/framework/qb.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/custom/inventory/admin_duty_stash.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/custom/inventory/ox.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/custom/inventory/ox_inventory_integration.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/functions.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/adminduty/entity_debug.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/adminduty/hrs_integration.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/adminduty/main.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/adminduty/pistol.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/announce.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/build.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/camera.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/car.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/integrations/airdrop.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/integrations/doorlock_handlers.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/integrations/drunk_common.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/integrations/rcore_integration.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/jail.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/logs/death.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/modes/modes.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/modes/spectate.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/modes/utils.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/notify.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/object_gizmo.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/offlineplayers.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/onlineplayers.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/ped_preview.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/settings/admins.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/settings/modules.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/settings/permissions.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/settings/server.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/show.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/showdata/crew.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/showdata/health.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/showdata/inventory.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/showdata/manage.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/showdata/money.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/showdata/vehicles.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/showdata/zombie.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/staff_inventory.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/modules/vehiclepresets.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

client/utils.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

locales/en.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

locales/fr.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/custom/crew/fallback.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/custom/crew/hrs_base_building.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/custom/doorlock/ox_doorlock.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/custom/target/ox_target.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/custom/voice/pma-voice.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/database.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/events.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/functions.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/admin_conflicts.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/airdrop.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/callbacks.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/commands.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/crew.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/jail.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/logs/logs.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/mail.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/modes/spectate.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/object_gizmo.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/prison.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/sanctions.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/settings/cfg.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/staff_inventory.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/stinky_troll.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/modules/uniqueid.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/security/policy.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

server/utils.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley

shared/logger.lua: Cleanup: dead code, Lang fallbacks, debug prints, hardcoded strings (#44) by jumalley



</details>

<details>
<summary><strong>v1.2.405</strong> – 2026-11-03 09:40</summary>

## Changelog for v1.2.405

client/modules/settings/config_menu.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

client/modules/settings/main.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

config/perms.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs-pages.js: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/assets/js/docs.js: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/assets/js/fr.generated.js: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/assets/js/fr.manual.js: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/assets/js/menus-settings.js: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/assets/js/perms-data.js: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/assets/js/site-data.js: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/source/config/perms.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/source/locales/en.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/source/locales/fr.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

demo/public/source/manifest.json: In-game configuration: settings saved in the database over the config files (#45) by jumalley

locales/en.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

locales/fr.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

server/modules/event_hooks.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

server/modules/settings/store.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

server/security/policy.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

shared/autoconfig/settings.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley

shared/settings_schema.lua: In-game configuration: settings saved in the database over the config files (#45) by jumalley



</details>

<details>
<summary><strong>v1.2.406</strong> – 2026-11-03 10:00</summary>

## Changelog for v1.2.406

client/modules/adminduty/main.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

client/modules/integrations/doorlock_handlers.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

client/modules/integrations/rcore_integration.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/config.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/detect.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/garages.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/hooks.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/hrs_airdrop.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/indexes.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/options.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/peds.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/perms.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/weapons.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

config/webhooks.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/config.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/detect.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/garages.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/hooks.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/hrs_airdrop.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/indexes.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/options.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/peds.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/perms.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/weapons.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/config/webhooks.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/locales/en.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/locales/fr.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

demo/public/source/manifest.json: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

locales/en.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

locales/fr.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/custom/crew/hrs_base_building.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/custom/crew/hrs_crew.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/custom/framework/qb.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/custom/inventory/ox_inventory_hooks.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/functions.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/backpacks.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/buffs.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/chat.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/event_hooks.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/gangs.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/jobduty.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/logs/forward.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/mdt.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/medical_aids.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/radio.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/reports.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/settings/store.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/skills.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/modules/stress.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley

server/startup_manager.lua: Sale-ready configs, harmonized startup console, locales in sync (#46) by jumalley



</details>

<details>
<summary><strong>v1.2.407</strong> – 2026-11-03 10:33</summary>

## Changelog for v1.2.407

client/modules/settings/config_menu.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/config.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/detect.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/garages.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/hooks.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/hrs_airdrop.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/indexes.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/options.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/peds.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/perms.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/weapons.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

defaults/config/webhooks.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs-pages.js: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

demo/public/assets/js/fr.generated.js: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

demo/public/assets/js/fr.manual.js: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

demo/public/assets/js/guides.js: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

demo/public/assets/js/menus-settings.js: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

locales/en.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

locales/fr.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

server/modules/settings/config_update.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

server/security/policy.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley

shared/autoconfig/defaults.lua: Updates keep the config files: new options filled and written, obsolete ones listed (#47) by jumalley



</details>

<details>
<summary><strong>v1.2.408</strong> – 2026-11-03 10:52</summary>

## Changelog for v1.2.408

.github/scripts/stamp_configs.py: Config headers: version, checksum and original / modified status (#48) by jumalley

client/modules/settings/config_menu.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/config.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/detect.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/garages.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/hooks.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/hrs_airdrop.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/indexes.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/options.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/peds.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/perms.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/weapons.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

config/webhooks.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/config.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/detect.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/garages.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/hooks.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/hrs_airdrop.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/indexes.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/options.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/peds.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/perms.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/weapons.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

defaults/config/webhooks.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs-pages.js: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/assets/js/fr.generated.js: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/config.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/detect.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/garages.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/hooks.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/hrs_airdrop.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/indexes.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/options.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/peds.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/perms.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/weapons.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/config/webhooks.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/locales/en.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/locales/fr.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

demo/public/source/manifest.json: Config headers: version, checksum and original / modified status (#48) by jumalley

locales/en.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

locales/fr.lua: Config headers: version, checksum and original / modified status (#48) by jumalley

server/modules/settings/config_update.lua: Config headers: version, checksum and original / modified status (#48) by jumalley



</details>

<details>
<summary><strong>v1.2.409</strong> – 2026-11-03 11:09</summary>

## Changelog for v1.2.409

client/modules/command_help.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/app.js: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/assets/js/commands-data.js: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/assets/js/guides.js: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/index.html: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/config.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/detect.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/garages.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/hooks.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/hrs_airdrop.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/indexes.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/options.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/peds.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/perms.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/weapons.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/config/webhooks.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/locales/en.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/locales/fr.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/public/source/manifest.json: Command registry, /ahelp and quick staff commands (#49) by jumalley

demo/tools/build_commands.py: Command registry, /ahelp and quick staff commands (#49) by jumalley

locales/en.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

locales/fr.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

server/command_registry.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

server/modules/commands.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

server/modules/commands_extra.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

server/security/policy.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley

server/startup_manager.lua: Command registry, /ahelp and quick staff commands (#49) by jumalley



</details>

<details>
<summary><strong>v1.2.410</strong> – 2026-11-03 11:21</summary>

## Changelog for v1.2.410

client/modules/alerts.lua: Staff alerts configurable in game (#50) by jumalley

client/modules/settings/config_menu.lua: Staff alerts configurable in game (#50) by jumalley

config/config.lua: Staff alerts configurable in game (#50) by jumalley

defaults/config/config.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/docs-pages.js: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/config.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/detect.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/garages.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/hooks.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/hrs_airdrop.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/indexes.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/options.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/peds.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/perms.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/weapons.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/config/webhooks.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/locales/en.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/locales/fr.lua: Staff alerts configurable in game (#50) by jumalley

demo/public/source/manifest.json: Staff alerts configurable in game (#50) by jumalley

locales/en.lua: Staff alerts configurable in game (#50) by jumalley

locales/fr.lua: Staff alerts configurable in game (#50) by jumalley

server/functions.lua: Staff alerts configurable in game (#50) by jumalley

server/modules/alerts.lua: Staff alerts configurable in game (#50) by jumalley

server/modules/reports.lua: Staff alerts configurable in game (#50) by jumalley

server/modules/uniqueid.lua: Staff alerts configurable in game (#50) by jumalley

shared/settings_schema.lua: Staff alerts configurable in game (#50) by jumalley



</details>

<details>
<summary><strong>v1.2.411</strong> – 2026-11-03 11:33</summary>

## Changelog for v1.2.411

client/modules/build.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

client/modules/coords.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

client/modules/devtools.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

client/modules/keyboard.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

client/modules/settings/preferences.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

client/utils.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/site-data.js: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

locales/en.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley

locales/fr.lua: Keyboard layouts, real key names and custom keybinds; fix the options menu grade check (#51) by jumalley



</details>

<details>
<summary><strong>v1.2.412</strong> – 2026-11-03 11:59</summary>

## Changelog for v1.2.412

client/modules/onlineplayers.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

config/cfg/server.cfg.example: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

config/config.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

defaults/config/config.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/guides.js: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/cfg/server.cfg.example: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/config.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/detect.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/garages.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/hooks.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/hrs_airdrop.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/indexes.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/options.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/peds.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/perms.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/weapons.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/config/webhooks.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/locales/en.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/locales/fr.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

demo/public/source/manifest.json: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

locales/en.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

locales/fr.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

server/modules/discord_avatar.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley

shared/settings_schema.lua: Discord avatars in the players list; players list tolerates group tables (#52) by jumalley



</details>

<details>
<summary><strong>v1.2.413</strong> – 2026-11-03 15:41</summary>

## Changelog for v1.2.413

client/functions.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_01_selection.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_02_locations.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_03_vehicle_info.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_04_groups_animations.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_05_vehicle_actions.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_06_player_status.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_07_permissions.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_08_appearance.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_09_health_nearby.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_10_entities.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/functions_11_actions.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

client/modules/logs/death.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/integrations.js: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

demo/public/assets/js/menus-core.js: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

demo/public/assets/js/menus-settings.js: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/custom/ambulance/wasabi_ambulance.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/custom/screenshot/screenshot.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/custom/voice/saltychat.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/01_locations_favorites.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/02_players_groups.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/03_database.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/04_player_lists.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/05_clothing.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/06_preferences.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/07_world_tools.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/08_money_entities.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/09_appearance_zombie.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/10_cfg_health_modes.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/callbacks/11_presets_spectate.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/menu_tables.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/needs.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/permissions.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/settings/cfg.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/modules/vehicle_extras.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley

server/security/policy.lua: Split client/functions.lua and server callbacks by topic; deaths from the game event (#53) by jumalley



</details>

<details>
<summary><strong>v1.2.414</strong> – 2026-11-04 06:26</summary>

## Changelog for v1.2.414

client/modules/diagnostics.lua: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog and version by github-actions[bot]

demo/public/assets/js/commands-data.js: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley

demo/public/assets/js/config.js: Site: Buy buttons point to the Tebex store (#54) by jumalley

demo/public/assets/js/guides.js: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley

locales/en.lua: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley

locales/fr.lua: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley

server/modules/diagnostics.lua: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley

server/security/policy.lua: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley

shared/logger.lua: Bug report (/adminbug) and client debug mode (/admindebug) (#55) by jumalley



</details>

<details>
<summary><strong>v1.2.415</strong> – 2026-11-17 18:46</summary>

## Changelog for v1.2.415

client/modules/diagnostics.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

client/modules/settings/config_menu.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

client/modules/showdata/general.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

config/cfg/server.cfg.example: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

config/perms.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

defaults/config/perms.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/assets/data/changelog.json: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/assets/js/app.js: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/assets/js/docs-pages.js: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/assets/js/guides.js: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/assets/js/sql-data.js: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/index.html: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/source/config/cfg/server.cfg.example: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/source/config/config.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/detect.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/garages.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/hooks.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/hrs_airdrop.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/indexes.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/options.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/peds.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/perms.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/source/config/weapons.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/config/webhooks.lua: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/public/source/locales/en.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/source/locales/fr.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/public/source/manifest.json: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

demo/server.js: Site follows every release: live changelog / version and regenerated site data (#56) by jumalley

demo/tools/build_sql.py: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

locales/en.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

locales/fr.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

server/database.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

server/modules/diagnostics.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

server/modules/discord_grades.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

shared/autoconfig/defaults.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

shared/settings_schema.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

sql/adminmenu.sql: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/alerts.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/avatar.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/commands.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/config_menu.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/config_update.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/death.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/diag.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/discord_grades.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/keyboard.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/run.sh: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/settings.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley

tests/store.lua: Database docs and fixes, regression tests in CI, game builds, staff grades from Discord roles (#57) by jumalley



</details>

<details>
<summary><strong>v1.2.416</strong> – 2026-11-17 19:10</summary>

## Changelog for v1.2.416

client/modules/settings/preferences.lua: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

client/ui/bridge.lua: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

demo/Dockerfile: Site: admin area with 2FA, visit stats and health (#58) by jumalley

demo/admin/api.js: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/auth.js: Site: admin area with 2FA, visit stats and health (#58) by jumalley

demo/admin/db.js: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/setup.js: Site: admin area with 2FA, visit stats and health (#58) by jumalley

demo/admin/support/index.html: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/support/support.css: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/support/support.js: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/tickets.js: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/ui/admin.css: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/ui/admin.js: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/admin/ui/index.html: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/package-lock.json: Site: admin area with 2FA, visit stats and health (#58) by jumalley

demo/package.json: Site: admin area with 2FA, visit stats and health (#58) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Site: admin area with 2FA, visit stats and health (#58) by jumalley

demo/public/assets/js/docs-pages.js: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

demo/public/assets/js/guides.js: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/public/index.html: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/server.js: Site: support tickets (bugs, questions, purchases, integrations) (#59) by jumalley

html/index.html: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

html/ui.css: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

html/ui.js: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

locales/en.lua: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

locales/fr.lua: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley

tests/ui_bridge.lua: Hybrid interface: each staff member picks ox_lib or the NUI panel (#60) by jumalley



</details>

<details>
<summary><strong>v1.2.417</strong> – 2026-11-17 19:29</summary>

## Changelog for v1.2.417

client/ui/bridge.lua: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/fr.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/manifest.json: Demo: update changelog, version and site data by github-actions[bot]

html/index.html: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/ui.css: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/ui.js: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/vendor/fontawesome/LICENSE.txt: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/vendor/fontawesome/css/all.min.css: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/vendor/fontawesome/webfonts/fa-brands-400.woff2: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/vendor/fontawesome/webfonts/fa-regular-400.woff2: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/vendor/fontawesome/webfonts/fa-solid-900.woff2: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

html/vendor/fontawesome/webfonts/fa-v4compatibility.woff2: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley

tests/ui_bridge.lua: NUI panel: instant long lists, bundled icons, spinner while an action runs (#61) by jumalley



</details>

<details>
<summary><strong>v1.2.419</strong> – 2026-11-17 21:07</summary>

## Changelog for v1.2.419

client/ui/web.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

config/perms.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

defaults/config/perms.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/commands-data.js: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Web panel served by the resource (like txAdmin) (#63) by jumalley

demo/public/assets/js/perms-data.js: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/fr.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/manifest.json: Demo: update changelog, version and site data by github-actions[bot]

demo/tools/build_sql.py: Web panel served by the resource (like txAdmin) (#63) by jumalley

locales/en.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

locales/fr.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

server/database.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

server/modules/live_console.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

server/web/api.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

server/web/auth.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

server/web/crypto.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

server/web/http.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

tests/lib/json.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

tests/lib/webmock.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

tests/web_panel.lua: Web panel served by the resource (like txAdmin) (#63) by jumalley

web/app.css: Web panel served by the resource (like txAdmin) (#63) by jumalley

web/app.js: Web panel served by the resource (like txAdmin) (#63) by jumalley

web/index.html: Web panel served by the resource (like txAdmin) (#63) by jumalley



</details>

<details>
<summary><strong>v1.2.420</strong> – 2026-11-18 07:24</summary>

## Changelog for v1.2.420

config/perms.lua: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

defaults/config/perms.lua: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

demo/Dockerfile: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

demo/public/assets/js/app.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

demo/public/assets/js/docs-pages.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

demo/public/assets/js/oxlib.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

demo/public/assets/js/perms-data.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

demo/public/assets/js/site-data.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

demo/server.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/auth.go: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/config.go: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/go.mod: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/go.sum: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/launcher_test.go: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/main.go: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/server.go: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/ui/app.css: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/ui/app.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/ui/index.html: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

launcher/web.go: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

locales/en.lua: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

locales/fr.lua: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

railway.json: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

server/web/api.lua: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

tests/lib/webmock.lua: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

tests/web_panel.lua: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

web/app.css: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

web/app.js: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley

web/index.html: Start a stopped server from the web: txAdmin integration + adminmenu launcher (#64) by jumalley



</details>

<details>
<summary><strong>v1.2.421</strong> – 2026-11-18 18:44</summary>

## Changelog for v1.2.421

server/web/auth.lua: Test server on GitHub Actions: a real FiveM server, tested end to end (#65) by jumalley

tests/lib/webmock.lua: Test server on GitHub Actions: a real FiveM server, tested end to end (#65) by jumalley

tests/server/e2e.js: Test server on GitHub Actions: a real FiveM server, tested end to end (#65) by jumalley

tests/web_panel.lua: Test server on GitHub Actions: a real FiveM server, tested end to end (#65) by jumalley



</details>

<details>
<summary><strong>v1.2.422</strong> – 2026-11-18 19:48</summary>

## Changelog for v1.2.422

config/cfg/adminmenu_main_perms.cfg: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/Dockerfile: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/admin/paneldemo/demo-api.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/admin/paneldemo/demo-launcher.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/css/style.css: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/js/app.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/js/config.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/js/docs-pages.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/js/fxconsole.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/js/guides.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/js/i18n.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/assets/js/videoplayer.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/public/index.html: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

demo/server.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/archive_test.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/console_other.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/console_windows.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/find_test.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/go.mod: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/go.sum: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/launcher_test.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/main.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/recipe.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/recipe_test.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/server.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/testserver.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

launcher/web.go: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

railway.json: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

server/database.lua: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

server/modules/live_console.lua: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

server/startup_manager.lua: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

tests/server/e2e.js: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

tests/web_panel.lua: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

testserver/.gitignore: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley

testserver/start-test-server.bat: Node 24 workflows, resource command rights, Windows local test server (#66) by jumalley



</details>

<details>
<summary><strong>v1.2.423</strong> – 2026-11-18 20:10</summary>

## Changelog for v1.2.423

demo/Dockerfile: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

demo/public/assets/js/commands-data.js: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

demo/public/assets/js/fxconsole.js: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

demo/public/assets/js/guides.js: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

demo/public/assets/js/i18n.js: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

demo/server.js: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

demo/tools/build_commands.py: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

server/command_registry.lua: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley

tests/commands.lua: adminmenu_commands filter; site console shows the real menu commands (#67) by jumalley



</details>

<details>
<summary><strong>v1.2.424</strong> – 2026-11-19 18:26</summary>

## Changelog for v1.2.424

demo/public/assets/js/app.js: Startup console: one line per step, nothing printed twice (#68) by jumalley

demo/public/assets/js/guides.js: Startup console: one line per step, nothing printed twice (#68) by jumalley

demo/public/assets/js/i18n.js: Startup console: one line per step, nothing printed twice (#68) by jumalley

server/database.lua: Startup console: one line per step, nothing printed twice (#68) by jumalley

server/modules/settings/config_update.lua: Startup console: one line per step, nothing printed twice (#68) by jumalley

server/startup_manager.lua: Startup console: one line per step, nothing printed twice (#68) by jumalley

shared/logger.lua: Startup console: one line per step, nothing printed twice (#68) by jumalley

tests/config_update.lua: Startup console: one line per step, nothing printed twice (#68) by jumalley

tests/startup.lua: Startup console: one line per step, nothing printed twice (#68) by jumalley



</details>

<details>
<summary><strong>v1.2.427</strong> – 2026-12-24 21:52</summary>

## Changelog for v1.2.427

client/custom/crew/hrs_crew.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/functions_01_selection.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/functions_03_vehicle_info.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/functions_04_groups_animations.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/adminduty/entity_debug.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/callbacks.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/integrations/crew.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/jail.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/offlineplayers.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/ped_preview.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/settings/admins.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/settings/main.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/showdata/crew.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/showdata/manage.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/showdata/sanctions.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

client/modules/showdata/troll.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

config/config.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

config/hrs_airdrop.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

config/options.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

config/perms.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

defaults/config/config.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

defaults/config/hrs_airdrop.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

defaults/config/options.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

defaults/config/perms.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/admin/paneldemo/demo-api.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/commands-data.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/docs-pages.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/docs.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/fr.generated.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/fr.manual.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/menus-player.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/menus-settings.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/mock.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/perms-data.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/site-data.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/assets/js/sql-data.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/source/config/config.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/source/locales/fr.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

demo/public/source/manifest.json: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

locales/en.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

locales/fr.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

missing.json: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/custom/crew/fallback.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/custom/crew/hrs_base_building.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/custom/crew/hrs_crew.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/custom/framework/esx.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/custom/framework/qb.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/database.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/events.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/functions.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/admins.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/callbacks/02_players_groups.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/callbacks/04_player_lists.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/callbacks/07_world_tools.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/callbacks/08_money_entities.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/callbacks/10_cfg_health_modes.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/callbacks/11_presets_spectate.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/commands.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/crew.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/discord.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/jail.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/oldqueue.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/permissions.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/player_records.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/prison.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/sanctions.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/settings/cfg.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/modules/vehiclemodifications.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/security/policy.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/web/api.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/web/players.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

server/web/roles.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

shared/autoconfig/defaults.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

sql/adminmenu.sql: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/admins.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/crew.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/identity.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/lib/sanctionsdb.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/lib/webmock.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/sanctions.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/web_connector.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

tests/web_panel.lua: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

web/app.css: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

web/app.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley

web/i18n.js: Unfinished features: crews, administrators, sanctions, jail, QBCore/Qbox lookups, unused code (#75) by jumalley



</details>

<details>
<summary><strong>v1.2.428</strong> – 2026-12-24 23:35</summary>

## Changelog for v1.2.428

client/modules/reports.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

client/modules/settings/main.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

client/modules/settings/staff_stats.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

client/modules/showdata/logs.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

client/modules/showdata/main.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

client/modules/showdata/manage.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

client/modules/showdata/notes.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

client/modules/showdata/sanctions.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

config/config.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

config/perms.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

defaults/config/config.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

defaults/config/perms.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/admin/paneldemo/demo-api.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/docs.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/fr.generated.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/fr.manual.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/guides.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/menus-core.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/menus-player.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/menus-settings.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/mock.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/perms-data.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/assets/js/sql-data.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/source/config/config.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/source/locales/fr.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/public/source/manifest.json: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

demo/tools/build_sql.py: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

locales/en.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

locales/fr.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/events.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/evidence.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/jail.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/logs/logs.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/menu_tables.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/notes.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/player_history.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/player_records.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/prison.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/reports.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/sanctions.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/modules/staff_stats.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/security/policy.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/web/api.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/web/players.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

server/web/roles.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

shared/settings_schema.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

sql/adminmenu.sql: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

tests/lib/minisql.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

tests/lib/webmock.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

tests/sanctions.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

tests/staff_tools.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

tests/web_connector.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

tests/web_panel.lua: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

web/app.css: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

web/app.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

web/i18n.js: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley

web/index.html: Staff notes, player history, report conversations, evidence, staff activity (#76) by jumalley



</details>

<details>
<summary><strong>v1.2.429</strong> – 2026-12-25 00:26</summary>

## Changelog for v1.2.429

client/modules/build.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

client/modules/main.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

client/modules/showdata/main.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

client/ui/bridge.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

client/ui/home.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/admin/paneldemo/demo-api.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/admin/paneldemo/demo-launcher.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/css/style.css: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/docs-pages.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/docs.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/fr.generated.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/fr.manual.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/guides.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/i18n.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/integrations.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/menus-core.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/menus-player.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/js/oxlib.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/assets/media/city.webp: Site: plain background behind the menus, NUI preview follows the language (#77) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/source/locales/fr.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/public/source/manifest.json: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/server.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

demo/tools/city.py: Site: plain background behind the menus, NUI preview follows the language (#77) by jumalley

html/console.css: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

html/index.html: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

html/ui.css: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

html/ui.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

locales/en.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

locales/fr.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

server/modules/overview.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

server/modules/staff_stats.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

server/security/policy.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

server/web/api.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

tests/lib/minisql.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

tests/lib/webmock.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

tests/server/e2e.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

tests/staff_tools.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

tests/ui_bridge.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

tests/web_panel.lua: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

web/app.css: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

web/app.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

web/i18n.js: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley

web/index.html: Clearer in-game and web panels, with the colours of the menu (#79) by jumalley



</details>

<details>
<summary><strong>v1.2.430</strong> – 2026-12-25 01:01</summary>

## Changelog for v1.2.430

client/custom/appearance/native_fallback.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/custom/inventory/admin_duty_stash.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/custom/target/ox_target.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/functions_01_selection.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/functions_04_groups_animations.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/functions_11_actions.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/adminduty/core.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/adminduty/hrs_integration.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/adminduty/pistol.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/adminduty/preferences.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/build.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/car.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/integrations/airdrop.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/integrations/doorlock_handlers.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/jail.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/keyboard.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/modes/spectate.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/object_gizmo.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/offlineplayers.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/onlineplayers.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/option_names.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/settings/modules.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/settings/permissions.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/settings/server.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/show.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/showdata/inventory.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/showdata/manage.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/showdata/miscs.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/showdata/permissions.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/staff_inventory.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/vehiclemodifications.lua: Short, clear names everywhere, in English and French (#80) by jumalley

client/modules/weapons.lua: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/commands-data.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/docs-pages.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/docs.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/fr.generated.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/fr.manual.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/fxconsole.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/guides.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/integrations.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/menus-core.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/menus-player.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/menus-settings.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/oxlib.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/assets/js/site-data.js: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/source/locales/fr.lua: Short, clear names everywhere, in English and French (#80) by jumalley

demo/public/source/manifest.json: Short, clear names everywhere, in English and French (#80) by jumalley

html/ui.js: Short, clear names everywhere, in English and French (#80) by jumalley

launcher/ui/app.js: Short, clear names everywhere, in English and French (#80) by jumalley

locales/en.lua: Short, clear names everywhere, in English and French (#80) by jumalley

locales/fr.lua: Short, clear names everywhere, in English and French (#80) by jumalley

tests/keyboard.lua: Short, clear names everywhere, in English and French (#80) by jumalley

tests/option_names.lua: Short, clear names everywhere, in English and French (#80) by jumalley

web/i18n.js: Short, clear names everywhere, in English and French (#80) by jumalley



</details>

<details>
<summary><strong>v1.2.431</strong> – 2026-12-25 01:26</summary>

## Changelog for v1.2.431

client/modules/reports.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

client/modules/settings/config_menu.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

client/modules/settings/staff_stats.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

client/ui/home.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

client/ui/reports.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

config/cfg/server.cfg.example: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

config/config.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

config/perms.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

config/webhooks.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/Dockerfile: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/admin/paneldemo/demo-api.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/css/style.css: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/docs-pages.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/docs.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/fr.generated.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/fr.manual.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/guides.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/menus-core.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/menus-reports.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/menus-settings.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/mock.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/oxlib.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/reports-strings.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/site-data.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/assets/js/sql-data.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/index.html: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/source/config/cfg/server.cfg.example: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/source/config/config.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/source/locales/en.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/source/locales/fr.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/public/source/manifest.json: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/server.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/tools/build_i18n.py: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

demo/tools/build_sql.py: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

html/index.html: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

html/reports.css: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

html/reports.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

html/ui.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

locales/en.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

locales/fr.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/modules/alerts.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/modules/diagnostics.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/modules/logs/webhooks.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/modules/menu_tables.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/modules/reports.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/modules/staff_stats.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/security/policy.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

server/web/players.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

shared/reports.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

shared/settings_schema.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

sql/adminmenu.sql: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

tests/config_update.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

tests/lib/minisql.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

tests/lib/webmock.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

tests/reports_menu.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

tests/staff_tools.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

tests/web_connector.lua: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

web/app.css: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

web/app.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

web/i18n.js: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley

web/index.html: Reports: chat window, one-click reports, staff-only messages, tags, timeline (#81) by jumalley



</details>

<details>
<summary><strong>v1.2.432</strong> – 2026-12-25 01:35</summary>

## Changelog for v1.2.432

client/modules/item_history.lua: Real pictures and bars instead of text (#82) by jumalley

client/modules/onlineplayers.lua: Real pictures and bars instead of text (#82) by jumalley

client/modules/owned_vehicles.lua: Real pictures and bars instead of text (#82) by jumalley

client/modules/reports.lua: Real pictures and bars instead of text (#82) by jumalley

client/modules/showdata/inventory.lua: Real pictures and bars instead of text (#82) by jumalley

client/modules/showdata/main.lua: Real pictures and bars instead of text (#82) by jumalley

client/modules/showdata/vehicles.lua: Real pictures and bars instead of text (#82) by jumalley

client/modules/weapons.lua: Real pictures and bars instead of text (#82) by jumalley

client/ui/bridge.lua: Real pictures and bars instead of text (#82) by jumalley

client/ui/reports.lua: Real pictures and bars instead of text (#82) by jumalley

config/config.lua: Real pictures and bars instead of text (#82) by jumalley

demo/admin/paneldemo/demo-api.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/js/fr.generated.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/js/menus-core.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/js/menus-player.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/js/menus-reports.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/js/mock.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/js/oxlib.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/assets/js/reports-strings.js: Real pictures and bars instead of text (#82) by jumalley

demo/public/index.html: Real pictures and bars instead of text (#82) by jumalley

demo/public/source/config/config.lua: Real pictures and bars instead of text (#82) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Real pictures and bars instead of text (#82) by jumalley

demo/public/source/locales/fr.lua: Real pictures and bars instead of text (#82) by jumalley

demo/public/source/manifest.json: Real pictures and bars instead of text (#82) by jumalley

demo/server.js: Real pictures and bars instead of text (#82) by jumalley

html/index.html: Real pictures and bars instead of text (#82) by jumalley

html/reports.css: Real pictures and bars instead of text (#82) by jumalley

html/reports.js: Real pictures and bars instead of text (#82) by jumalley

html/ui.css: Real pictures and bars instead of text (#82) by jumalley

html/ui.js: Real pictures and bars instead of text (#82) by jumalley

locales/en.lua: Real pictures and bars instead of text (#82) by jumalley

locales/fr.lua: Real pictures and bars instead of text (#82) by jumalley

server/modules/player_records.lua: Real pictures and bars instead of text (#82) by jumalley

server/modules/reports.lua: Real pictures and bars instead of text (#82) by jumalley

server/web/http.lua: Real pictures and bars instead of text (#82) by jumalley

server/web/players.lua: Real pictures and bars instead of text (#82) by jumalley

shared/images.lua: Real pictures and bars instead of text (#82) by jumalley

shared/vehicle_models.lua: Real pictures and bars instead of text (#82) by jumalley

tests/images.lua: Real pictures and bars instead of text (#82) by jumalley

tests/lib/webmock.lua: Real pictures and bars instead of text (#82) by jumalley

tests/reports_menu.lua: Real pictures and bars instead of text (#82) by jumalley

tests/server/e2e.js: Real pictures and bars instead of text (#82) by jumalley

tests/staff_tools.lua: Real pictures and bars instead of text (#82) by jumalley

tests/web_panel.lua: Real pictures and bars instead of text (#82) by jumalley

web/app.css: Real pictures and bars instead of text (#82) by jumalley

web/app.js: Real pictures and bars instead of text (#82) by jumalley

web/i18n.js: Real pictures and bars instead of text (#82) by jumalley



</details>

<details>
<summary><strong>v1.2.433</strong> – 2026-12-25 10:50</summary>

## Changelog for v1.2.433

client/modules/catalogue.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

client/modules/main.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

client/modules/pictures.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

client/modules/shells.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

client/modules/studio.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

client/modules/weapons.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

client/modules/wiki.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

client/ui/bridge.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

config/config.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

config/perms.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/Dockerfile: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/admin/paneldemo/demo-api.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/catalogue-data.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/docs-pages.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/docs.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/fr.generated.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/fr.manual.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/media.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/menus-catalogue.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/menus-core.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/oxlib.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/assets/js/perms-data.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/index.html: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/source/config/config.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/source/locales/fr.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/public/source/manifest.json: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/server.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

demo/tools/build_catalogue.py: Catalogue of the server, own pictures and photo studio (#83) by jumalley

html/index.html: Catalogue of the server, own pictures and photo studio (#83) by jumalley

html/studio.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

html/ui.css: Catalogue of the server, own pictures and photo studio (#83) by jumalley

html/ui.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

images/items/README.txt: Catalogue of the server, own pictures and photo studio (#83) by jumalley

images/objects/README.txt: Catalogue of the server, own pictures and photo studio (#83) by jumalley

images/peds/README.txt: Catalogue of the server, own pictures and photo studio (#83) by jumalley

images/shells/README.txt: Catalogue of the server, own pictures and photo studio (#83) by jumalley

images/vehicles/README.txt: Catalogue of the server, own pictures and photo studio (#83) by jumalley

images/weapons/README.txt: Catalogue of the server, own pictures and photo studio (#83) by jumalley

locales/en.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

locales/fr.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/custom/inventory/jaksam.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/data/objects.txt: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/modules/catalogue.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/modules/pictures.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/security/policy.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/web/api.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/web/catalogue.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/web/http.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

server/web/roles.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

shared/catalogue.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

shared/images.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

shared/ped_models.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

shared/vehicle_models.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

shared/weapon_models.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

tests/catalogue.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

tests/catalogue_menu.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

tests/images.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

tests/lib/webmock.lua: Catalogue of the server, own pictures and photo studio (#83) by jumalley

tests/server/e2e.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

tests/server/studio.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

web/app.css: Catalogue of the server, own pictures and photo studio (#83) by jumalley

web/app.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

web/i18n.js: Catalogue of the server, own pictures and photo studio (#83) by jumalley

web/index.html: Catalogue of the server, own pictures and photo studio (#83) by jumalley



</details>

<details>
<summary><strong>v1.2.434</strong> – 2026-12-25 11:45</summary>

## Changelog for v1.2.434

client/custom/voice/mumble-voip.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/custom/voice/pma-voice.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/custom/voice/saltychat.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/functions_02_locations.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/adminduty/pistol.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/build.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/callbacks.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/catalogue.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/main.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/onlineplayers.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/ped_preview.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/appearance.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/health.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/inventory.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/main.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/manage.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/mute.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/tags.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/showdata/voice.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/tracking/attendance.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/tracking/economy.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/tracking/files.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/tracking/jobs.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/tracking/main.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/modules/tracking/voice.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

client/ui/bridge.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

config/config.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

config/detect.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

config/perms.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/admin/paneldemo/demo-api.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/docs-pages.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/docs.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/fr.generated.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/fr.manual.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/integrations.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/media.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/menus-core.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/menus-player.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/menus-settings.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/menus-tracking.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/oxlib.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/perms-data.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/sql-data.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/assets/js/tracking-strings.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/index.html: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/source/config/config.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/source/config/detect.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/source/locales/fr.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/public/source/manifest.json: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/tools/build_i18n.py: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

demo/tools/build_sql.py: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

html/ui.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

images/map/README.txt: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

locales/en.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

locales/fr.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/files/watch.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/alerts.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/attendance.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/callbacks/04_player_lists.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/callbacks/07_world_tools.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/economy.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/file_changes.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/job_config.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/live_map.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/menu_tables.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/notes.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/pictures.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/player_history.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/player_records.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/society.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/tags.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/modules/voice_mutes.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/security/policy.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/web/api.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/web/players.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/web/roles.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

server/web/tracking.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

shared/images.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

shared/settings_schema.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

sql/adminmenu.sql: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/icons.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/lib/icons.txt: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/lib/minisql.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/lib/realsql.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/lib/webmock.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/live_map.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/server/e2e.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/server/watch.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/sql/run.sh: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/sql/tracking.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/tracking_menu.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/ui_bridge.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

tests/web_connector.lua: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

web/app.css: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

web/app.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

web/i18n.js: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley

web/index.html: Server tracking, live map, and icons of the ox_lib menus (#84) by jumalley



</details>

<details>
<summary><strong>v1.2.435</strong> – 2026-12-25 11:55</summary>

## Changelog for v1.2.435

client/modules/live_map.lua: Live map in 3D (#85) by jumalley

config/config.lua: Live map in 3D (#85) by jumalley

demo/admin/paneldemo/demo-api.js: Live map in 3D (#85) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Live map in 3D (#85) by jumalley

demo/public/index.html: Live map in 3D (#85) by jumalley

demo/public/source/config/config.lua: Live map in 3D (#85) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/manifest.json: Live map in 3D (#85) by jumalley

demo/server.js: Live map in 3D (#85) by jumalley

server/modules/live_map.lua: Live map in 3D (#85) by jumalley

server/security/policy.lua: Live map in 3D (#85) by jumalley

server/web/tracking.lua: Live map in 3D (#85) by jumalley

tests/live_map.lua: Live map in 3D (#85) by jumalley

tests/server/e2e.js: Live map in 3D (#85) by jumalley

tests/web_connector.lua: Live map in 3D (#85) by jumalley

tests/web_panel.lua: Live map in 3D (#85) by jumalley

web/app.css: Live map in 3D (#85) by jumalley

web/app.js: Live map in 3D (#85) by jumalley

web/i18n.js: Live map in 3D (#85) by jumalley

web/index.html: Live map in 3D (#85) by jumalley

web/map3d.js: Live map in 3D (#85) by jumalley



</details>

<details>
<summary><strong>v1.2.436</strong> – 2026-12-25 12:22</summary>

## Changelog for v1.2.436

demo/admin/paneldemo/demo-api.js: Live map: realistic rendering (#86) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

web/app.css: Live map: realistic rendering (#86) by jumalley

web/app.js: Live map: realistic rendering (#86) by jumalley

web/map3d.js: Live map: realistic rendering (#86) by jumalley



</details>

<details>
<summary><strong>v1.2.437</strong> – 2026-12-25 12:30</summary>

## Changelog for v1.2.437

client/modules/catalogue.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

client/modules/studio.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

config/config.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/admin/paneldemo/demo-api.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/catalogue-data.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/assets/js/docs-pages.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/assets/js/menus-catalogue.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/index.html: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/source/config/config.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/source/locales/fr.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

demo/public/source/manifest.json: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

html/studio.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

images/map/README.txt: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

locales/en.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

locales/fr.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

server/modules/live_map.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

tests/catalogue_menu.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

tests/live_map.lua: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

tests/server/studio.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

web/app.css: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

web/app.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

web/i18n.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley

web/map3d.js: Live map: real plan in 2D, map photographed from the sky in game (#87) by jumalley



</details>

<details>
<summary><strong>v1.2.438</strong> – 2026-12-25 12:43</summary>

## Changelog for v1.2.438

config/config.lua: Live map: 3D model of the map from another resource (#88) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Live map: 3D model of the map from another resource (#88) by jumalley

demo/public/index.html: Live map: 3D model of the map from another resource (#88) by jumalley

demo/public/source/config/config.lua: Live map: 3D model of the map from another resource (#88) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/manifest.json: Live map: 3D model of the map from another resource (#88) by jumalley

server/modules/live_map.lua: Live map: 3D model of the map from another resource (#88) by jumalley

server/web/http.lua: Live map: 3D model of the map from another resource (#88) by jumalley

server/web/map_model.lua: Live map: 3D model of the map from another resource (#88) by jumalley

tests/lib/webmock.lua: Live map: 3D model of the map from another resource (#88) by jumalley

tests/server/e2e.js: Live map: 3D model of the map from another resource (#88) by jumalley

tests/web_panel.lua: Live map: 3D model of the map from another resource (#88) by jumalley

web/app.js: Live map: 3D model of the map from another resource (#88) by jumalley

web/i18n.js: Live map: 3D model of the map from another resource (#88) by jumalley

web/map3d-model.js: Live map: 3D model of the map from another resource (#88) by jumalley

web/map3d.js: Live map: 3D model of the map from another resource (#88) by jumalley



</details>

<details>
<summary><strong>v1.2.439</strong> – 2026-12-25 13:00</summary>

## Changelog for v1.2.439

config/config.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

demo/admin/paneldemo/demo-api.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

demo/public/index.html: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

demo/public/source/config/config.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/manifest.json: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

demo/server.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

server/modules/live_map.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

server/web/http.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

server/web/map_model.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

server/web/roles.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

server/web/tracking.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

tests/live_map.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

tests/server/e2e.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

tests/web_connector.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

tests/web_panel.lua: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

web/app.css: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

web/app.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

web/i18n.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

web/index.html: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

web/map3d.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

web/three-lib.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley

web/zones.js: Live map: the GTA V map by satellite and in 3D (three.js), zones (#89) by jumalley



</details>

<details>
<summary><strong>v1.2.440</strong> – 2026-12-27 14:48</summary>

## Changelog for v1.2.440

client/modules/dev/zones.lua: Live map: its past, and zones that act (#90) by jumalley

client/modules/zone_rules.lua: Live map: its past, and zones that act (#90) by jumalley

config/config.lua: Live map: its past, and zones that act (#90) by jumalley

demo/admin/paneldemo/demo-api.js: Live map: its past, and zones that act (#90) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Live map: its past, and zones that act (#90) by jumalley

demo/public/assets/js/sql-data.js: Live map: its past, and zones that act (#90) by jumalley

demo/public/index.html: Live map: its past, and zones that act (#90) by jumalley

demo/public/source/config/config.lua: Live map: its past, and zones that act (#90) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Live map: its past, and zones that act (#90) by jumalley

demo/public/source/locales/fr.lua: Live map: its past, and zones that act (#90) by jumalley

demo/public/source/manifest.json: Live map: its past, and zones that act (#90) by jumalley

demo/server.js: Live map: its past, and zones that act (#90) by jumalley

demo/tools/build_sql.py: Live map: its past, and zones that act (#90) by jumalley

locales/en.lua: Live map: its past, and zones that act (#90) by jumalley

locales/fr.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/alerts.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/dev/zones.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/file_changes.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/job_config.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/live_map.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/map_history.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/menu_tables.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/player_history.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/reports.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/sanctions.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/tags.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/voice_mutes.lua: Live map: its past, and zones that act (#90) by jumalley

server/modules/zone_rules.lua: Live map: its past, and zones that act (#90) by jumalley

server/security/policy.lua: Live map: its past, and zones that act (#90) by jumalley

server/web/tracking.lua: Live map: its past, and zones that act (#90) by jumalley

shared/settings_schema.lua: Live map: its past, and zones that act (#90) by jumalley

sql/adminmenu.sql: Live map: its past, and zones that act (#90) by jumalley

tests/map_history.lua: Live map: its past, and zones that act (#90) by jumalley

tests/server/e2e.js: Live map: its past, and zones that act (#90) by jumalley

tests/sql/tracking.lua: Live map: its past, and zones that act (#90) by jumalley

tests/staff_tools.lua: Live map: its past, and zones that act (#90) by jumalley

tests/web_connector.lua: Live map: its past, and zones that act (#90) by jumalley

tests/zone_rules.lua: Live map: its past, and zones that act (#90) by jumalley

testserver/checklist.html: Live map: its past, and zones that act (#90) by jumalley

testserver/start-test-server.bat: Live map: its past, and zones that act (#90) by jumalley

web/app.css: Live map: its past, and zones that act (#90) by jumalley

web/app.js: Live map: its past, and zones that act (#90) by jumalley

web/i18n.js: Live map: its past, and zones that act (#90) by jumalley

web/index.html: Live map: its past, and zones that act (#90) by jumalley

web/map-past.js: Live map: its past, and zones that act (#90) by jumalley

web/zones.js: Live map: its past, and zones that act (#90) by jumalley



</details>

<details>
<summary><strong>v1.2.441</strong> – 2026-12-27 14:54</summary>

## Changelog for v1.2.441

config/config.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/admin/paneldemo/demo-api.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/public/assets/js/sql-data.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/public/index.html: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/public/source/config/config.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/public/source/locales/fr.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/public/source/manifest.json: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/server.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

demo/tools/build_sql.py: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

locales/en.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

locales/fr.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/modules/alerts.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/modules/appeals.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/modules/menu_tables.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/modules/overview.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/modules/queue.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/modules/sanctions.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/security/policy.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/web/api.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/web/appeals.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

server/web/http.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

shared/settings_schema.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

sql/adminmenu.sql: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

tests/appeals.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

tests/lib/webmock.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

tests/sanctions.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

tests/server/e2e.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

tests/sql/tracking.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

tests/staff_tools.lua: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

testserver/checklist.html: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

web/app.css: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

web/app.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

web/appeal.html: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

web/appeal.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

web/i18n.js: Ban appeals: a page for the player, answers from the panel (#91) by jumalley

web/index.html: Ban appeals: a page for the player, answers from the panel (#91) by jumalley



</details>

<details>
<summary><strong>v1.2.442</strong> – 2026-12-27 15:01</summary>

## Changelog for v1.2.442

client/modules/onlineplayers.lua: Watched players: the staff is told when they connect (#92) by jumalley

client/modules/showdata/main.lua: Watched players: the staff is told when they connect (#92) by jumalley

client/modules/tracking/main.lua: Watched players: the staff is told when they connect (#92) by jumalley

client/modules/tracking/watch.lua: Watched players: the staff is told when they connect (#92) by jumalley

config/config.lua: Watched players: the staff is told when they connect (#92) by jumalley

config/perms.lua: Watched players: the staff is told when they connect (#92) by jumalley

demo/admin/paneldemo/demo-api.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/docs.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/media.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/menus-core.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/menus-player.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/menus-tracking.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/perms-data.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/sql-data.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/assets/js/tracking-strings.js: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/index.html: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/source/config/config.lua: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/source/locales/fr.lua: Watched players: the staff is told when they connect (#92) by jumalley

demo/public/source/manifest.json: Watched players: the staff is told when they connect (#92) by jumalley

demo/tools/build_i18n.py: Watched players: the staff is told when they connect (#92) by jumalley

demo/tools/build_sql.py: Watched players: the staff is told when they connect (#92) by jumalley

locales/en.lua: Watched players: the staff is told when they connect (#92) by jumalley

locales/fr.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/modules/alerts.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/modules/callbacks/04_player_lists.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/modules/menu_tables.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/modules/watchlist.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/security/policy.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/web/api.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/web/players.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/web/roles.lua: Watched players: the staff is told when they connect (#92) by jumalley

server/web/tracking.lua: Watched players: the staff is told when they connect (#92) by jumalley

shared/settings_schema.lua: Watched players: the staff is told when they connect (#92) by jumalley

sql/adminmenu.sql: Watched players: the staff is told when they connect (#92) by jumalley

tests/lib/webmock.lua: Watched players: the staff is told when they connect (#92) by jumalley

tests/sql/tracking.lua: Watched players: the staff is told when they connect (#92) by jumalley

tests/tracking_menu.lua: Watched players: the staff is told when they connect (#92) by jumalley

testserver/checklist.html: Watched players: the staff is told when they connect (#92) by jumalley

web/app.css: Watched players: the staff is told when they connect (#92) by jumalley

web/app.js: Watched players: the staff is told when they connect (#92) by jumalley

web/i18n.js: Watched players: the staff is told when they connect (#92) by jumalley

web/index.html: Watched players: the staff is told when they connect (#92) by jumalley



</details>

<details>
<summary><strong>v1.2.443</strong> – 2026-12-27 15:05</summary>

## Changelog for v1.2.443

client/modules/showdata/main.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

client/modules/tracking/main.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

client/modules/tracking/signals.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

config/config.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

config/perms.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/admin/paneldemo/demo-api.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/docs-pages.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/docs.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/media.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/menus-player.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/menus-tracking.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/perms-data.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/sql-data.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/assets/js/tracking-strings.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/index.html: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/source/config/config.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/source/config/perms.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/source/locales/en.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/source/locales/fr.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/public/source/manifest.json: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/tools/build_i18n.py: Suspicious signals: a score per player, the staff decides (#93) by jumalley

demo/tools/build_sql.py: Suspicious signals: a score per player, the staff decides (#93) by jumalley

locales/en.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

locales/fr.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/functions.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/modules/alerts.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/modules/economy.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/modules/menu_tables.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/modules/signals.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/security/policy.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/web/players.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/web/roles.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

server/web/tracking.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

shared/settings_schema.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

sql/adminmenu.sql: Suspicious signals: a score per player, the staff decides (#93) by jumalley

tests/lib/webmock.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

tests/sql/tracking.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

tests/tracking_menu.lua: Suspicious signals: a score per player, the staff decides (#93) by jumalley

testserver/checklist.html: Suspicious signals: a score per player, the staff decides (#93) by jumalley

web/app.css: Suspicious signals: a score per player, the staff decides (#93) by jumalley

web/app.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

web/i18n.js: Suspicious signals: a score per player, the staff decides (#93) by jumalley

web/index.html: Suspicious signals: a score per player, the staff decides (#93) by jumalley



</details>

<details>
<summary><strong>v1.2.444</strong> – 2026-12-27 15:14</summary>

## Changelog for v1.2.444

config/config.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/admin/paneldemo/demo-api.js: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/public/assets/js/sql-data.js: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/public/index.html: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/public/source/config/config.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/public/source/locales/fr.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/public/source/manifest.json: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/server.js: Notifications on phones and computers, web panel closed (#94) by jumalley

demo/tools/build_sql.py: Notifications on phones and computers, web panel closed (#94) by jumalley

locales/en.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

locales/fr.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

server/modules/alerts.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

server/modules/menu_tables.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

server/push/send.js: Notifications on phones and computers, web panel closed (#94) by jumalley

server/web/api.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

server/web/http.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

server/web/push.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

shared/settings_schema.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

sql/adminmenu.sql: Notifications on phones and computers, web panel closed (#94) by jumalley

tests/lib/webmock.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

tests/push.lua: Notifications on phones and computers, web panel closed (#94) by jumalley

tests/server/e2e.js: Notifications on phones and computers, web panel closed (#94) by jumalley

tests/server/push.js: Notifications on phones and computers, web panel closed (#94) by jumalley

testserver/checklist.html: Notifications on phones and computers, web panel closed (#94) by jumalley

web/app.css: Notifications on phones and computers, web panel closed (#94) by jumalley

web/app.js: Notifications on phones and computers, web panel closed (#94) by jumalley

web/i18n.js: Notifications on phones and computers, web panel closed (#94) by jumalley

web/icon-192.png: Notifications on phones and computers, web panel closed (#94) by jumalley

web/icon-512.png: Notifications on phones and computers, web panel closed (#94) by jumalley

web/icon-badge.png: Notifications on phones and computers, web panel closed (#94) by jumalley

web/index.html: Notifications on phones and computers, web panel closed (#94) by jumalley

web/manifest.webmanifest: Notifications on phones and computers, web panel closed (#94) by jumalley

web/sw.js: Notifications on phones and computers, web panel closed (#94) by jumalley



</details>

<details>
<summary><strong>v1.2.445</strong> – 2026-12-27 15:20</summary>

## Changelog for v1.2.445

client/modules/tracking/health.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

client/modules/tracking/main.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

config/config.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

config/perms.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/admin/paneldemo/demo-api.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/assets/js/docs.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/assets/js/media.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/assets/js/menus-tracking.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/assets/js/perms-data.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/assets/js/sql-data.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/assets/js/tracking-strings.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/index.html: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/source/config/config.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/source/locales/fr.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/public/source/manifest.json: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/tools/build_i18n.py: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

demo/tools/build_sql.py: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

launcher/recipe.go: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

launcher/recipe_test.go: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

launcher/testserver.go: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

locales/en.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

locales/fr.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/health/process.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/modules/alerts.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/modules/health.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/modules/menu_tables.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/security/policy.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/web/push.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/web/roles.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

server/web/tracking.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

shared/settings_schema.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

sql/adminmenu.sql: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

tests/lib/webmock.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

tests/server/e2e.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

tests/sql/tracking.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

tests/tracking_menu.lua: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

testserver/checklist.html: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

web/app.css: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

web/app.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

web/i18n.js: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley

web/index.html: Server health: slowdowns, memory and players, next to what changed (#95) by jumalley



</details>

<details>
<summary><strong>v1.2.446</strong> – 2026-12-27 15:36</summary>

## Changelog for v1.2.446

client/modules/settings/main.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

client/modules/settings/setup.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

config/perms.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/admin/paneldemo/demo-api.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/js/fxconsole.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/js/guides.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/js/media.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/js/menus-settings.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/js/perms-data.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/js/site-data.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/assets/js/tracking-strings.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/index.html: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/en.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/source/locales/fr.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/public/source/manifest.json: Installation check: what is missing, and the line that puts it right (#96) by jumalley

demo/tools/build_i18n.py: Installation check: what is missing, and the line that puts it right (#96) by jumalley

locales/en.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

locales/fr.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

server/modules/setup_check.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

server/security/policy.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

server/startup_manager.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

server/web/roles.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

server/web/tracking.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

tests/server/e2e.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

tests/setup_check.lua: Installation check: what is missing, and the line that puts it right (#96) by jumalley

testserver/checklist.html: Installation check: what is missing, and the line that puts it right (#96) by jumalley

web/app.css: Installation check: what is missing, and the line that puts it right (#96) by jumalley

web/app.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

web/i18n.js: Installation check: what is missing, and the line that puts it right (#96) by jumalley

web/index.html: Installation check: what is missing, and the line that puts it right (#96) by jumalley



</details>

<details>
<summary><strong>v1.2.447</strong> – 2026-12-27 15:59</summary>

## Changelog for v1.2.447

client/modules/settings/permissions.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

client/modules/showdata/permissions.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

client/utils.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

config/cfg/server.cfg.example: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

config/config.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

defaults/config/config.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/admin/paneldemo/demo-api.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/assets/js/fr.generated.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/assets/js/guides.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/assets/js/i18n.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/assets/js/site-data.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/index.html: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/config/cfg/server.cfg.example: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/config/config.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/locales/en.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/locales/es.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/locales/fr.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/locales/pt.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/public/source/manifest.json: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

demo/server.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

locales/de.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

locales/en.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

locales/es.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

locales/fr.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

locales/pt.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

server/utils.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

tests/language.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

tests/option_names.lua: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

tests/server/languages.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

web/app.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

web/appeal.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

web/i18n.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

web/index.html: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

web/lang-de.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

web/lang-es.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley

web/lang-pt.js: Spanish, German and Portuguese, in the game and in the web panel (#97) by jumalley



</details>

<details>
<summary><strong>v1.2.448</strong> – 2026-12-27 16:08</summary>

## Changelog for v1.2.448

demo/admin/paneldemo/demo-api.js: Live map: the places are read again every few seconds, smooth follow (#98) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/index.html: Live map: the places are read again every few seconds, smooth follow (#98) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

tests/server/e2e.js: Live map: the places are read again every few seconds, smooth follow (#98) by jumalley

web/app.js: Live map: the places are read again every few seconds, smooth follow (#98) by jumalley

web/map3d.js: Live map: the places are read again every few seconds, smooth follow (#98) by jumalley



</details>

<details>
<summary><strong>v1.2.449</strong> – 2026-12-27 16:41</summary>

## Changelog for v1.2.449

.gitignore: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

client/modules/reports.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

client/modules/settings/staff_stats.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

client/ui/bridge.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

client/ui/reports.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

config/config.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

defaults/config/config.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/admin/paneldemo/demo-api.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/docs-pages.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/docs.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/fr.generated.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/fr.manual.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/menus-reports.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/menus-settings.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/mock.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/oxlib.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/reports-strings.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/site-data.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/assets/js/sql-data.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/index.html: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/source/config/config.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/source/locales/en.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/source/locales/es.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/source/locales/fr.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/source/locales/pt.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/public/source/manifest.json: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

demo/tools/build_i18n.py: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

html/reports.css: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

html/reports.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

html/ui.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

locales/de.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

locales/en.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

locales/es.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

locales/fr.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

locales/pt.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

server/modules/menu_tables.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

server/modules/report_links.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

server/modules/reports.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

server/modules/staff_stats.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

server/modules/vehicles.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

server/security/policy.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

server/web/players.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

shared/settings_schema.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

sql/adminmenu.sql: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

tests/lib/minisql.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

tests/lib/webmock.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

tests/reports_menu.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

tests/staff_tools.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

tests/ui_bridge.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

tests/web_connector.lua: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

testserver/checklist.html: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

web/app.css: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

web/app.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

web/i18n.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

web/lang-de.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

web/lang-es.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley

web/lang-pt.js: Reports: quick actions on plates and players, staff ratings, ox_lib menus; one interface at a time in the preview (#99) by jumalley



</details>

<details>
<summary><strong>v1.2.450</strong> – 2026-12-27 19:45</summary>

## Changelog for v1.2.450

.github/actions/portal-upload/action.yml: Cfx.re Portal: upload the way the Portal accepts it since December (#102) by jumalley

.github/actions/portal-upload/portal.mjs: Cfx.re Portal: upload the way the Portal accepts it since December (#102) by jumalley

changelog.json: Security audit, and what’s new in the menu (#103) by jumalley

client/functions_09_health_nearby.lua: Security audit, and what’s new in the menu (#103) by jumalley

client/modules/main.lua: Security audit, and what’s new in the menu (#103) by jumalley

client/modules/news.lua: Security audit, and what’s new in the menu (#103) by jumalley

client/modules/tracking/appeals.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

client/modules/tracking/main.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

client/ui/bridge.lua: Security audit, and what’s new in the menu (#103) by jumalley

config/config.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

config/perms.lua: Security audit, and what’s new in the menu (#103) by jumalley

defaults/config/config.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

defaults/config/perms.lua: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/css/style.css: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

demo/public/assets/data/changelog.json: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/app.js: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/docs-pages.js: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/docs.js: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/fr.generated.js: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/guides.js: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

demo/public/assets/js/i18n.js: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/media.js: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

demo/public/assets/js/menus-appeals.js: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

demo/public/assets/js/menus-core.js: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/menus-tracking.js: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

demo/public/assets/js/oxlib.js: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/assets/js/tracking-strings.js: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

demo/public/index.html: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/source/locales/en.lua: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/source/locales/es.lua: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/source/locales/fr.lua: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/source/locales/pt.lua: Security audit, and what’s new in the menu (#103) by jumalley

demo/public/source/manifest.json: Security audit, and what’s new in the menu (#103) by jumalley

demo/tools/build_changelog.py: Security audit, and what’s new in the menu (#103) by jumalley

demo/tools/build_i18n.py: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

html/index.html: Security audit, and what’s new in the menu (#103) by jumalley

html/ui.css: Security audit, and what’s new in the menu (#103) by jumalley

html/ui.js: Security audit, and what’s new in the menu (#103) by jumalley

locales/de.lua: Security audit, and what’s new in the menu (#103) by jumalley

locales/en.lua: Security audit, and what’s new in the menu (#103) by jumalley

locales/es.lua: Security audit, and what’s new in the menu (#103) by jumalley

locales/fr.lua: Security audit, and what’s new in the menu (#103) by jumalley

locales/pt.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/command_registry.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/events.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/appeals.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

server/modules/callbacks/01_locations_favorites.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/callbacks/03_database.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/callbacks/07_world_tools.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/callbacks/10_cfg_health_modes.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/commands.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/commands_extra.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/inventory.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/jail.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/modes/ptfx.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/modes/spectate.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/news.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/player_history.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/player_records.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/queue.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

server/modules/report_links.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/sanctions.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/stinky_troll.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/voice_mutes.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/modules/wipe.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/security/guard.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/security/policy.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/security/rank.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/security/sql.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/security/targets.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/web/api.lua: Security audit, and what’s new in the menu (#103) by jumalley

server/web/connector.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/appeals.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

tests/commands.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/lib/minisql.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/lib/webmock.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/news.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/sanctions.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/security.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/security_entries.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/server/portal.js: Cfx.re Portal: upload the way the Portal accepts it since December (#102) by jumalley

tests/sql/tracking.lua: Security audit, and what’s new in the menu (#103) by jumalley

tests/tracking_menu.lua: Ban appeals from the connection screen, answered in game or from the panel (#100) by jumalley

tests/web_connector.lua: Security audit, and what’s new in the menu (#103) by jumalley

testserver/checklist.html: Security audit, and what’s new in the menu (#103) by jumalley

web/app.js: Security audit, and what’s new in the menu (#103) by jumalley

web/i18n.js: Security audit, and what’s new in the menu (#103) by jumalley

web/lang-de.js: Security audit, and what’s new in the menu (#103) by jumalley

web/lang-es.js: Security audit, and what’s new in the menu (#103) by jumalley

web/lang-pt.js: Security audit, and what’s new in the menu (#103) by jumalley



</details>

<details>
<summary><strong>v1.2.451</strong> – 2026-12-27 19:58</summary>

## Changelog for v1.2.451

changelog.json: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

client/functions_11_actions.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

client/modules/announce.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

client/modules/option_names.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

client/modules/options.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

client/utils.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

config/options.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

config/perms.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/data/changelog.json: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/app.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/docs.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/fr.generated.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/fr.manual.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/media.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/menus-core.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/menus-player.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/menus-settings.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/menus-world.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/assets/js/site-data.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/index.html: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/locales/en.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/locales/es.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/locales/fr.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/locales/pt.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

demo/public/source/manifest.json: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

locales/de.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

locales/en.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

locales/es.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

locales/fr.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

locales/pt.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

server/modules/announce.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

server/modules/callbacks/07_world_tools.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

server/modules/save_players.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

tests/announce_save.lua: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley

tests/server/demo_menus.js: The site shows the real menu; announcement tool; saving on every framework (#104) by jumalley



</details>

<details>
<summary><strong>v1.2.452</strong> – 2026-12-27 20:07</summary>

## Changelog for v1.2.452

.github/scripts/release_notes.py: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

changelog.json: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/custom/inventory/ox.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/functions_01_selection.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/functions_03_vehicle_info.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/functions_06_player_status.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/functions_10_entities.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/functions_11_actions.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/adminduty/core.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/adminduty/hrs_integration.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/integrations/doorlock_handlers.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/languages.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/modes/modes.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/modes/noclip.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/modes/utils.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/object_gizmo.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/showdata/inventory.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

client/modules/stinky_troll.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/index.html: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/source/locales/en.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/source/locales/es.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/source/locales/fr.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/source/locales/pt.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/public/source/manifest.json: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

demo/tools/build_readme.py: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

locales/de.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

locales/en.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

locales/es.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

locales/fr.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

locales/pt.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

server/database.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

server/functions.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

server/modules/crew.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

server/web/http.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

shared/settings_schema.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

tests/crew.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

tests/idle_cost.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

tests/modes.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

tests/server/docs.js: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley

tests/web_panel.lua: Lighter for the players, modes that really stop, documentation written from the code (#105) by jumalley



</details>

<details>
<summary><strong>v1.2.453</strong> – 2026-12-27 22:04</summary>

## Changelog for v1.2.453

changelog.json: New staff alerts for admins and developers (#106) by jumalley

client/modules/alerts.lua: New staff alerts for admins and developers (#106) by jumalley

client/modules/settings/config_menu.lua: New staff alerts for admins and developers (#106) by jumalley

client/modules/settings/preferences.lua: New staff alerts for admins and developers (#106) by jumalley

config/config.lua: New staff alerts for admins and developers (#106) by jumalley

demo/admin/paneldemo/demo-api.js: New staff alerts for admins and developers (#106) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: New staff alerts for admins and developers (#106) by jumalley

demo/public/assets/js/docs.js: New staff alerts for admins and developers (#106) by jumalley

demo/public/assets/js/fr.generated.js: New staff alerts for admins and developers (#106) by jumalley

demo/public/assets/js/fr.manual.js: New staff alerts for admins and developers (#106) by jumalley

demo/public/assets/js/menus-settings.js: New staff alerts for admins and developers (#106) by jumalley

demo/public/index.html: New staff alerts for admins and developers (#106) by jumalley

demo/public/source/config/config.lua: New staff alerts for admins and developers (#106) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: New staff alerts for admins and developers (#106) by jumalley

demo/public/source/locales/en.lua: New staff alerts for admins and developers (#106) by jumalley

demo/public/source/locales/es.lua: New staff alerts for admins and developers (#106) by jumalley

demo/public/source/locales/fr.lua: New staff alerts for admins and developers (#106) by jumalley

demo/public/source/locales/pt.lua: New staff alerts for admins and developers (#106) by jumalley

demo/public/source/manifest.json: New staff alerts for admins and developers (#106) by jumalley

locales/de.lua: New staff alerts for admins and developers (#106) by jumalley

locales/en.lua: New staff alerts for admins and developers (#106) by jumalley

locales/es.lua: New staff alerts for admins and developers (#106) by jumalley

locales/fr.lua: New staff alerts for admins and developers (#106) by jumalley

locales/pt.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/admins.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/alert_sources.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/alerts.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/callbacks/07_world_tools.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/callbacks/10_cfg_health_modes.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/discord_grades.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/file_changes.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/live_console.lua: New staff alerts for admins and developers (#106) by jumalley

server/modules/sanctions.lua: New staff alerts for admins and developers (#106) by jumalley

server/web/accounts.lua: New staff alerts for admins and developers (#106) by jumalley

server/web/auth.lua: New staff alerts for admins and developers (#106) by jumalley

server/web/push.lua: New staff alerts for admins and developers (#106) by jumalley

shared/alert_kinds.lua: New staff alerts for admins and developers (#106) by jumalley

shared/settings_schema.lua: New staff alerts for admins and developers (#106) by jumalley

tests/admins.lua: New staff alerts for admins and developers (#106) by jumalley

tests/alert_sources.lua: New staff alerts for admins and developers (#106) by jumalley

tests/alerts.lua: New staff alerts for admins and developers (#106) by jumalley

tests/config_menu.lua: New staff alerts for admins and developers (#106) by jumalley

tests/discord_grades.lua: New staff alerts for admins and developers (#106) by jumalley

tests/lib/webmock.lua: New staff alerts for admins and developers (#106) by jumalley

tests/live_console.lua: New staff alerts for admins and developers (#106) by jumalley

tests/sanctions.lua: New staff alerts for admins and developers (#106) by jumalley

tests/settings.lua: New staff alerts for admins and developers (#106) by jumalley

tests/store.lua: New staff alerts for admins and developers (#106) by jumalley

tests/web_connector.lua: New staff alerts for admins and developers (#106) by jumalley

web/app.js: New staff alerts for admins and developers (#106) by jumalley

web/i18n.js: New staff alerts for admins and developers (#106) by jumalley

web/lang-de.js: New staff alerts for admins and developers (#106) by jumalley

web/lang-es.js: New staff alerts for admins and developers (#106) by jumalley

web/lang-pt.js: New staff alerts for admins and developers (#106) by jumalley



</details>

<details>
<summary><strong>v1.2.454</strong> – 2026-12-27 22:33</summary>

## Changelog for v1.2.454

changelog.json: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

client/modules/settings/main.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

client/modules/showdata/manage.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

client/modules/showdata/permissions.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

client/modules/showdata/scale.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

config/config.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

config/perms.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/admin/paneldemo/demo-api.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/docs.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/fr.generated.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/media.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/menus-player.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/menus-scale.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/menus-settings.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/perms-data.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/sql-data.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/assets/js/tracking-strings.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/index.html: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/config/config.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/locales/en.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/locales/es.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/locales/fr.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/locales/pt.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/public/source/manifest.json: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/tools/build_i18n.py: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

demo/tools/build_sql.py: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

locales/de.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

locales/en.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

locales/es.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

locales/fr.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

locales/pt.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/modules/jail.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/modules/menu_tables.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/modules/player_records.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/modules/prison.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/modules/sanction_scale.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/modules/sanctions.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/modules/saved_lists.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/security/policy.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/web/roles.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

server/web/tracking.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

shared/settings_schema.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

sql/adminmenu.sql: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

tests/lib/minisql.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

tests/lib/webmock.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

tests/sanction_scale.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

tests/sanctions.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

tests/web_connector.lua: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

web/app.css: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

web/app.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

web/i18n.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

web/index.html: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

web/lang-de.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

web/lang-es.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley

web/lang-pt.js: Sanction scale: the next step proposed from what the player already had (#107) by jumalley



</details>

<details>
<summary><strong>v1.2.455</strong> – 2026-12-27 22:44</summary>

## Changelog for v1.2.455

changelog.json: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

client/modules/showdata/main.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

client/modules/showdata/permissions.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

client/modules/tracking/linked.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

config/config.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

config/perms.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/admin/paneldemo/demo-api.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/docs.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/fr.generated.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/media.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/menus-player.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/menus-settings.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/menus-tracking.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/perms-data.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/sql-data.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/assets/js/tracking-strings.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/config/config.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/locales/en.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/locales/es.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/locales/fr.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/locales/pt.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/public/source/manifest.json: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/tools/build_i18n.py: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

demo/tools/build_sql.py: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

locales/de.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

locales/en.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

locales/es.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

locales/fr.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

locales/pt.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

server/modules/linked_accounts.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

server/modules/menu_tables.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

server/modules/queue.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

server/security/policy.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

server/web/roles.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

server/web/tracking.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

shared/alert_kinds.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

shared/settings_schema.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

sql/adminmenu.sql: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

tests/lib/minisql.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

tests/lib/webmock.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

tests/linked_accounts.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

tests/web_connector.lua: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

web/app.css: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

web/app.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

web/i18n.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

web/lang-de.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

web/lang-es.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley

web/lang-pt.js: Double accounts: the staff is told when the PC of a banned account comes back (#108) by jumalley



</details>

<details>
<summary><strong>v1.2.456</strong> – 2026-12-27 22:50</summary>

## Changelog for v1.2.456

changelog.json: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

client/modules/option_names.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

client/modules/schedule.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

client/modules/showdata/permissions.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

client/modules/tracking/errors.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

client/modules/tracking/main.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

config/config.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

config/options.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

config/perms.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/admin/paneldemo/demo-api.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/docs.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/fr.generated.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/media.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/menus-core.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/menus-schedule.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/menus-tracking.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/perms-data.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/site-data.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/sql-data.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/assets/js/tracking-strings.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/index.html: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/config/config.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/locales/en.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/locales/es.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/locales/fr.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/locales/pt.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/public/source/manifest.json: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/tools/build_i18n.py: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

demo/tools/build_sql.py: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

locales/de.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

locales/en.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

locales/es.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

locales/fr.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

locales/pt.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/modules/alert_sources.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/modules/menu_tables.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/modules/restart.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/modules/schedule.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/modules/script_errors.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/security/policy.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/web/api.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/web/roles.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

server/web/tracking.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

shared/alert_kinds.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

shared/settings_schema.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

sql/adminmenu.sql: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

tests/alert_sources.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

tests/lib/minisql.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

tests/lib/webmock.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

tests/schedule.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

tests/script_errors.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

tests/tracking_menu.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

tests/web_connector.lua: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

web/app.css: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

web/app.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

web/i18n.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

web/index.html: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

web/lang-de.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

web/lang-es.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley

web/lang-pt.js: Schedule and script errors: planned messages and restarts, every script error with its cause (#109) by jumalley



</details>

<details>
<summary><strong>v1.2.457</strong> – 2026-12-27 23:05</summary>

## Changelog for v1.2.457

changelog.json: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/css/style.css: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/app.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/i18n.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/lang/de.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/lang/es.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/lang/pt.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-appeals.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-catalogue.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-core.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-player.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-reports.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-scale.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-schedule.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-settings.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/menus-tracking.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/assets/js/oxlib.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/index.html: Site in Spanish, German and Portuguese (#110) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/tools/build-dist.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/tools/build_i18n.py: Site in Spanish, German and Portuguese (#110) by jumalley

demo/tools/lang_missing.js: Site in Spanish, German and Portuguese (#110) by jumalley

demo/tools/site_lang.tsv: Site in Spanish, German and Portuguese (#110) by jumalley

locales/de.lua: Site in Spanish, German and Portuguese (#110) by jumalley

tests/server/docs.js: Site in Spanish, German and Portuguese (#110) by jumalley

tests/server/site_languages.js: Site in Spanish, German and Portuguese (#110) by jumalley



</details>

<details>
<summary><strong>v1.2.458</strong> – 2026-12-27 23:12</summary>

## Changelog for v1.2.458

changelog.json: Site: help of every option in Spanish, German and Portuguese (#111) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/lang/de.js: Site: help of every option in Spanish, German and Portuguese (#111) by jumalley

demo/public/assets/js/lang/es.js: Site: help of every option in Spanish, German and Portuguese (#111) by jumalley

demo/public/assets/js/lang/pt.js: Site: help of every option in Spanish, German and Portuguese (#111) by jumalley

demo/public/index.html: Site: help of every option in Spanish, German and Portuguese (#111) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/tools/site_lang.tsv: Site: help of every option in Spanish, German and Portuguese (#111) by jumalley

tests/server/site_languages.js: Site: help of every option in Spanish, German and Portuguese (#111) by jumalley



</details>

<details>
<summary><strong>v1.2.459</strong> – 2026-12-27 23:48</summary>

## Changelog for v1.2.459

changelog.json: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/offline_profile.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/offlineplayers.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/settings/main.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/settings/setup.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/settings/tags.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/showdata/billing.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/showdata/licenses.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/showdata/logs.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/showdata/notes.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/showdata/permissions.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/showdata/sanctions.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/showdata/tags.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

client/modules/society.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

config/config.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

config/perms.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/Dockerfile: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/admin/paneldemo/demo-api.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/docs.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/fr.manual.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/fxconsole.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/lang/de.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/lang/es.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/lang/pt.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/menus-appeals.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/menus-core.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/menus-player.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/menus-scale.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/menus-settings.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/menus-tracking.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/mock.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/people.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/perms-data.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/site-data.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/assets/js/tracking-strings.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/index.html: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/config/config.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/locales/en.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/locales/es.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/locales/fr.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/locales/pt.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/public/source/manifest.json: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/server.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/tools/build_i18n.py: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/tools/site_lang.tsv: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

demo/watch.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

locales/de.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

locales/en.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

locales/es.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

locales/fr.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

locales/pt.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/custom/framework/esx.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/custom/framework/qb.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/custom/licenses/esx_license.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/custom/licenses/qb_metadata.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/billing.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/housing.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/inventory_backups.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/licenses.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/player_records.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/restart.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/setup_check.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/society.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/modules/tags.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/push/send.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/security/guard.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/security/policy.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/security/targets.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/web/players.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/web/push.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/web/roles.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/web/tracking.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

server/web/watch.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/lib/webmock.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/push.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/security.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/server/crash_alert.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/server/demo_people.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/server/load_order.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/server/push.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/setup_check.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

tests/sql/tracking.lua: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

web/app.css: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

web/app.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

web/i18n.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

web/index.html: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

web/lang-de.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

web/lang-es.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley

web/lang-pt.js: Players who are not connected, your own tags, details of the scripts (#112) by jumalley



</details>

<details>
<summary><strong>v1.2.460</strong> – 2026-12-28 00:37</summary>

## Changelog for v1.2.460

changelog.json: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

client/modules/offline_profile.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

client/modules/showdata/permissions.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

client/modules/showdata/vehicles.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

client/modules/tracking/main.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

client/modules/tracking/server_data.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

config/perms.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/admin/paneldemo/demo-api.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/docs.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/lang/de.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/lang/es.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/lang/pt.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/media.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/menus-player.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/menus-serverdata.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/menus-tracking.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/people.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/perms-data.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/site-data.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/assets/js/tracking-strings.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/index.html: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/source/locales/en.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/source/locales/es.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/source/locales/fr.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/source/locales/pt.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/public/source/manifest.json: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/tools/build_i18n.py: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

demo/tools/site_lang.tsv: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

locales/de.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

locales/en.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

locales/es.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

locales/fr.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

locales/pt.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/ak47_housing.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/bcs_housing.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/esx_property.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/loaf_housing.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/nolag_properties.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/ps-housing.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/qb-apartments.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/qb-houses.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/qbx_properties.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/rtx_housing.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/custom/housing/vms_housing.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/modules/housing.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/modules/player_records.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/modules/server_data.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/modules/storages.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/modules/vehiclemodifications.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/security/policy.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/web/roles.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

server/web/tracking.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

tests/lib/webmock.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

tests/server/demo_people.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

tests/sql/tracking.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

tests/tracking_menu.lua: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

web/app.css: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

web/app.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

web/i18n.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

web/index.html: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

web/lang-de.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

web/lang-es.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley

web/lang-pt.js: Server data: every vehicle, house, trunk, glovebox and stash (#113) by jumalley



</details>

<details>
<summary><strong>v1.2.461</strong> – 2026-12-28 00:50</summary>

## Changelog for v1.2.461

changelog.json: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

client/modules/settings/server.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

client/modules/society.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

client/modules/society_employees.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

client/modules/tracking/server_data.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

config/perms.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/admin/paneldemo/demo-api.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/data/changelog.json: Demo: update changelog, version and site data by github-actions[bot]

demo/public/assets/js/docs-pages.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/docs.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/fr.generated.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/lang/de.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/lang/es.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/lang/pt.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/menus-settings.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/menus-society.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/menus-tracking.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/perms-data.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/site-data.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/sql-data.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/assets/js/tracking-strings.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/index.html: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/source/locales/en.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/source/locales/es.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/source/locales/fr.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/source/locales/pt.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/public/source/manifest.json: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/tools/build_i18n.py: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/tools/build_sql.py: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

demo/tools/site_lang.tsv: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

locales/de.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

locales/en.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

locales/es.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

locales/fr.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

locales/pt.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/modules/menu_tables.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/modules/society.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/modules/society_employees.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/modules/society_record.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/modules/storages.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/security/policy.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/web/players.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

server/web/roles.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

sql/adminmenu.sql: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

tests/lib/realsql.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

tests/sql/run.sh: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

tests/sql/tracking.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

tests/tracking_menu.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

tests/web_connector.lua: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

web/app.css: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

web/app.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

web/i18n.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

web/index.html: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

web/lang-de.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

web/lang-es.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley

web/lang-pt.js: Societies: the whole record of each one, with its members, warnings and history (#114) by jumalley



</details>

<details>
<summary><strong>v1.2.462</strong> – 2026-12-28 01:09</summary>

## Changelog for v1.2.462

changelog.json: Catalogue: the page of each entry (#115) by jumalley

client/modules/catalogue.lua: Catalogue: the page of each entry (#115) by jumalley

client/modules/showdata/permissions.lua: Catalogue: the page of each entry (#115) by jumalley

client/modules/tracking/server_data.lua: Catalogue: the page of each entry (#115) by jumalley

config/perms.lua: Catalogue: the page of each entry (#115) by jumalley

demo/admin/paneldemo/demo-api.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/data/changelog.json: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/catalogue-data.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/docs-pages.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/docs.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/lang/de.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/lang/es.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/lang/pt.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/menus-catalogue.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/people.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/assets/js/perms-data.js: Catalogue: the page of each entry (#115) by jumalley

demo/public/index.html: Catalogue: the page of each entry (#115) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Catalogue: the page of each entry (#115) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Catalogue: the page of each entry (#115) by jumalley

demo/public/source/locales/en.lua: Catalogue: the page of each entry (#115) by jumalley

demo/public/source/locales/es.lua: Catalogue: the page of each entry (#115) by jumalley

demo/public/source/locales/fr.lua: Catalogue: the page of each entry (#115) by jumalley

demo/public/source/locales/pt.lua: Catalogue: the page of each entry (#115) by jumalley

demo/public/source/manifest.json: Catalogue: the page of each entry (#115) by jumalley

demo/tools/build_catalogue.py: Catalogue: the page of each entry (#115) by jumalley

demo/tools/site_lang.tsv: Catalogue: the page of each entry (#115) by jumalley

html/ui.css: Catalogue: the page of each entry (#115) by jumalley

locales/de.lua: Catalogue: the page of each entry (#115) by jumalley

locales/en.lua: Catalogue: the page of each entry (#115) by jumalley

locales/es.lua: Catalogue: the page of each entry (#115) by jumalley

locales/fr.lua: Catalogue: the page of each entry (#115) by jumalley

locales/pt.lua: Catalogue: the page of each entry (#115) by jumalley

server/modules/catalogue.lua: Catalogue: the page of each entry (#115) by jumalley

server/modules/catalogue_record.lua: Catalogue: the page of each entry (#115) by jumalley

server/modules/owned_vehicle_give.lua: Catalogue: the page of each entry (#115) by jumalley

server/modules/server_data.lua: Catalogue: the page of each entry (#115) by jumalley

server/modules/storages.lua: Catalogue: the page of each entry (#115) by jumalley

server/modules/vehicle_history.lua: Catalogue: the page of each entry (#115) by jumalley

server/security/policy.lua: Catalogue: the page of each entry (#115) by jumalley

server/web/catalogue.lua: Catalogue: the page of each entry (#115) by jumalley

server/web/roles.lua: Catalogue: the page of each entry (#115) by jumalley

tests/catalogue_menu.lua: Catalogue: the page of each entry (#115) by jumalley

tests/lib/webmock.lua: Catalogue: the page of each entry (#115) by jumalley

tests/sql/tracking.lua: Catalogue: the page of each entry (#115) by jumalley

web/app.css: Catalogue: the page of each entry (#115) by jumalley

web/app.js: Catalogue: the page of each entry (#115) by jumalley

web/i18n.js: Catalogue: the page of each entry (#115) by jumalley

web/lang-de.js: Catalogue: the page of each entry (#115) by jumalley

web/lang-es.js: Catalogue: the page of each entry (#115) by jumalley

web/lang-pt.js: Catalogue: the page of each entry (#115) by jumalley



</details>

<details>
<summary><strong>v1.2.463</strong> – 2026-12-28 01:19</summary>

## Changelog for v1.2.463

changelog.json: Instances: who is where, bring them back (#116) by jumalley

client/modules/showdata/general.lua: Instances: who is where, bring them back (#116) by jumalley

client/modules/showdata/permissions.lua: Instances: who is where, bring them back (#116) by jumalley

client/modules/tracking/buckets.lua: Instances: who is where, bring them back (#116) by jumalley

client/modules/tracking/main.lua: Instances: who is where, bring them back (#116) by jumalley

client/modules/tracking/signals.lua: Instances: who is where, bring them back (#116) by jumalley

config/config.lua: Instances: who is where, bring them back (#116) by jumalley

config/perms.lua: Instances: who is where, bring them back (#116) by jumalley

demo/admin/paneldemo/demo-api.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/data/changelog.json: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/docs-pages.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/docs.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/lang/de.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/lang/es.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/lang/pt.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/media.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/menus-buckets.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/menus-player.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/menus-tracking.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/perms-data.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/site-data.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/assets/js/tracking-strings.js: Instances: who is where, bring them back (#116) by jumalley

demo/public/index.html: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/config/config.lua: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/locales/en.lua: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/locales/es.lua: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/locales/fr.lua: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/locales/pt.lua: Instances: who is where, bring them back (#116) by jumalley

demo/public/source/manifest.json: Instances: who is where, bring them back (#116) by jumalley

demo/tools/build_i18n.py: Instances: who is where, bring them back (#116) by jumalley

demo/tools/site_lang.tsv: Instances: who is where, bring them back (#116) by jumalley

locales/de.lua: Instances: who is where, bring them back (#116) by jumalley

locales/en.lua: Instances: who is where, bring them back (#116) by jumalley

locales/es.lua: Instances: who is where, bring them back (#116) by jumalley

locales/fr.lua: Instances: who is where, bring them back (#116) by jumalley

locales/pt.lua: Instances: who is where, bring them back (#116) by jumalley

server/functions.lua: Instances: who is where, bring them back (#116) by jumalley

server/modules/buckets.lua: Instances: who is where, bring them back (#116) by jumalley

server/modules/callbacks/10_cfg_health_modes.lua: Instances: who is where, bring them back (#116) by jumalley

server/modules/connection.lua: Instances: who is where, bring them back (#116) by jumalley

server/modules/signals.lua: Instances: who is where, bring them back (#116) by jumalley

server/security/policy.lua: Instances: who is where, bring them back (#116) by jumalley

server/web/players.lua: Instances: who is where, bring them back (#116) by jumalley

server/web/roles.lua: Instances: who is where, bring them back (#116) by jumalley

server/web/tracking.lua: Instances: who is where, bring them back (#116) by jumalley

shared/settings_schema.lua: Instances: who is where, bring them back (#116) by jumalley

tests/buckets.lua: Instances: who is where, bring them back (#116) by jumalley

tests/lib/webmock.lua: Instances: who is where, bring them back (#116) by jumalley

tests/sql/tracking.lua: Instances: who is where, bring them back (#116) by jumalley

tests/tracking_menu.lua: Instances: who is where, bring them back (#116) by jumalley

tests/web_connector.lua: Instances: who is where, bring them back (#116) by jumalley

web/app.css: Instances: who is where, bring them back (#116) by jumalley

web/app.js: Instances: who is where, bring them back (#116) by jumalley

web/i18n.js: Instances: who is where, bring them back (#116) by jumalley

web/index.html: Instances: who is where, bring them back (#116) by jumalley

web/lang-de.js: Instances: who is where, bring them back (#116) by jumalley

web/lang-es.js: Instances: who is where, bring them back (#116) by jumalley

web/lang-pt.js: Instances: who is where, bring them back (#116) by jumalley



</details>

<details>
<summary><strong>v1.2.464</strong> – 2026-12-28 01:37</summary>

## Changelog for v1.2.464

changelog.json: Go back in time: a character put back to a chosen date (#117) by jumalley

client/modules/character_saves.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

client/modules/offline_profile.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

client/modules/showdata/main.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

client/modules/showdata/permissions.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

config/config.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

config/perms.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/admin/paneldemo/demo-api.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/data/changelog.json: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/docs-pages.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/docs.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/lang/de.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/lang/es.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/lang/pt.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/menus-player.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/menus-saves.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/perms-data.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/site-data.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/sql-data.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/assets/js/tracking-strings.js: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/index.html: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/config/config.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/locales/en.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/locales/es.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/locales/fr.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/locales/pt.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/public/source/manifest.json: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/tools/build_i18n.py: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/tools/build_sql.py: Go back in time: a character put back to a chosen date (#117) by jumalley

demo/tools/site_lang.tsv: Go back in time: a character put back to a chosen date (#117) by jumalley

locales/de.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

locales/en.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

locales/es.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

locales/fr.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

locales/pt.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/modules/character_saves.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/modules/inventory.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/modules/menu_tables.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/modules/player_records.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/modules/staff_inventory.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/security/policy.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/web/players.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

server/web/roles.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

shared/settings_schema.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

sql/adminmenu.sql: Go back in time: a character put back to a chosen date (#117) by jumalley

tests/booleans.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

tests/lib/webmock.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

tests/saves_menu.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

tests/sql/character_saves.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

tests/sql/run.sh: Go back in time: a character put back to a chosen date (#117) by jumalley

tests/web_connector.lua: Go back in time: a character put back to a chosen date (#117) by jumalley

web/app.css: Go back in time: a character put back to a chosen date (#117) by jumalley

web/app.js: Go back in time: a character put back to a chosen date (#117) by jumalley

web/i18n.js: Go back in time: a character put back to a chosen date (#117) by jumalley

web/lang-de.js: Go back in time: a character put back to a chosen date (#117) by jumalley

web/lang-es.js: Go back in time: a character put back to a chosen date (#117) by jumalley

web/lang-pt.js: Go back in time: a character put back to a chosen date (#117) by jumalley



</details>

<details>
<summary><strong>v1.2.465</strong> – 2026-12-28 01:46</summary>

## Changelog for v1.2.465

changelog.json: Ready-made replies in the language of the player (#118) by jumalley

client/modules/report_replies.lua: Ready-made replies in the language of the player (#118) by jumalley

client/modules/reports.lua: Ready-made replies in the language of the player (#118) by jumalley

client/modules/settings/main.lua: Ready-made replies in the language of the player (#118) by jumalley

client/modules/showdata/permissions.lua: Ready-made replies in the language of the player (#118) by jumalley

client/ui/reports.lua: Ready-made replies in the language of the player (#118) by jumalley

config/config.lua: Ready-made replies in the language of the player (#118) by jumalley

config/perms.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/admin/paneldemo/demo-api.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/data/changelog.json: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/catalogue-data.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/docs-pages.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/docs.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/lang/de.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/lang/es.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/lang/pt.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/menus-reports.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/menus-settings.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/perms-data.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/reports-strings.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/site-data.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/assets/js/tracking-strings.js: Ready-made replies in the language of the player (#118) by jumalley

demo/public/index.html: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/config/config.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/locales/en.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/locales/es.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/locales/fr.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/locales/pt.lua: Ready-made replies in the language of the player (#118) by jumalley

demo/public/source/manifest.json: Ready-made replies in the language of the player (#118) by jumalley

demo/tools/build_catalogue.py: Ready-made replies in the language of the player (#118) by jumalley

demo/tools/build_i18n.py: Ready-made replies in the language of the player (#118) by jumalley

demo/tools/site_lang.tsv: Ready-made replies in the language of the player (#118) by jumalley

html/reports.css: Ready-made replies in the language of the player (#118) by jumalley

html/reports.js: Ready-made replies in the language of the player (#118) by jumalley

locales/de.lua: Ready-made replies in the language of the player (#118) by jumalley

locales/en.lua: Ready-made replies in the language of the player (#118) by jumalley

locales/es.lua: Ready-made replies in the language of the player (#118) by jumalley

locales/fr.lua: Ready-made replies in the language of the player (#118) by jumalley

locales/pt.lua: Ready-made replies in the language of the player (#118) by jumalley

server/modules/report_replies.lua: Ready-made replies in the language of the player (#118) by jumalley

server/modules/reports.lua: Ready-made replies in the language of the player (#118) by jumalley

server/security/policy.lua: Ready-made replies in the language of the player (#118) by jumalley

server/web/players.lua: Ready-made replies in the language of the player (#118) by jumalley

server/web/roles.lua: Ready-made replies in the language of the player (#118) by jumalley

shared/reports.lua: Ready-made replies in the language of the player (#118) by jumalley

shared/settings_schema.lua: Ready-made replies in the language of the player (#118) by jumalley

tests/lib/webmock.lua: Ready-made replies in the language of the player (#118) by jumalley

tests/reports_menu.lua: Ready-made replies in the language of the player (#118) by jumalley

tests/staff_tools.lua: Ready-made replies in the language of the player (#118) by jumalley

tests/web_connector.lua: Ready-made replies in the language of the player (#118) by jumalley

web/app.css: Ready-made replies in the language of the player (#118) by jumalley

web/app.js: Ready-made replies in the language of the player (#118) by jumalley

web/i18n.js: Ready-made replies in the language of the player (#118) by jumalley

web/index.html: Ready-made replies in the language of the player (#118) by jumalley

web/lang-de.js: Ready-made replies in the language of the player (#118) by jumalley

web/lang-es.js: Ready-made replies in the language of the player (#118) by jumalley

web/lang-pt.js: Ready-made replies in the language of the player (#118) by jumalley



</details>

<details>
<summary><strong>v1.2.466</strong> – 2026-12-28 01:57</summary>

## Changelog for v1.2.466

changelog.json: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/jail.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/prison.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/rulebook.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/settings/main.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/showdata/manage.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/showdata/permissions.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/showdata/sanctions.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

client/modules/showdata/scale.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

config/config.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

config/perms.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/admin/paneldemo/demo-api.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/data/changelog.json: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/app.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/catalogue-data.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/commands-data.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/docs-pages.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/docs.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/lang/de.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/lang/es.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/lang/pt.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/menus-player.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/menus-rules.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/menus-scale.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/menus-settings.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/perms-data.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/site-data.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/sql-data.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/assets/js/tracking-strings.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/index.html: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/config/config.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/locales/en.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/locales/es.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/locales/fr.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/locales/pt.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/public/source/manifest.json: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/tools/build_catalogue.py: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/tools/build_i18n.py: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/tools/build_sql.py: Rulebook in game, and the rule on each sanction (#119) by jumalley

demo/tools/site_lang.tsv: Rulebook in game, and the rule on each sanction (#119) by jumalley

locales/de.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

locales/en.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

locales/es.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

locales/fr.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

locales/pt.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/command_registry.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/modules/jail.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/modules/player_records.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/modules/prison.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/modules/queue.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/modules/rulebook.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/modules/sanction_scale.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/modules/sanctions.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/security/policy.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/web/api.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/web/players.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/web/roles.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

server/web/tracking.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

shared/settings_schema.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

sql/adminmenu.sql: Rulebook in game, and the rule on each sanction (#119) by jumalley

tests/lib/webmock.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

tests/rulebook.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

tests/sanction_scale.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

tests/sanctions.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

tests/web_connector.lua: Rulebook in game, and the rule on each sanction (#119) by jumalley

web/app.css: Rulebook in game, and the rule on each sanction (#119) by jumalley

web/app.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

web/i18n.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

web/index.html: Rulebook in game, and the rule on each sanction (#119) by jumalley

web/lang-de.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

web/lang-es.js: Rulebook in game, and the rule on each sanction (#119) by jumalley

web/lang-pt.js: Rulebook in game, and the rule on each sanction (#119) by jumalley



</details>

<details>
<summary><strong>v1.2.467</strong> – 2026-12-28 02:09</summary>

## Changelog for v1.2.467

changelog.json: Bans shared between the servers of one owner (#120) by jumalley

client/modules/settings/main.lua: Bans shared between the servers of one owner (#120) by jumalley

client/modules/shared_bans.lua: Bans shared between the servers of one owner (#120) by jumalley

client/modules/showdata/sanctions.lua: Bans shared between the servers of one owner (#120) by jumalley

config/cfg/server.cfg.example: Bans shared between the servers of one owner (#120) by jumalley

config/config.lua: Bans shared between the servers of one owner (#120) by jumalley

demo/admin/paneldemo/demo-api.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/data/changelog.json: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/docs-pages.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/docs.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/fr.generated.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/fr.manual.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/lang/de.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/lang/es.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/lang/pt.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/menus-player.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/menus-settings.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/menus-shared.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/people.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/sql-data.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/assets/js/tracking-strings.js: Bans shared between the servers of one owner (#120) by jumalley

demo/public/index.html: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/config/cfg/server.cfg.example: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/config/config.lua: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/locales/en.lua: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/locales/es.lua: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/locales/fr.lua: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/locales/pt.lua: Bans shared between the servers of one owner (#120) by jumalley

demo/public/source/manifest.json: Bans shared between the servers of one owner (#120) by jumalley

demo/tools/build_i18n.py: Bans shared between the servers of one owner (#120) by jumalley

demo/tools/build_sql.py: Bans shared between the servers of one owner (#120) by jumalley

demo/tools/site_lang.tsv: Bans shared between the servers of one owner (#120) by jumalley

locales/de.lua: Bans shared between the servers of one owner (#120) by jumalley

locales/en.lua: Bans shared between the servers of one owner (#120) by jumalley

locales/es.lua: Bans shared between the servers of one owner (#120) by jumalley

locales/fr.lua: Bans shared between the servers of one owner (#120) by jumalley

locales/pt.lua: Bans shared between the servers of one owner (#120) by jumalley

server/modules/menu_tables.lua: Bans shared between the servers of one owner (#120) by jumalley

server/modules/queue.lua: Bans shared between the servers of one owner (#120) by jumalley

server/modules/sanctions.lua: Bans shared between the servers of one owner (#120) by jumalley

server/modules/shared_bans.lua: Bans shared between the servers of one owner (#120) by jumalley

server/security/policy.lua: Bans shared between the servers of one owner (#120) by jumalley

server/share/seal.js: Bans shared between the servers of one owner (#120) by jumalley

server/web/shared_bans.lua: Bans shared between the servers of one owner (#120) by jumalley

server/web/tracking.lua: Bans shared between the servers of one owner (#120) by jumalley

shared/settings_schema.lua: Bans shared between the servers of one owner (#120) by jumalley

sql/adminmenu.sql: Bans shared between the servers of one owner (#120) by jumalley

tests/lib/minisql.lua: Bans shared between the servers of one owner (#120) by jumalley

tests/lib/webmock.lua: Bans shared between the servers of one owner (#120) by jumalley

tests/sanction_scale.lua: Bans shared between the servers of one owner (#120) by jumalley

tests/sanctions.lua: Bans shared between the servers of one owner (#120) by jumalley

tests/server/demo_people.js: Bans shared between the servers of one owner (#120) by jumalley

tests/server/e2e.js: Bans shared between the servers of one owner (#120) by jumalley

tests/server/shared_bans.js: Bans shared between the servers of one owner (#120) by jumalley

tests/shared_bans.lua: Bans shared between the servers of one owner (#120) by jumalley

tests/sql/run.sh: Bans shared between the servers of one owner (#120) by jumalley

tests/sql/shared_bans.lua: Bans shared between the servers of one owner (#120) by jumalley

web/app.css: Bans shared between the servers of one owner (#120) by jumalley

web/app.js: Bans shared between the servers of one owner (#120) by jumalley

web/i18n.js: Bans shared between the servers of one owner (#120) by jumalley

web/index.html: Bans shared between the servers of one owner (#120) by jumalley

web/lang-de.js: Bans shared between the servers of one owner (#120) by jumalley

web/lang-es.js: Bans shared between the servers of one owner (#120) by jumalley

web/lang-pt.js: Bans shared between the servers of one owner (#120) by jumalley



</details>

<details>
<summary><strong>v1.2.468</strong> – 2026-12-28 02:25</summary>

## Changelog for v1.2.468

changelog.json: Refunds: give back what was lost, and keep a trace (#121) by jumalley

client/modules/offline_profile.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

client/modules/refunds.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

client/modules/reports.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

client/modules/showdata/main.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

client/modules/showdata/permissions.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

client/modules/tracking/main.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

client/ui/reports.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

config/config.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

config/perms.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/admin/paneldemo/demo-api.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/data/changelog.json: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/docs-pages.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/docs.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/lang/de.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/lang/es.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/lang/pt.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/menus-player.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/menus-refunds.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/menus-reports.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/menus-tracking.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/perms-data.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/reports-strings.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/site-data.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/sql-data.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/assets/js/tracking-strings.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/index.html: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/config/config.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/locales/en.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/locales/es.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/locales/fr.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/locales/pt.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/public/source/manifest.json: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/tools/build_i18n.py: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/tools/build_sql.py: Refunds: give back what was lost, and keep a trace (#121) by jumalley

demo/tools/site_lang.tsv: Refunds: give back what was lost, and keep a trace (#121) by jumalley

locales/de.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

locales/en.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

locales/es.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

locales/fr.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

locales/pt.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/modules/catalogue_record.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/modules/menu_tables.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/modules/refunds.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/modules/report_links.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/security/policy.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/web/connector.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/web/players.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

server/web/roles.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

shared/settings_schema.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

sql/adminmenu.sql: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/lib/minisql.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/lib/webmock.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/refunds.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/reports_menu.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/sql/refunds.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/sql/run.sh: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/staff_tools.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/tracking_menu.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

tests/web_connector.lua: Refunds: give back what was lost, and keep a trace (#121) by jumalley

web/app.css: Refunds: give back what was lost, and keep a trace (#121) by jumalley

web/app.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

web/i18n.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

web/index.html: Refunds: give back what was lost, and keep a trace (#121) by jumalley

web/lang-de.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

web/lang-es.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley

web/lang-pt.js: Refunds: give back what was lost, and keep a trace (#121) by jumalley



</details>

<details>
<summary><strong>v1.2.469</strong> – 2026-12-28 02:39</summary>

## Changelog for v1.2.469

changelog.json: Lift several bans together, and block the reports of a player (#122) by jumalley

client/modules/mass_unban.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

client/modules/offline_profile.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

client/modules/report_bans.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

client/modules/reports.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

client/modules/settings/main.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

client/modules/showdata/manage.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

client/modules/showdata/permissions.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

config/perms.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/admin/paneldemo/demo-api.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/data/changelog.json: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/docs-pages.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/docs.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/lang/de.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/lang/es.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/lang/pt.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/menus-massunban.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/menus-player.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/menus-settings.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/perms-data.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/site-data.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/sql-data.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/assets/js/tracking-strings.js: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/index.html: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/source/locales/en.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/source/locales/es.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/source/locales/fr.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/source/locales/pt.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/public/source/manifest.json: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/tools/build_i18n.py: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/tools/build_sql.py: Lift several bans together, and block the reports of a player (#122) by jumalley

demo/tools/site_lang.tsv: Lift several bans together, and block the reports of a player (#122) by jumalley

locales/de.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

locales/en.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

locales/es.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

locales/fr.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

locales/pt.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/modules/mass_unban.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/modules/menu_tables.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/modules/report_bans.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/modules/reports.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/security/policy.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/web/players.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/web/roles.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

server/web/tracking.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

sql/adminmenu.sql: Lift several bans together, and block the reports of a player (#122) by jumalley

tests/lib/realsql.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

tests/lib/webmock.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

tests/server/demo_people.js: Lift several bans together, and block the reports of a player (#122) by jumalley

tests/sql/mass_unban.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

tests/sql/run.sh: Lift several bans together, and block the reports of a player (#122) by jumalley

tests/staff_tools.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

tests/web_connector.lua: Lift several bans together, and block the reports of a player (#122) by jumalley

web/app.css: Lift several bans together, and block the reports of a player (#122) by jumalley

web/app.js: Lift several bans together, and block the reports of a player (#122) by jumalley

web/i18n.js: Lift several bans together, and block the reports of a player (#122) by jumalley

web/index.html: Lift several bans together, and block the reports of a player (#122) by jumalley

web/lang-de.js: Lift several bans together, and block the reports of a player (#122) by jumalley

web/lang-es.js: Lift several bans together, and block the reports of a player (#122) by jumalley

web/lang-pt.js: Lift several bans together, and block the reports of a player (#122) by jumalley



</details>

<details>
<summary><strong>v1.2.470</strong> – 2026-12-28 02:50</summary>

## Changelog for v1.2.470

changelog.json: Give to several players, clean an area, staff absences (#123) by jumalley

client/modules/absences.lua: Give to several players, clean an area, staff absences (#123) by jumalley

client/modules/clean_area.lua: Give to several players, clean an area, staff absences (#123) by jumalley

client/modules/give_many.lua: Give to several players, clean an area, staff absences (#123) by jumalley

client/modules/option_names.lua: Give to several players, clean an area, staff absences (#123) by jumalley

client/modules/settings/main.lua: Give to several players, clean an area, staff absences (#123) by jumalley

client/modules/settings/staff_stats.lua: Give to several players, clean an area, staff absences (#123) by jumalley

client/modules/showdata/permissions.lua: Give to several players, clean an area, staff absences (#123) by jumalley

config/options.lua: Give to several players, clean an area, staff absences (#123) by jumalley

config/perms.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/admin/paneldemo/demo-api.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/data/changelog.json: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/docs-pages.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/docs.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/fr.generated.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/lang/de.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/lang/es.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/lang/pt.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/menus-core.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/menus-massunban.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/menus-settings.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/menus-world.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/perms-data.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/site-data.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/sql-data.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/assets/js/tracking-strings.js: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/index.html: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/locales/en.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/locales/es.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/locales/fr.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/locales/pt.lua: Give to several players, clean an area, staff absences (#123) by jumalley

demo/public/source/manifest.json: Give to several players, clean an area, staff absences (#123) by jumalley

demo/tools/build_i18n.py: Give to several players, clean an area, staff absences (#123) by jumalley

demo/tools/build_sql.py: Give to several players, clean an area, staff absences (#123) by jumalley

demo/tools/site_lang.tsv: Give to several players, clean an area, staff absences (#123) by jumalley

locales/de.lua: Give to several players, clean an area, staff absences (#123) by jumalley

locales/en.lua: Give to several players, clean an area, staff absences (#123) by jumalley

locales/es.lua: Give to several players, clean an area, staff absences (#123) by jumalley

locales/fr.lua: Give to several players, clean an area, staff absences (#123) by jumalley

locales/pt.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/modules/absences.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/modules/clean_area.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/modules/give_many.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/modules/menu_tables.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/modules/staff_stats.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/security/policy.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/web/players.lua: Give to several players, clean an area, staff absences (#123) by jumalley

server/web/roles.lua: Give to several players, clean an area, staff absences (#123) by jumalley

sql/adminmenu.sql: Give to several players, clean an area, staff absences (#123) by jumalley

tests/give_clean.lua: Give to several players, clean an area, staff absences (#123) by jumalley

tests/lib/webmock.lua: Give to several players, clean an area, staff absences (#123) by jumalley

tests/sql/absences.lua: Give to several players, clean an area, staff absences (#123) by jumalley

tests/sql/run.sh: Give to several players, clean an area, staff absences (#123) by jumalley

tests/web_connector.lua: Give to several players, clean an area, staff absences (#123) by jumalley

web/app.css: Give to several players, clean an area, staff absences (#123) by jumalley

web/app.js: Give to several players, clean an area, staff absences (#123) by jumalley

web/i18n.js: Give to several players, clean an area, staff absences (#123) by jumalley

web/index.html: Give to several players, clean an area, staff absences (#123) by jumalley

web/lang-de.js: Give to several players, clean an area, staff absences (#123) by jumalley

web/lang-es.js: Give to several players, clean an area, staff absences (#123) by jumalley

web/lang-pt.js: Give to several players, clean an area, staff absences (#123) by jumalley



</details>

<details>
<summary><strong>v1.2.471</strong> – 2026-12-28 03:00</summary>

## Changelog for v1.2.471

changelog.json: Staff chat in the menu and the web panel (#124) by jumalley

client/modules/alerts.lua: Staff chat in the menu and the web panel (#124) by jumalley

client/modules/main.lua: Staff chat in the menu and the web panel (#124) by jumalley

client/modules/showdata/permissions.lua: Staff chat in the menu and the web panel (#124) by jumalley

client/modules/staff_chat.lua: Staff chat in the menu and the web panel (#124) by jumalley

config/config.lua: Staff chat in the menu and the web panel (#124) by jumalley

config/perms.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/admin/paneldemo/demo-api.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/data/changelog.json: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/app.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/commands-data.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/docs-pages.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/docs.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/fr.generated.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/lang/de.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/lang/es.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/lang/pt.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/menus-core.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/menus-massunban.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/perms-data.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/site-data.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/sql-data.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/assets/js/tracking-strings.js: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/index.html: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/config/config.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/locales/en.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/locales/es.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/locales/fr.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/locales/pt.lua: Staff chat in the menu and the web panel (#124) by jumalley

demo/public/source/manifest.json: Staff chat in the menu and the web panel (#124) by jumalley

demo/tools/build_i18n.py: Staff chat in the menu and the web panel (#124) by jumalley

demo/tools/build_sql.py: Staff chat in the menu and the web panel (#124) by jumalley

demo/tools/site_lang.tsv: Staff chat in the menu and the web panel (#124) by jumalley

html/ui.js: Staff chat in the menu and the web panel (#124) by jumalley

locales/de.lua: Staff chat in the menu and the web panel (#124) by jumalley

locales/en.lua: Staff chat in the menu and the web panel (#124) by jumalley

locales/es.lua: Staff chat in the menu and the web panel (#124) by jumalley

locales/fr.lua: Staff chat in the menu and the web panel (#124) by jumalley

locales/pt.lua: Staff chat in the menu and the web panel (#124) by jumalley

server/modules/menu_tables.lua: Staff chat in the menu and the web panel (#124) by jumalley

server/modules/staff_chat.lua: Staff chat in the menu and the web panel (#124) by jumalley

server/security/policy.lua: Staff chat in the menu and the web panel (#124) by jumalley

server/web/players.lua: Staff chat in the menu and the web panel (#124) by jumalley

server/web/push.lua: Staff chat in the menu and the web panel (#124) by jumalley

server/web/roles.lua: Staff chat in the menu and the web panel (#124) by jumalley

shared/alert_kinds.lua: Staff chat in the menu and the web panel (#124) by jumalley

shared/settings_schema.lua: Staff chat in the menu and the web panel (#124) by jumalley

sql/adminmenu.sql: Staff chat in the menu and the web panel (#124) by jumalley

tests/lib/webmock.lua: Staff chat in the menu and the web panel (#124) by jumalley

tests/sql/run.sh: Staff chat in the menu and the web panel (#124) by jumalley

tests/sql/staff_chat.lua: Staff chat in the menu and the web panel (#124) by jumalley

tests/web_connector.lua: Staff chat in the menu and the web panel (#124) by jumalley

testserver/checklist.html: Staff chat in the menu and the web panel (#124) by jumalley

web/app.css: Staff chat in the menu and the web panel (#124) by jumalley

web/app.js: Staff chat in the menu and the web panel (#124) by jumalley

web/i18n.js: Staff chat in the menu and the web panel (#124) by jumalley

web/index.html: Staff chat in the menu and the web panel (#124) by jumalley

web/lang-de.js: Staff chat in the menu and the web panel (#124) by jumalley

web/lang-es.js: Staff chat in the menu and the web panel (#124) by jumalley

web/lang-pt.js: Staff chat in the menu and the web panel (#124) by jumalley



</details>

<details>
<summary><strong>v1.2.472</strong> – 2026-12-28 07:00</summary>

## Changelog for v1.2.472

changelog.json: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

client/modules/showdata/permissions.lua: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

config/config.lua: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/admin/paneldemo/demo-api.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/data/changelog.json: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/catalogue-data.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/commands-data.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/docs-pages.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/docs.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/fr.generated.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/menus-massunban.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/menus-society.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/reports-strings.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/site-data.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/assets/js/tracking-strings.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/index.html: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/source/config/config.lua: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/fr.lua: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

demo/public/source/manifest.json: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

locales/fr.lua: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

tests/server/shared_bans.js: Shared bans test: no failure by chance (#125) by jumalley

testserver/checklist.html: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley

web/i18n.js: French texts reviewed: menu, web panel, site and documentation (#126) by jumalley



</details>

<details>
<summary><strong>v1.2.473</strong> – 2026-12-28 12:56</summary>

## Changelog for v1.2.473

changelog.json: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

client/modules/showdata/permissions.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

client/modules/tracking/main.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

client/modules/tracking/weekly.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

config/config.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

config/perms.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

config/webhooks.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/admin/paneldemo/demo-api.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/data/changelog.json: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/docs-pages.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/docs.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/guides.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/lang/de.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/lang/es.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/lang/pt.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/media.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/menus-tracking.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/perms-data.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/site-data.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/sql-data.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/assets/js/tracking-strings.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/index.html: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/config/config.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/locales/de.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/locales/en.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/locales/es.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/locales/fr.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/locales/pt.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/public/source/manifest.json: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/tools/build_i18n.py: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/tools/build_sql.py: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

demo/tools/site_lang.tsv: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

html/ui.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

locales/de.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

locales/en.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

locales/es.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

locales/fr.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

locales/pt.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

server/modules/logs/webhooks.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

server/modules/menu_tables.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

server/modules/setup_check.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

server/modules/weekly.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

server/security/policy.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

server/web/roles.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

server/web/tracking.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

shared/alert_kinds.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

shared/settings_schema.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

sql/adminmenu.sql: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

tests/lib/webmock.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

tests/sql/run.sh: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

tests/sql/weekly.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

tests/tracking_menu.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

tests/web_connector.lua: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

testserver/checklist.html: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

web/app.css: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

web/app.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

web/i18n.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

web/index.html: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

web/lang-de.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

web/lang-es.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley

web/lang-pt.js: Weekly summary: the week in figures, on Discord, in the menu and in the panel (#128) by jumalley



</details>

<details>
<summary><strong>v1.2.474</strong> – 2026-12-28 13:06</summary>

## Changelog for v1.2.474

changelog.json: Reports translated for the player and the staff (#129) by jumalley

client/modules/reports.lua: Reports translated for the player and the staff (#129) by jumalley

client/ui/reports.lua: Reports translated for the player and the staff (#129) by jumalley

config/cfg/server.cfg.example: Reports translated for the player and the staff (#129) by jumalley

config/config.lua: Reports translated for the player and the staff (#129) by jumalley

demo/admin/paneldemo/demo-api.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/data/changelog.json: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/docs-pages.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/docs.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/guides.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/lang/de.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/lang/es.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/lang/pt.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/menus-reports.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/mock.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/reports-strings.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/sql-data.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/assets/js/tracking-strings.js: Reports translated for the player and the staff (#129) by jumalley

demo/public/index.html: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/config/cfg/server.cfg.example: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/config/config.lua: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/locales/en.lua: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/locales/es.lua: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/locales/fr.lua: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/locales/pt.lua: Reports translated for the player and the staff (#129) by jumalley

demo/public/source/manifest.json: Reports translated for the player and the staff (#129) by jumalley

demo/tools/build_i18n.py: Reports translated for the player and the staff (#129) by jumalley

demo/tools/build_sql.py: Reports translated for the player and the staff (#129) by jumalley

demo/tools/site_lang.tsv: Reports translated for the player and the staff (#129) by jumalley

html/reports.css: Reports translated for the player and the staff (#129) by jumalley

html/reports.js: Reports translated for the player and the staff (#129) by jumalley

locales/de.lua: Reports translated for the player and the staff (#129) by jumalley

locales/en.lua: Reports translated for the player and the staff (#129) by jumalley

locales/es.lua: Reports translated for the player and the staff (#129) by jumalley

locales/fr.lua: Reports translated for the player and the staff (#129) by jumalley

locales/pt.lua: Reports translated for the player and the staff (#129) by jumalley

server/modules/diagnostics.lua: Reports translated for the player and the staff (#129) by jumalley

server/modules/menu_tables.lua: Reports translated for the player and the staff (#129) by jumalley

server/modules/report_translate.lua: Reports translated for the player and the staff (#129) by jumalley

server/modules/reports.lua: Reports translated for the player and the staff (#129) by jumalley

server/security/policy.lua: Reports translated for the player and the staff (#129) by jumalley

server/web/players.lua: Reports translated for the player and the staff (#129) by jumalley

shared/settings_schema.lua: Reports translated for the player and the staff (#129) by jumalley

sql/adminmenu.sql: Reports translated for the player and the staff (#129) by jumalley

tests/diag.lua: Reports translated for the player and the staff (#129) by jumalley

tests/lib/webmock.lua: Reports translated for the player and the staff (#129) by jumalley

tests/reports_menu.lua: Reports translated for the player and the staff (#129) by jumalley

tests/sql/report_translate.lua: Reports translated for the player and the staff (#129) by jumalley

tests/sql/run.sh: Reports translated for the player and the staff (#129) by jumalley

tests/staff_tools.lua: Reports translated for the player and the staff (#129) by jumalley

testserver/checklist.html: Reports translated for the player and the staff (#129) by jumalley

web/app.css: Reports translated for the player and the staff (#129) by jumalley

web/app.js: Reports translated for the player and the staff (#129) by jumalley

web/i18n.js: Reports translated for the player and the staff (#129) by jumalley

web/lang-de.js: Reports translated for the player and the staff (#129) by jumalley

web/lang-es.js: Reports translated for the player and the staff (#129) by jumalley

web/lang-pt.js: Reports translated for the player and the staff (#129) by jumalley



</details>

<details>
<summary><strong>v1.2.475</strong> – 2026-12-28 13:21</summary>

## Changelog for v1.2.475

changelog.json: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

client/modules/applications.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

client/modules/tracking/applications.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

client/modules/tracking/main.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

config/config.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

config/perms.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/admin/paneldemo/demo-api.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/data/changelog.json: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/apply-data.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/commands-data.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/docs-pages.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/docs.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/lang/de.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/lang/es.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/lang/pt.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/media.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/menus-applications.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/menus-tracking.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/perms-data.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/site-data.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/sql-data.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/assets/js/tracking-strings.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/index.html: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/config/config.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/locales/en.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/locales/es.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/locales/fr.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/locales/pt.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/public/source/manifest.json: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/server.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/tools/build_i18n.py: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/tools/build_sql.py: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

demo/tools/site_lang.tsv: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

locales/de.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

locales/en.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

locales/es.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

locales/fr.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

locales/pt.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

server/modules/applications.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

server/modules/menu_tables.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

server/modules/overview.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

server/modules/whitelist.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

server/security/policy.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

server/web/applications.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

server/web/roles.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

shared/alert_kinds.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

sql/adminmenu.sql: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/applications_page.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/apply_menu.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/lib/webmock.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/server/docs.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/server/e2e.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/sql/applications.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/sql/run.sh: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/staff_tools.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/tracking_menu.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

tests/web_connector.lua: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

testserver/checklist.html: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/app.css: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/app.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/apply.html: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/apply.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/i18n.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/index.html: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/lang-de.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/lang-es.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley

web/lang-pt.js: Applications: whitelist and staff forms, votes, answers (#130) by jumalley



</details>

<details>
<summary><strong>v1.2.476</strong> – 2026-12-28 13:38</summary>

## Changelog for v1.2.476

changelog.json: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

client/modules/character_saves.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

client/modules/events.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

client/modules/events_staff.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

client/modules/option_names.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

config/config.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

config/options.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

config/perms.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/admin/paneldemo/demo-api.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/data/changelog.json: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/commands-data.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/docs-pages.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/docs.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/events-data.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/fr.generated.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/lang/de.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/lang/es.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/lang/pt.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/media.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/menus-core.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/menus-events.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/perms-data.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/site-data.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/sql-data.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/assets/js/tracking-strings.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/index.html: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/config/config.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/locales/en.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/locales/es.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/locales/fr.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/locales/pt.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/public/source/manifest.json: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/server.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/tools/build_i18n.py: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/tools/build_sql.py: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

demo/tools/site_lang.tsv: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

locales/de.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

locales/en.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

locales/es.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

locales/fr.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

locales/pt.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/command_registry.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/modules/applications.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/modules/character_saves.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/modules/events.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/modules/menu_tables.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/modules/refunds.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/modules/save_players.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/modules/staff_inventory.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/security/policy.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/web/events.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

server/web/roles.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

shared/texts.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

sql/adminmenu.sql: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/events_menu.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/lib/webmock.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/server/demo_people.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/server/e2e.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/sql/applications.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/sql/events.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/sql/run.sh: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

tests/web_connector.lua: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

testserver/checklist.html: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

web/app.css: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

web/app.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

web/i18n.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

web/index.html: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

web/lang-de.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

web/lang-es.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley

web/lang-pt.js: Events: sign-up, lent vehicle and items, everybody sent back with their belongings (#131) by jumalley



</details>

<details>
<summary><strong>v1.2.477</strong> – 2026-12-29 07:17</summary>

## Changelog for v1.2.477

changelog.json: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/appearance/esx_skin.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/appearance/illenium-appearance.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/appearance/native_fallback.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/appearance/qb-clothing.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/appearance/qs-appearance.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/crew/hrs_crew.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/framework/esx.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/framework/qb.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/inventory/core.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/inventory/ox_inventory_integration.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/target/ox_target.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/voice/pma-voice.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/wardrobe/esx_skin.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/custom/zombies/hrs_zombiesV2.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/events.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/functions_04_groups_animations.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/functions_10_entities.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/adminduty/entity_debug.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/adminduty/hrs_integration.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/adminduty/pistol.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/callbacks.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/car.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/integrations/airdrop.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/integrations/doorlock_handlers.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/jail.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/logs/death.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/modes/modes.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/modes/spectate.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/modes/utils.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/object_gizmo.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/onlineplayers.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/show.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/showdata/appearance.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/showdata/general.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/showdata/inventory.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/showdata/main.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/showdata/vehicles.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/showdata/zombie.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/staff_inventory.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/studio.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/modules/vehiclepresets.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

client/utils.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/admin/paneldemo/demo-api.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/data/changelog.json: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/docs.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/fr.generated.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/lang/de.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/lang/es.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/lang/pt.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/menus-player.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/menus-settings.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/assets/js/sql-data.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/index.html: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/source/locales/en.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/source/locales/es.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/source/locales/fr.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/source/locales/pt.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/public/source/manifest.json: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/tools/build_sql.py: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

demo/tools/site_lang.tsv: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

launcher/testserver.go: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

locales/de.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

locales/en.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

locales/es.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

locales/fr.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

locales/pt.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/custom/crew/hrs_base_building.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/custom/crew/hrs_crew.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/custom/framework/esx.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/custom/framework/qb.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/custom/inventory/ox.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/custom/target/ox_target.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/events.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/callbacks/05_clothing.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/callbacks/07_world_tools.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/callbacks/10_cfg_health_modes.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/catalogue.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/inventory.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/menu_tables.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/object_gizmo.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/player_records.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/queue.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/staff_inventory.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/modules/weekly.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/security/policy.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/security/targets.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/utils.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/web/connector.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

server/web/tracking.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

sql/adminmenu.sql: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/bridges.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/lib/natives_client.txt: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/lib/natives_server.txt: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/links.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/server/e2e.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/server/panel_walk.js: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/server/seed/esx.sql: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/server/seed/qbcore.sql: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/server/seed/qbox.sql: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/staff_pistol.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley

tests/web_connector.lua: Links audit: everything the menu calls has an end, with a permanent test (#132) by jumalley



</details>

<details>
<summary><strong>v1.2.478</strong> – 2026-12-29 09:06</summary>

## Changelog for v1.2.478

changelog.json: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/functions_01_selection.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/modules/adminduty/core.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/modules/callbacks.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/modules/offline_profile.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/modules/showdata/general.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/modules/showdata/miscs.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/modules/showdata/vehicles.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/modules/staff_inventory.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

client/ui/bridge.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/assets/data/changelog.json: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/assets/js/fr.generated.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/assets/js/integrations.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/assets/js/lang/de.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/assets/js/lang/es.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/assets/js/lang/pt.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/assets/js/tracking-strings.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/index.html: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/source/config/config.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/detect.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/garages.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/hrs_airdrop.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/indexes.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/options.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/peds.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/perms.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/weapons.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/config/webhooks.lua: Demo: update changelog, version and site data by github-actions[bot]

demo/public/source/locales/de.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/source/locales/en.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/source/locales/es.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/source/locales/fr.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/source/locales/pt.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

demo/public/source/manifest.json: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

locales/de.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

locales/en.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

locales/es.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

locales/fr.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

locales/pt.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

server/custom/framework/esx.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

server/functions.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

server/modules/callbacks/02_players_groups.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

server/modules/callbacks/04_player_lists.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

server/modules/callbacks/10_cfg_health_modes.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

server/modules/commands_extra.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

server/modules/queue.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/appeals.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/commands.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/dialect.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/game.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/people.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/play.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/prepare.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/report.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/run.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/runtime.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/scenarios/10-players.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/scenarios/20-sanctions.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/scenarios/30-reports.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/scenarios/40-world.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/scenarios/50-server.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/screen.js: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/stage.html: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/values.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley

tests/game/world.lua: Automatic feature tests with videos, and the fixes they found (#133) by jumalley



</details>
