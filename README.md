# Araminta FM-1 ⇄ iPhone

Deux pages web pour utiliser un **M-VAVE FM-1 sous firmware Araminta** depuis un iPhone, branché en USB :

| Page | Version | À quoi elle sert |
| --- | --- | --- |
| [`araminta-fm1-iphone.html`](https://vuillem.github.io/Araminta-FM1-Iphone/araminta-fm1-iphone.html) | 1.0.7 | Sauvegarder les projets du FM-1 sur l’iPhone et les renvoyer |
| [`fm1-lab.html`](https://vuillem.github.io/Araminta-FM1-Iphone/fm1-lab.html) | 0.9 | Tempo, sons des pistes, rythmes sur un cercle (dont pavage), pavé de jeu tactile, automations (prototype) |

Outils indépendants et **non officiels** : ils ne sont ni produits ni soutenus par l’auteur d’Araminta, par Hügelton Instruments (Felucca) ou par M-VAVE.

---

## Ce qu’il faut

- **Un FM-1 sous Araminta.** Testé avec **ARAMINTA v4.9**. Les autres versions ne sont pas testées.
- **Un câble USB.** USB-C vers USB-C pour les iPhone 15 et suivants, ou l’adaptateur Lightning vers USB pour appareil photo.
  - Le Bluetooth ne fonctionne pas : Araminta n’active pas la radio du FM-1.
  - La prise MIDI mini-jack du FM-1 ne convient pas non plus : elle ne fait qu’entrer, et ignore les messages SysEx dont ces pages ont besoin.
- **Un navigateur iPhone avec Web MIDI et SysEx.** Safari et Chrome sur iPhone n’ont pas le MIDI. Navigateurs essayés :
  - **Web MIDI Browser** : sauvegarde testée et fonctionnelle.
  - **MIDIWeb** : FM-1 Lab testé et fonctionnel. Dans cette app, le sélecteur de fichiers ne marche pas : passer par **Copier / Coller**.
- Sur ordinateur : Chrome ou Edge.

## Sauvegarde : `araminta-fm1-iphone.html`

- **Lire le FM-1** : la musique en cours et les projets A à D.
- **Garder** un projet sur l’iPhone, dans la bibliothèque de la page et en fichier. « Tout garder » fait un lot.
- **Envoyer…** un projet vers A à D ou vers la musique en cours. Avant d’écrire, la page copie l’ancien contenu ; après, elle relit pour vérifier.
- **Fichiers** au format d’export de projet de l’éditeur web officiel d’Araminta (`felucca-project`), lisibles par les deux. La page lit aussi les sauvegardes complètes de l’éditeur.
- Les projets aux anciens formats FUN1 à FUN6, qu’Araminta ne lit plus depuis sa version 3.6, sont refusés.

Pendant un transfert, la lecture du FM-1 s’arrête.

## FM-1 Lab : `fm1-lab.html` (prototype)

**Tempo.** Curseur de 40 à 240 BPM, boutons −1 / +1, *Tap*, *Relire*. Si le FM-1 suit une horloge externe (USB ou mini-jack), c’est elle qui fixe le tempo. Le tempo est enregistré avec le projet : penser à sauvegarder le projet sur le FM-1.

**Sons.** Un menu par piste pour charger un son d’usine, classé par catégorie (Basses, Leads, Nappes, Pincés, Claviers, Batterie, Effets, Autres), ou un de vos sons (« Mes sons »).
- Les noms sont lus sur le FM-1. Les catégories des sons d’usine viennent de la table d’Araminta v4.9.
- Charger un son garde les pas et la longueur de la piste, mais efface ses mouvements de potards enregistrés.
- Sur le FM-1, SAVE maintenu 0,7 s annule le dernier chargement.

**Cercle rythmique**, inspiré de la représentation circulaire des rythmes présentée par **Paul Lascabettes** sur [Mathémusique](https://www.mathemusique.fr/) et dans l’environnement web [Rhythm Circle](https://rhythm-circle.com) qu’il a conçu avec Corentin Guichaoua et Moreno Andreatta. Les mesures ci-dessous sont ma propre adaptation, pas des formules reprises du site.
- Trois façons de faire un rythme :
  - **euclidien** (k coups répartis le plus régulièrement possible sur n pas) ;
  - **somme de polygones** (deux polygones réguliers superposés) ;
  - **libre** (toucher le cercle pour ajouter ou enlever un coup) ;
  - **pavage** : deux ou trois voix au même motif, décalées d’une fraction de boucle, qui se complètent exactement. Chaque voix a sa vélocité. Elles s’écrivent sur deux voies de batterie, ou en notes sur une piste d’instrument. Pour les notes, les deux voix jouent la même série (1 = la plus grave, dans la gamme choisie). Deux façons de faire :
    - à l’entrée (Tom Johnson) : la série recommence à l’entrée de chaque voix, et la suite se répète à mi-boucle ;
    - décalée (Lascabettes, 2025) : la seconde voix part de son premier coup dans la boucle, et la suite peut ne pas se répéter.
  - Gammes **slendro** et **pelog** (approchées) : chaque note prend la note tempérée la plus proche, et l’écart (± 50 cents) est joué par la piste d’automation BEND d’Araminta 4.9, à 1/16 de demi-ton près. Une seule note par pas. Slendro : 5 degrés de 240 cents ; pelog : moyenne de mesures publiée en 2025 (indicative, chaque gamelan a son propre accord).
- Rotation du motif.
- Quatre mesures : nombre de coups, équilibre (centre de gravité, point rouge), régularité, imparité.
- **Durée des notes** : un pas, la moitié de l’écart, ou liée jusqu’à la note suivante (pas de liaison d’un tour de boucle à l’autre). Chaque pas du cercle peut durer 1 à 8 pas du séquenceur, pour des motifs lents (nappes, drones).
- **Mes motifs** : « Garder ce motif » le range dans le navigateur ; le choisir dans la liste le remet sur le cercle.
- **Effacer la piste** (deux touchers) vide ses 64 pas ; **Annuler** les remet.
- **Écriture rapide** : les pas déjà lus ou écrits ne sont pas relus. À décocher si tu as modifié la piste sur le FM-1 entre-temps (une piste armée en REC est toujours relue).
- **Écrire sur la piste** :
  - sur une voie de batterie, ou sur une note (nom + octave, C4 = 60 comme sur l’écran du FM-1) ;
  - la longueur de la piste (LEN) devient le nombre de pas du cercle ;
  - **Annuler** rétablit la dernière écriture.

**Pavé de jeu.** Deux paramètres de la piste choisie, un sur chaque axe.
- Les paramètres sont classés par rubrique, comme les pages du FM-1, et leur abréviation est traduite. Exemple : « CUT — fréquence de coupure du filtre ».
- « ≈ » signale un sens déduit de l’abréviation, non vérifié.
- Les réglages sans effet ou purement techniques sont cachés. Option *ressort* : retour aux valeurs de départ quand on lève le doigt. Sur un vrai FM-1, comptez environ 8 à 10 valeurs envoyées par seconde.

**REC et automations.** Un bandeau signale une piste armée (REC) : pendant la lecture, ses réglages, y compris ceux du pavé, s’enregistrent en automation. Sous le pavé, on voit combien d’automations a la piste, on peut les couper, les rejouer ou les effacer (sur le FM-1, SAVE maintenu annule l’effacement).

**Affichage.** Chaque rubrique se replie d’un toucher. Sur grand écran (iPad à l’horizontale), le cercle et le pavé sont côte à côte.

**Journal.** Chaque action y laisse une ligne ; *Copier le journal* pour le partager en cas de souci.

Rien n’est sauvegardé dans le FM-1 tant que vous ne sauvegardez pas le projet sur l’appareil.

## Essayer sans FM-1

Les deux pages ont un **mode démo** qui simule un FM-1 : bouton « Démo » ou « Essayer sans FM-1 ».

## Limites connues

- Une seule requête à la fois vers le FM-1 : les gros transferts prennent quelques secondes.
- Si un morceau (SONG) est en lecture, Araminta ignore les écritures de pas. Le Lab le signale.
- Écrire un rythme raccourcit ou allonge la piste. Les pas au-delà de la nouvelle longueur ne sont pas effacés, seulement plus joués.
- Prototype testé sur un seul FM-1. Faites une sauvegarde avant d’écrire dans les projets A à D.

## Dépannage

1. Le FM-1 n’apparaît pas : rebrancher le câble, puis toucher « Connecter » de nouveau.
2. Le FM-1 apparaît mais ne répond pas : vérifier qu’il est bien sous Araminta.
3. Dans tous les cas : *Copier le journal* et le joindre à une *issue* de ce dépôt.

## Crédits

- **Araminta** : firmware de Wulgaren, dérivé de **Felucca** de Leo Kuroshita (Hügelton Instruments). Le protocole utilisé est décrit dans `web/EDITOR_PROTOCOL.md` du dépôt [Wulgaren/Araminta](https://github.com/Wulgaren/Araminta).
- **Paul Lascabettes** ([Mathémusique](https://www.mathemusique.fr/)) : inspiration pour la représentation circulaire des rythmes et la rotation des motifs. Les mesures du Lab (équilibre, régularité, imparité) sont une adaptation personnelle, pas ses formules.
- Références théoriques :
  - Lascabettes P., Guichaoua C., Andreatta M., « The Rhythm Circle: An Interactive Open-Source Web Environment Based on the Circular Representation », *International Computer Music Conference*, Boston, juin 2025 — [hal-05054439](https://hal.science/hal-05054439).
  - Lascabettes P., « Generating non-periodic pitch sequences inspired by the tiling process developed by Tom Johnson », *Journal of Mathematics and Music*, 2025, doi:[10.1080/17459737.2025.2577447](https://doi.org/10.1080/17459737.2025.2577447) — [hal-05391912](https://hal.science/hal-05391912).
  - Toussaint G., *The Geometry of Musical Rhythm: What Makes a “Good” Rhythm Good?*, CRC Press, 2019 (rythmes euclidiens).
- Pages écrites avec l’aide de Claude (Anthropic).

## Licence

Ce projet est distribué sous licence **GNU General Public License v3.0** (GPL-3.0) : voir le fichier [`LICENSE`](LICENSE).

Vous pouvez utiliser, modifier et redistribuer ces pages, à condition que toute version modifiée diffusée reste sous GPL-3.0, avec son code source.
