# Braille Gamer

[English](README.md) · Français · [Dansk](README.da.md)

Des jeux à jouer sur un afficheur braille. Braille Gamer fait d'un afficheur
braille et d'un petit ordinateur comme le Raspberry Pi une console de jeux pour
les enfants et les adultes aveugles : huit jeux, d'attraper une balle qui tombe et réparer une
voie ferrée à deviner un nombre et déminer un terrain.

- **Rien à apprendre.** On branche l'afficheur et l'alimentation. Il n'y a pas
  de menus : l'afficheur salue le joueur par son prénom, et le premier jeu est
  à une touche.
- **Une clé USB par joueur.** La clé contient la licence du joueur, ses jeux,
  ses réglages et ses records. Plusieurs joueurs partagent un appareil, chacun
  avec sa clé.
- **Pour les débutants aussi.** Les jeux les plus simples ne demandent pas de
  savoir lire. Un accompagnant choisit les jeux que voit chaque joueur.
- **Les amis peuvent jouer aussi.** Avec un écran ou un téléviseur sur le port
  HDMI, ce que montre l'afficheur est aussi à l'écran.
- **On débranche, c'est tout.** Personne n'a besoin d'éteindre l'appareil.
- **Français, anglais et danois**, chacun dans son code braille.

## Ce qu'il faut

- Un Raspberry Pi avec son alimentation et une carte microSD. Un Raspberry
  Pi 3 suffit.
- Un afficheur braille qui se branche en USB.
- Une clé USB par joueur.
- Pour l'installation seulement : Internet, un clavier et un écran.

Un autre ordinateur sous un Linux de la famille Debian devrait convenir aussi,
mais seul le Raspberry Pi a été essayé, et c'est seulement là que la carte est
protégée pour qu'on puisse simplement débrancher.

## Installer

1. Écrire Raspberry Pi OS Lite sur la carte microSD avec Raspberry Pi Imager.
   Dans ses réglages, choisir un nom d'utilisateur et un mot de passe, et
   indiquer le Wi-Fi.
2. Démarrer le Pi, ouvrir une session et taper ceci sur une seule ligne. Le
   dernier mot est la langue de l'appareil : `fr` pour le français, `en` pour
   l'anglais, `da` pour le danois.

   ```bash
   curl -f https://www.finnpedersenfrance.com/braille-gamer/install | bash -s fr
   ```

3. Quand il affiche `Done`, taper `sudo reboot`.

Après le redémarrage, les jeux démarrent tout seuls et la carte microSD est
protégée : on peut couper l'alimentation à tout moment.

## Une licence par joueur

Sans licence, deux jeux sont là pour essayer, avec ou sans clé USB. Une licence donne à un joueur tous les jeux, sa propre liste de jeux et
son prénom dans le message d'accueil. Elle est faite pour un joueur et une clé
USB.

1. Mettre la clé USB dans l'appareil. L'appareil écrit le fichier
   `Brailleshell/Licence.md` sur la clé.
2. Ouvrir ce fichier sur un ordinateur. Envoyer ses lignes au vendeur, avec le
   prénom du joueur et l'institution.
3. Vous recevez la licence signée, quelques lignes de texte. Les enregistrer
   dans `Brailleshell/Licence.md` sur la clé, à la place du premier fichier.
4. Mettre la clé dans l'appareil. Il salue le joueur par son prénom, et tous
   les jeux sont là.

## Choisir les jeux d'un joueur

L'appareil écrit `Brailleshell/Menu.md` sur une clé qui a sa licence. L'ouvrir
sur un ordinateur : `[x]` met un jeu dans la liste du joueur, `[ ]` l'enlève,
et l'ordre des lignes est l'ordre de la liste.

```markdown
# Menu

- [x] attraper
- [x] réparer
- [ ] sauter
- [x] éteindre
```

`éteindre` est la dernière ligne de la liste, après le dernier jeu : la choisir
demande s'il faut éteindre l'appareil. `[ ]` l'enlève.

## Mettre à jour

Lancer la commande d'installation deux fois, avec `sudo reboot` après chacune :
d'abord avec `unlock` comme dernier mot, puis avec la langue, comme ci-dessus.

## Licence

Braille Gamer est un logiciel propriétaire. Copyright (c) 2026 Finn Pedersen.
Tous droits réservés. Ce dépôt ne contient que les versions publiées.
