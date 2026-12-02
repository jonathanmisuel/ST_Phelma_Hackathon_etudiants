# Hackathon ST × Phelma 2026 — kit de départ : ToF multizone, accéléromètre + NanoEdge AI

<p align="center"><img src="docs/logos_partenaires.png" width="720"
  alt="Grenoble INP – Phelma · STMicroelectronics · Chaire Électronique Durable · Tech&amp;Fest"></p>

Construisez un **objet intelligent** avec l'**IA embarquée NanoEdge AI** de STMicroelectronics : un capteur,
une carte STM32, une IA que vous entraînez vous-mêmes, sans caméra ni cloud, tout se calcule dans le
microcontrôleur.

**Matériel** : carte **NUCLEO-L476RG** (STM32L476, Cortex-M4 80 MHz) + une carte d'extension :
- **X-NUCLEO-53L5A1** : capteur de distance ToF **VL53L5CX**, 8×8 zones, 15 mesures par seconde ;
- **X-NUCLEO-IKS01A2** (LSM6DSL) ou **X-NUCLEO-IKS01A3** (LSM6DSO) : accéléromètre et gyroscope.

## Par où commencer ?

👉 **Choisissez un parcours d'une journée.** Il part d'un gabarit prêt à compiler et vous mène, étape par
étape, jusqu'à un projet qui fonctionne : ce que voit le capteur, la construction du signal, la collecte,
l'entraînement dans NanoEdge AI Studio, la reconnaissance sur la carte. À chaque étape, des **expériences**
(un seul réglage à la fois) pour comprendre ce que fait chaque réglage.

| Parcours | Capteur | Ce que fait la carte |
|---|---|---|
| [**Gestes sans contact**](tof_template/PARCOURS_GESTES.md) | ToF (53L5A1) | reconnaît 5 gestes de la main au-dessus du capteur et pilote un diaporama |
| [**Pierre-Feuille-Ciseaux**](tof_template/PARCOURS_PFC.md) | ToF (53L5A1) | joue contre vous, reconnaît votre main, apprend vos habitudes |
| [**Sentinelle**](tof_template/PARCOURS_SENTINELLE.md) | ToF (53L5A1) | surveille une scène et lève une alarme en montrant où elle a changé |
| [**Baguette magique**](mems_template/PARCOURS_BAGUETTE.md) | accéléromètre (IKS01A2 ou IKS01A3) | reconnaît des gestes tracés dans l'air : cercle, Z, V, frappe |
| [**Table qui écoute**](mems_template/PARCOURS_TABLE.md) | accéléromètre (IKS01A3) | reconnaît la zone tapée sur une table, et joue une note |

👉 **Ensuite, votre propre projet** : les guides en questions et réponses
[`tof_template/GUIDE.md`](tof_template/GUIDE.md) et [`mems_template/GUIDE.md`](mems_template/GUIDE.md), et
des idées dans [`idees_tof_nanoedge.md`](idees_tof_nanoedge.md).

## Lire les fichiers `.md`

Les parcours et les guides sont écrits en **Markdown** (`.md`) : du texte avec un peu de mise en forme
(titres, tableaux, réponses à déplier). Pour les lire mis en forme :
- **sur GitHub** : ouvrez le fichier dans la page du dépôt, rien à installer ;
- **dans Visual Studio Code** (gratuit) : ouvrez le fichier, puis **Ctrl+Maj+V** (aperçu dans un onglet) ou
  **Ctrl+K puis V** (aperçu à côté du texte) ; les liens entre fichiers fonctionnent ;
- **dans STM32CubeIDE** : double-clic sur le fichier, onglet *Preview* (les réponses à déplier s'y affichent
  moins bien).

Dans le Bloc-notes, le texte reste lisible, mais sans mise en forme.

## Organisation du dépôt

```
.
├── tof_template/               gabarit ToF : tout le commun, deux fichiers à écrire (signal.c, decision.c)
│   ├── PARCOURS_*.md           les parcours Gestes, Pierre-Feuille-Ciseaux, Sentinelle
│   ├── exemples/               les fichiers de chaque parcours
│   └── GUIDE.md                construire son propre projet, en questions et réponses
├── mems_template/              gabarit accéléromètre (un projet IKS01A2, un projet IKS01A3) : même principe
│   ├── PARCOURS_*.md           les parcours Baguette magique, Table qui écoute
│   ├── exemples/               les fichiers de chaque parcours
│   └── GUIDE.md
├── outils/                     collecte NanoEdge commune (collecte_nanoedge.py + un profil JSON par projet)
├── ST-exemple/                 projets de référence de ST (zip : ToF, IKS01A2, IKS01A3) et leur README
├── cubeide_cible.py            remet la cible MCU des projets CubeIDE (« Not able to get mcu target »)
├── CUBEIDE_IMPORT.md           importer un projet dans CubeIDE sans le casser, et corriger les erreurs
└── idees_tof_nanoedge.md       idées de projets : capteur ToF, accéléromètre, microphone
```

Les gabarits sont des **copies des projets fournis par ST** (`ST-exemple/`), renommées, auxquelles une
application a été ajoutée dans de nouveaux fichiers : voir le `DIFFERENCES_ST.md` de chaque gabarit.

## Avant le hackathon

Les téléchargements et les installations prennent du temps : faites-les **avant**.
- **NanoEdge AI Studio**, le logiciel gratuit de ST qui génère la librairie d'IA (Windows ou Linux) ;
- **STM32CubeIDE**, pour compiler et flasher le firmware ;
- **Python 3**, puis `pip install pyserial`, pour les outils de collecte ;
- un terminal série (Tera Term, PuTTY…).
- facultatif : **Visual Studio Code**, pour lire les parcours mis en forme hors ligne.

Les deux logiciels de ST se téléchargent sur st.com, en général avec un compte myST gratuit : créez-le à
l'avance. Lancez NanoEdge AI Studio une fois après l'installation, pour vérifier qu'il démarre. Clonez ce
dépôt **sur le disque Windows** (par exemple dans `Documents`) :

```
cd $HOME\Documents
git clone https://github.com/jonathanmisuel/ST_Phelma_Hackathon_etudiants.git
```

⚠️ **Sortez les cartes de leur blister avec précaution** : les broches des connecteurs, sous les cartes,
sont pointues. Tenez-les par les bords.

> 📄 **Lisez [`CUBEIDE_IMPORT.md`](CUBEIDE_IMPORT.md)** avant le premier import dans CubeIDE : le seul menu
> à utiliser (*File > Import > Existing Projects into Workspace*), et la correction de chaque erreur.
> **« Not able to get mcu target »** au débogage : clic droit sur le projet > *Close Project*, puis
> `python3 cubeide_cible.py` à la racine du dépôt, puis *Open Project*.

## La démarche NanoEdge AI

1. **Collecter** des exemples avec le firmware en mode `0` et l'outil de collecte (un fichier CSV par
   classe) ;
2. **Générer la librairie** dans NanoEdge AI Studio : *N-Class classification*, cible STM32L476RG,
   benchmark, puis compilation avec **Float ABI hard** et **FPU fpv4-sp-d16** ;
3. **Intégrer** `NanoEdgeAI.h` et `libneai.a` dans le projet, passer en mode `1`, compiler, flasher.

Chaque parcours détaille ces étapes pour son projet.

## Tests sur PC

Le code portable des gabarits et des exemples, et l'outil de collecte, se testent sur PC :

```bash
cd tof_template/tests && make test
cd mems_template/tests && make test
```

| Plateforme | Installer une fois | Lancer, dans `…/tests` |
|---|---|---|
| Linux | `sudo apt install gcc make python3-tk` | `make test` |
| WSL2 | la même chose, dans WSL | `make test` dans WSL, ou `wsl make test` depuis PowerShell |
| Windows | [MSYS2](https://www.msys2.org), puis dans la console **MSYS2 UCRT64** : `pacman -S make mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-python mingw-w64-ucrt-x86_64-tk` | `make test` dans la console MSYS2 UCRT64 (`cd /c/Users/…/tests`) |

Sous Windows, le programme s'appelle `test_host.exe` et le Makefile appelle `python` au lieu de `python3`
(`make test PYTHON=…` pour un autre Python).

## Outils

- Collecte : `python tof_template/tools/template_logger_gui.py` (ou `mems_template/…`), avec `--demo` pour
  la découvrir sans carte ; le profil `tools/profil_collecte.json` décrit vos classes et votre signal
  ([`outils/README.md`](outils/README.md)).
- Reconnaissance : l'outil générique
  [ST_Phelma_Hackathon_tools](https://github.com/JC-Toussaint/ST_Phelma_Hackathon_tools) lit les lignes
  `RESULTAT …` des gabarits.

## Licence

Voir [`LICENSE`](LICENSE). Les fichiers de ST (pilotes, BSP, exemples) restent sous leur propre licence.
