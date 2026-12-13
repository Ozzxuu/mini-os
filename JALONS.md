# mini-os — jalons

Projet d'apprentissage. Cible : PC x86 amorcé en **BIOS legacy**, boot en **assembleur**,
noyau en **C freestanding**. Démarré le 2026-12-10.

---

## Contrat (fixé le 2026-12-10)

1. **Claude ne donne que des jalons.** Objectif, preuve, contrainte. Rien d'autre.
2. **Je cherche la doc moi-même**, je la comprends, je l'applique. Claude ne me donne ni
   référence, ni chapitre, ni nom de structure, ni mise en garde préventive.
3. **Claude n'écrit pas une ligne de ce projet** sans demande explicite de ma part.
4. **L'aide n'existe que si je la demande**, en nommant un niveau (ci-dessous). Si je pars
   dans le mur, Claude me laisse y aller : c'est le plantage qui enseigne.
5. Claude peut en revanche **constater** (état de la machine, ce que dit un dump) et
   **arbitrer une preuve** (jalon atteint ou non) si je le demande.

## Protocole d'aide — je nomme le niveau

| Niveau | Ce que Claude fait |
|---|---|
| **N1** | Orientation : il me dit seulement *où* chercher. Aucune réponse. |
| **N2** | Réfutation : il me dit ce qui est faux dans mon raisonnement, sans dire le juste. |
| **N3** | Analogie : il montre le mécanisme sur un cas voisin, jamais sur le mien. |
| **N4** | Correction : il corrige et explique. |

Par défaut, une demande d'aide sans niveau = **N1**.

## La règle de fer : prédiction écrite avant exécution

Avant **chaque** boot, j'écris dans `JOURNAL.md` ce que je prédis : l'état des registres
qui comptent, ce qui doit s'afficher, et où ça doit fauter si ça faute. **Puis** j'exécute.
**Puis** je compare à ce que montre le débogueur.

L'écart est la donnée. C'est l'écart qu'on exploite, pas le succès.
Un boot qui marche et que je n'avais pas prédit ne compte pas comme un jalon atteint.

---

## État de la machine au 2026-12-10

Relevé par Claude, à re-vérifier moi-même avant de m'en servir.

| Outil                                                                      | État                                                       |
| -------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `git`                                                                      | présent (`/mingw64/bin/git`)                               |
| `python` 3.12                                                              | présent                                                    |
| LLVM 23.1.3 — `clang`, `ld.lld`, `llvm-objcopy`, `llvm-objdump`, `llvm-ar` | présents dans `D:\Dev\llvm-mingw\bin`, **absents du PATH** |
| assembleur dédié                                                           | absent                                                     |
| émulateur machine                                                          | absent                                                     |
| débogueur                                                                  | absent                                                     |
| `make`                                                                     | absent                                                     |
| `wsl`                                                                      | présent                                                    |

---

## Jalons

Chaque jalon : **objectif** (ce qui doit être vrai), **preuve** (comment je le démontre),
**contrainte** (ce que je m'interdis). Le *comment* n'est pas écrit ici : c'est le travail.

### J0 — La chaîne
- **Objectif** — Produire depuis ce PC une image disque brute amorçable, l'exécuter dans un
  émulateur, et y arrêter le CPU avant sa première instruction pour lire son état.
- **Preuve** — Le dump de l'état du CPU arrêté au tout premier instant, collé dans le journal,
  avec mon interprétation de chaque valeur qui ne vaut pas zéro.
- **Contrainte** — Le choix des outils est le mien, et je sais justifier chaque brique
  (pourquoi celle-là, qu'est-ce qu'elle produit exactement).

### J1 — La première instruction à moi
- **Objectif** — Le firmware exécute du code que j'ai écrit.
- **Preuve** — Un caractère de mon choix s'affiche, produit par **mon** code — ni par le
  firmware, ni par l'émulateur. Et je sais dire pourquoi le firmware a accepté de me donner
  la main, à quelle adresse, et dans quel état.
- **Contrainte** — 512 octets. Pas un de plus.

### J2 — Sortir de la cage
- **Objectif** — Exécuter du code qui ne tenait pas dans le premier secteur.
- **Preuve** — Un second message, émis par du code qui n'était pas en mémoire au démarrage et
  que j'y ai amené pendant l'exécution. Je sais dire combien d'octets, depuis où, vers où.
- **Contrainte** — Aucune taille codée en dur que je ne puisse justifier.

### J3 — Le CPU n'est plus celui qui a démarré
- **Objectif** — Changer le mode d'exécution du processeur, et continuer à tourner après.
- **Preuve** — Le débogueur confirme le nouveau mode ; je lui fais afficher les structures que
  le CPU consulte désormais pour interpréter mes adresses, et j'explique chaque champ que j'ai
  rempli. Un message s'affiche depuis ce nouveau mode.
- **Contrainte** — À partir de ce jalon, **plus aucun service du firmware**. Si quelque chose
  s'affiche, c'est que j'ai parlé au matériel.

### J4 — Les fautes deviennent visibles
- **Objectif** — Une instruction illégale ne redémarre plus la machine : mon code l'intercepte
  et la nomme.
- **Preuve** — Je provoque délibérément trois fautes de natures différentes ; chacune affiche
  son identité, l'adresse fautive, et de quoi je déduis la cause.
- **Contrainte** — À partir d'ici, un redémarrage silencieux est un bug, jamais un résultat.

### J5 — Le temps et le monde extérieur
- **Objectif** — Le matériel m'interrompt, et je lui réponds.
- **Preuve** — Un compteur avance seul à une fréquence que j'ai choisie et que je peux
  **prouver** (mesure, pas estimation) ; en parallèle, ce que je tape au clavier s'affiche.
- **Contrainte** — Plus aucune boucle d'attente active dans le noyau.

### J6 — L'adresse n'est plus l'adresse
- **Objectif** — Deux adresses différentes désignent le même octet, une troisième ne désigne
  rien, et c'est moi qui l'ai décidé.
- **Preuve** — Je le démontre à l'écran. Puis je déplace mon noyau à une adresse haute sans
  déplacer son contenu, et il continue de tourner. Je sais dessiner de mémoire le chemin
  complet d'une traduction d'adresse sur ma machine.
- **Contrainte** — Je dois pouvoir provoquer l'accès à la troisième adresse et survivre.

### J7 — La mémoire devient une ressource
- **Objectif** — Le noyau sait combien de mémoire physique existe, laquelle est libre, et sait
  en distribuer et en reprendre.
- **Preuve** — Allocation de taille arbitraire, libération, réallocation qui réutilise la place
  libérée. Plus un test qui épuise la mémoire **proprement** au lieu de corrompre.
- **Contrainte** — J'ai écrit l'allocateur. Rien d'emprunté, rien de recopié.

### J8 — Le privilège change
- **Objectif** — Du code à moi s'exécute sans privilège, et ne **peut pas** faire ce que le
  noyau fait.
- **Preuve** — Ce code tente une opération privilégiée et se fait refuser **par le matériel** —
  pas par un test que j'aurais écrit. Puis il demande un service au noyau, et l'obtient. Le
  débogueur montre le niveau de privilège des deux côtés de la frontière.
- **Contrainte** — Le refus vient du CPU, sinon le jalon n'est pas atteint.

### J9 — Plusieurs choses à la fois
- **Objectif** — Deux tâches progressent sans rien savoir l'une de l'autre.
- **Preuve** — Deux compteurs indépendants avancent ; j'en arrête un sans perturber l'autre ;
  je sais dire exactement ce qui a été sauvegardé et restauré à chaque bascule.
- **Contrainte** — La bascule est préemptive, pas coopérative.

### J10 — (facultatif) 64 bits
- **Objectif** — La même machine, un mode de plus.
- **Preuve** — Le noyau tourne en 64 bits, et j'explique ce que j'ai perdu et gagné au passage.

---

## Hors jalons (plus tard, si l'envie est là)

Système de fichiers, chargement d'un binaire depuis le disque, shell en espace utilisateur,
pilote de stockage réel, multicœur.
