# Python-BlackJack
**Available on Microsoft Store (Windows) • Available on Snap Store (Linux)**

# Copyright © Gaëtan Sencie 2025-2026
# All rights reserved.

## Description

**Python-BlackJack** is a fast-paced and fully **offline** Blackjack game designed for players who simply want to enjoy authentic casino-style gameplay without distractions. **No accounts**, **no advertisements**, **no subscriptions**, and **no telemetry**. Just launch the game and play.

Experience classic 6-deck Blackjack with high-definition visuals, immersive casino audio, **Xbox controller support**, and smooth gameplay on both **Windows and Linux**. Whether you play a quick hand or a long session, everything runs entirely on your device with no internet connection required.

Despite its historical name, Python-BlackJack is developed entirely in C# and XAML, using native UWP technology on Windows and .NET 8 with Avalonia UI on Linux. Available **on the Microsoft Store and Snap Store**, it delivers a lightweight, privacy-focused Blackjack experience that remains fast, responsive, and completely under your control.


## Preview

![Screenshot of the Python-BlackJack app](https://github.com/STENS66/Python-BlackJack/blob/main/image_app.png?raw=true)

![Screenshot of the Python-BlackJack app](https://github.com/STENS66/Python-BlackJack/blob/main/Capture%20d'%C3%A9cran%202026-07-24%20190940.png?raw=true)


### Compatibility

Desktop application designed for:

- **Windows**: 10 and 11 (UWP C#/XAML — `x64` / `x86` / `ARM64`, PC — Xbox controller supported).
- **Linux**: Available via Snap package (`core24`, `.NET 8` / `Avalonia UI` — `amd64` / `arm64`) on **Ubuntu** and compatible distributions.


### Features

- **Total Privacy & Strictly Offline Execution:** All gameplay runs 100% locally without an internet connection, telemetry, or cloud dependency. Your virtual bankroll is stored strictly locally on your device (with an instant `$1000` reset dialog if your balance reaches `$0`).

- **Authentic 6-Deck Casino Blackjack Rules:**
  - **Real Casino Probabilities:** Full 312-card shoe (6 decks) shuffled via Fisher-Yates and automatically reshuffled at casino cut-card depth.
  - **Complete Action Set:** Supports **Hit**, **Stand**, **Double Down** (including on split hands), **Split**, **Late Surrender** (half-bet return), **3:2 Natural Blackjack** payouts, and **2:1 Insurance** whenever the dealer shows an Ace.

- **Xbox Controller, Keyboard & Mouse/Touch Support:**
  - **Full 2D Spatial Navigation:** Complete D-Pad and Left Analog Stick integration (native WinRT input on Windows and SDL2 GameController support with hot-plugging on Linux), alongside directional keyboard navigation.
  - **Unified Rounded Focus Visuals & In-Game Menu:** Smart programmatic focus prevents focus loss across phase transitions, displays unified rounded Gold focus borders tailored to every chip and action button, and provides a full controller-navigable top-left menu (*Pause/Play Music*, *Windowed / Full Screen Mode* on Linux, *Exit*).

- **Immersive Polyphonic Audio Experience:**
  - **Casino Ambiance & Low-Latency SFX:** Continuous looping casino background music strictly independent from overlapping polyphonic sound effects (`AudioGraph` on Windows / `OpenAL Soft` + `mpg123` 5-channel card-dealing pool on Linux).

- **Optimized 1080p / 4K UI Scaling:**
  - **Fixed-Resolution Layout:** Native `1920x1080` casino table wrapped in a uniform `Viewbox` that scales crisply to any window or screen resolution, up to 4K monitors and TV displays.


### Usage

To play **"Python-BlackJack"**:

**1. Launch the Game:**
- Open **Python-BlackJack** on your Windows PC or Linux desktop.

**2. Place Your Bets:**
- Use your mouse, touch screen, keyboard, or Xbox controller to select your chips (`+$10`, `+$50`, `+$100`, `All In`, or `Clear Bet`) and click **Deal**.

**3. Play the Hand:**
- Choose to **Hit**, **Stand**, **Double**, **Split**, **Surrender**, or take **Insurance** based on your cards and the dealer's visible upcard.

**4. Win and Repeat:**
- The dealer plays automatically according to standard casino rules (standing on 17), payouts are credited immediately, and you are ready for the next round.


### Advantages

- **Native Multi-Platform Stability:** Built on native compiled C#/XAML stacks (**UWP** on Windows, **.NET 8 + Avalonia UI** on Linux), ensuring an instant, zero-freeze user interface.
- **Absolute Privacy:** Zero network sockets, zero analytics, and zero data leaving your local application environment.
- **Turnkey Simplicity:** Self-contained Store packages requiring zero external runtime or manual dependency installation.


### Snap Store & Linux Specifics (Strict Confinement)

**Turnkey All-in-One Package & Kernel-Level Isolation**: The Linux (Snap) edition is packaged on `core24` as a self-contained **"all-in-one"** application under **strict confinement** (enforced at the Linux kernel level via AppArmor and seccomp). It declares **zero network permissions (`0` `network` plug)**, mathematically guaranteeing 100% offline execution.

💡 **Tip:** Press **`F11`** at any time (or open the top-left hamburger menu) to toggle seamlessly between **Full Screen** and **Windowed Mode**.

⚠️ **Note regarding Xbox / Gamepad Controllers (`joystick` permission)**: Because the application runs inside a strictly confined Snap sandbox, Linux does not auto-connect gaming controllers by default. To play with an Xbox or PC controller on Linux, grant access **once** by running this command in your terminal:

```bash
sudo snap connect python-blackjack:joystick
```

*(Alternatively, open **Ubuntu App Center** or **GNOME Settings → Applications → Python-BlackJack → Permissions** and enable the **Joystick** permission.)*


## Download

- [Download from Microsoft Store](https://apps.microsoft.com/detail/9pbgqjn7xhld?hl=fr-FR&gl=BE)
- [![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/python-blackjack)
- Or via the terminal:

```bash
sudo snap install python-blackjack
```

- [GitHub Releases](https://github.com/STENS66/Python-BlackJack/releases)


## Contact

- Email: app.sencie@gmail.com
- Project Page: [Python-BlackJack](https://github.com/STENS66/Python-BlackJack)
- Bug Reports & Support: [GitHub Issues](https://github.com/STENS66/Python-BlackJack/issues)
- LinkedIn: [Gaëtan Sencie](https://www.linkedin.com/in/ga%C3%ABtan-sencie-applications-python)
- GitHub: [STENS66](https://github.com/STENS66)

Thank you for playing **"Python-BlackJack"**!

---

## References & Keywords

Developed by **Gaëtan Sencie**, Python developer.

**Python-BlackJack** is officially available on the **Microsoft Store**, **GitHub**, and the **Snap Store**, ensuring reliable and validated distribution.

**Keywords**: Blackjack, Offline Casino Game, Privacy-first app, Zero-Network, UWP, Windows 10, Windows 11, Linux, Snap, Snap Store, Strict Confinement, Ubuntu, C#, XAML, .NET 8, Avalonia UI, SDL2, OpenAL, Xbox Controller Support, Spatial Navigation, Local game, 4K UI Scaling.

---

# Python-BlackJack - Version française
**Disponible sur le Microsoft Store (Windows) • Disponible sur le Snap Store (Linux)**

# Copyright © Gaëtan Sencie 2025-2026
# Tous droits réservés.


## Description

**Python-BlackJack** est un jeu de Blackjack rapide et entièrement **hors ligne**, conçu pour celles et ceux qui souhaitent profiter d'une véritable expérience de casino sans distractions. **Aucun compte à créer, aucune publicité, aucun abonnement, aucune télémétrie** : lancez le jeu et jouez immédiatement.

Retrouvez les règles authentiques du Blackjack à 6 jeux dans une interface haute définition accompagnée d'une ambiance sonore immersive, **avec prise en charge de la manette Xbox**, du clavier, de la souris et du tactile sous **Windows** comme sous **Linux**. Chaque partie s'exécute intégralement sur votre machine, sans connexion Internet ni échange de données.

Malgré son nom historique, Python-BlackJack est développé exclusivement en C# et XAML, en s'appuyant sur UWP sous Windows et sur .NET 8 avec Avalonia UI sous Linux. **Disponible sur le Microsoft Store et le Snap Store**, il offre une expérience de Blackjack légère, fluide et respectueuse de votre vie privée.


## Prévisualisation

![Capture d'écran de l'application Python-BlackJack](https://github.com/STENS66/Python-BlackJack/blob/main/image_app.png?raw=true)

![Capture d'écran de l'application Python-BlackJack](https://github.com/STENS66/Python-BlackJack/blob/main/Capture%20d'%C3%A9cran%202026-07-24%20190940.png?raw=true)


### Compatibilité

Application de bureau conçue pour :

- **Windows** : 10 et 11 (UWP C#/XAML — `64 bits / x64`, `x86`, `ARM64`, PC — compatible manette Xbox).
- **Linux** : Disponible via paquet Snap (`core24`, `.NET 8` / `Avalonia UI` — `amd64` / `arm64`) sur **Ubuntu** et distributions compatibles.


### Fonctionnalités

- **Confidentialité Totale & Exécution 100 % Hors Ligne :** Toutes les parties se jouent exclusivement en local, sans aucune connexion internet, télémétrie ni dépendance cloud. Votre capital virtuel (*bankroll*) est sauvegardé uniquement en local sur votre machine (avec proposition de réinitialisation immédiate à `$1000` si votre solde atteint `$0`).

- **Règles Authentiques de Casino (Sabot de 6 Jeux) :**
  - **Probabilités Réelles :** Sabot complet de 312 cartes (6 jeux) mélangé par algorithme de Fisher-Yates et remélangé automatiquement selon les standards de casino.
  - **Actions Complètes :** Prise en charge de **Tirer (*Hit*)**, **Rester (*Stand*)**, **Doubler (*Double Down*, y compris après un Split)**, **Séparer (*Split*)**, **Abandonner (*Surrender*, remboursement de la moitié de la mise)**, paiement **3:2** sur Blackjack naturel et **Assurance (*Insurance* 2:1)** lorsque le croupier montre un As.

- **Support Manette Xbox, Clavier & Souris / Tactile :**
  - **Navigation Spatiale 2D Complète :** Intégration native de la croix directionnelle (D-Pad) et du stick analogique gauche (WinRT sous Windows et SDL2 avec branchement à chaud sous Linux), ainsi que de la navigation directionnelle au clavier.
  - **Retour Visuel Unifié & Menu Intégré :** Gestion programmatique du focus évitant toute perte de contrôle lors des changements de phase, bordures de focus dorées épousant parfaitement la forme arrondie de chaque jeton et bouton, et menu hamburger intégralement navigable à la manette (*Pause/Play Music*, *Mode Fenêtré / Plein Écran* sous Linux, *Exit*).

- **Expérience Audio Polyphonique Immersive :**
  - **Ambiance Casino & Effets Basse Latence :** Musique d'ambiance continue en boucle strictement indépendante des effets sonores polyphoniques (`AudioGraph` sous Windows / `OpenAL Soft` + `mpg123` avec pool de 5 canaux de distribution de cartes sous Linux).

- **Mise à l'Échelle UI Optimisée 1080p / 4K :**
  - **Résolution Virtuelle Fixe :** Table native `1920x1080` encapsulée dans une `Viewbox` uniforme s'adaptant avec une netteté parfaite à toutes les tailles d'écran, jusqu'aux moniteurs et téléviseurs 4K.


### Utilisation

Pour jouer à **"Python-BlackJack"** :

**1. Lancer le jeu :**
- Ouvrez **Python-BlackJack** sur votre PC Windows ou votre bureau Linux.

**2. Placer vos mises :**
- Utilisez la souris, l'écran tactile, le clavier ou votre manette Xbox pour sélectionner vos jetons (`+$10`, `+$50`, `+$100`, `All In` ou `Clear Bet`) puis validez sur **Deal**.

**3. Jouer la main :**
- Choisissez de **Tirer (*Hit*)**, **Rester (*Stand*)**, **Doubler (*Double*)**, **Séparer (*Split*)**, **Abandonner (*Surrender*)** ou prendre une **Assurance (*Insurance*)** selon votre main et la carte visible du croupier.

**4. Gagner et recommencer :**
- Le croupier tire automatiquement selon les règles officielles (arrêt à 17), les gains sont calculés instantanément et la table se prépare pour la manche suivante.


### Avantages

- **Stabilité Multiplateforme Native :** Construit sur des architectures compilées C#/XAML robustes (**UWP** sur Windows, **.NET 8 + Avalonia UI** sur Linux), garantissant une interface fluide qui ne gèle jamais.
- **Confidentialité Absolue :** Aucun paquet réseau, aucun pistage, aucune donnée ne quitte l'environnement local de l'application.
- **Simplicité Clé en Main :** Paquets autonomes prêts à l'emploi sur le Microsoft Store comme sur le Snap Store, sans configuration ni installation manuelle de dépendances.


### Spécificités Snap Store & Linux (Confinement Strict)

**Expérience Clé en Main & Isolation Noyau (`core24`)** : La version Linux (Snap) est un paquet **« tout-en-un »** autonome fonctionnant en **confinement strict** (isolation imposée au niveau du noyau Linux par AppArmor et seccomp). Elle ne déclare **aucune permission réseau (`0` plug `network`)**, garantissant techniquement une exécution 100 % hors ligne.

💡 **Astuce :** Appuyez sur **`F11`** à tout moment (ou ouvrez le menu hamburger en haut à gauche) pour basculer instantanément entre le **Mode Plein Écran** et le **Mode Fenêtré**.

⚠️ **Note concernant la manette Xbox / Gamepad (permission `joystick`)** : Par sécurité sous confinement strict Snap, l'accès aux périphériques de jeu (`joystick`) n'est pas connecté automatiquement lors de l'installation. Pour jouer avec une manette Xbox ou PC sous Linux, autorisez l'accès **une seule fois** en exécutant cette commande dans votre terminal :

```bash
sudo snap connect python-blackjack:joystick
```

*(Vous pouvez également activer l'autorisation **« Joystick / Manette »** graphiquement depuis l'**Ubuntu App Center** ou dans **Paramètres GNOME → Applications → Python-BlackJack → Permissions**.)*


## Téléchargement

- [Télécharger depuis le Microsoft Store](https://apps.microsoft.com/detail/9pbgqjn7xhld?hl=fr-FR&gl=BE)
- [![Get it from the Snap Store](https://snapcraft.io/static/images/badges/fr/snap-store-black.svg)](https://snapcraft.io/python-blackjack)
- Ou via le terminal :

```bash
sudo snap install python-blackjack
```

- [GitHub Releases](https://github.com/STENS66/Python-BlackJack/releases)


## Contact

- Email : app.sencie@gmail.com
- Page du projet : [Python-BlackJack](https://github.com/STENS66/Python-BlackJack)
- Signalement de bugs & Support : [GitHub Issues](https://github.com/STENS66/Python-BlackJack/issues)
- LinkedIn : [Gaëtan Sencie](https://www.linkedin.com/in/ga%C3%ABtan-sencie-applications-python)
- GitHub : [STENS66](https://github.com/STENS66)

Merci de jouer à **"Python-BlackJack"** !

---

## Références & Mots-clés

Développé par **Gaëtan Sencie**, développeur Python.

**Python-BlackJack** est officiellement disponible sur le **Microsoft Store**, **GitHub** et le **Snap Store**, garantissant une diffusion fiable et validée.

**Mots-clés** : Blackjack, Jeu de casino hors ligne, Application respectueuse de la vie privée, Zéro réseau, UWP, Windows 10, Windows 11, Linux, Snap, Snap Store, Confinement strict, Ubuntu, C#, XAML, .NET 8, Avalonia UI, SDL2, OpenAL, Support manette Xbox, Navigation spatiale, Jeu local, Mise à l'échelle 4K.
