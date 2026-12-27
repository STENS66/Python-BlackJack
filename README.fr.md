<div align="center">

[🇬🇧 English](README.md) • [🇫🇷 Français](README.fr.md)

# Python-BlackJack

**Copyright © Gaëtan Sencie 2025-2026**
**Tous droits réservés**

**Jeu de Blackjack 6 jeux 100 % hors ligne et axé sur la confidentialité pour Windows et Linux**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9pbgqjn7xhld)
[![Snap Store](https://img.shields.io/badge/Snap%20Store-Linux%20%2F%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://snapcraft.io/python-blackjack)
[![GitHub Releases](https://img.shields.io/badge/GitHub-Releases-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/STENS66/Python-BlackJack/releases)

![100% Offline](https://img.shields.io/badge/Privacy-100%25%20Offline-2ea44f?style=flat-square)
![No Telemetry](https://img.shields.io/badge/Telemetry-Zero-2ea44f?style=flat-square)
![Xbox Controller](https://img.shields.io/badge/Controls-Xbox%20Controller-blue?style=flat-square)
![Zero Network](https://img.shields.io/badge/Security-Zero%20Network-informational?style=flat-square)

</div>

---

## Description

**Python-BlackJack** est un jeu de Blackjack rapide et entièrement **hors ligne**, conçu pour celles et ceux qui souhaitent profiter d'une véritable expérience de casino sans distractions. **Aucun compte à créer, aucune publicité, aucun abonnement, aucune télémétrie** : lancez le jeu et jouez immédiatement.

Retrouvez les règles authentiques du Blackjack à 6 jeux dans une interface haute définition accompagnée d'une ambiance sonore immersive, **avec prise en charge de la manette Xbox**, du clavier, de la souris et du tactile sous **Windows** comme sous **Linux**. Chaque partie s'exécute intégralement sur votre machine, sans connexion Internet ni échange de données.

Malgré son nom historique, Python-BlackJack est développé exclusivement en C# et XAML, en s'appuyant sur UWP sous Windows et sur .NET 8 avec Avalonia UI sous Linux. **Disponible sur le Microsoft Store et le Snap Store**, il offre une expérience de Blackjack légère, fluide et respectueuse de votre vie privée.


## Prévisualisation

![Capture d'écran de l'application Python-BlackJack](https://github.com/STENS66/Python-BlackJack/blob/main/image_app.png?raw=true)

![Capture d'écran de l'application Python-BlackJack](https://github.com/STENS66/Python-BlackJack/blob/main/Capture%20d'%C3%A9cran%202026-07-24%20190940.png?raw=true)


## Compatibilité

Application de bureau conçue pour :

- **Windows** : 10 et 11 (UWP C#/XAML — `64 bits / x64`, `x86`, `ARM64`, PC — compatible manette Xbox).
- **Linux** : Disponible via paquet Snap (`core24`, `.NET 8` / `Avalonia UI` — `amd64` / `arm64`) sur **Ubuntu** et distributions compatibles.


## Fonctionnalités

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


## Utilisation

Pour jouer à **"Python-BlackJack"** :

**1. Lancer le jeu :**
- Ouvrez **Python-BlackJack** sur votre PC Windows ou votre bureau Linux.

**2. Placer vos mises :**
- Utilisez la souris, l'écran tactile, le clavier ou votre manette Xbox pour sélectionner vos jetons (`+$10`, `+$50`, `+$100`, `All In` ou `Clear Bet`) puis validez sur **Deal**.

**3. Jouer la main :**
- Choisissez de **Tirer (*Hit*)**, **Rester (*Stand*)**, **Doubler (*Double*)**, **Séparer (*Split*)**, **Abandonner (*Surrender*)** ou prendre une **Assurance (*Insurance*)** selon votre main et la carte visible du croupier.

**4. Gagner et recommencer :**
- Le croupier tire automatiquement selon les règles officielles (arrêt à 17), les gains sont calculés instantanément et la table se prépare pour la manche suivante.


## Avantages

- **Stabilité Multiplateforme Native :** Construit sur des architectures compilées C#/XAML robustes (**UWP** sur Windows, **.NET 8 + Avalonia UI** sur Linux), garantissant une interface fluide qui ne gèle jamais.
- **Confidentialité Absolue :** Aucun paquet réseau, aucun pistage, aucune donnée ne quitte l'environnement local de l'application.
- **Simplicité Clé en Main :** Paquets autonomes prêts à l'emploi sur le Microsoft Store comme sur le Snap Store, sans configuration ni installation manuelle de dépendances.


## Spécificités Snap Store & Linux (Confinement Strict)

**Expérience Clé en Main & Isolation Noyau (`core24`)** : La version Linux (Snap) est un paquet **« tout-en-un »** autonome fonctionnant en **confinement strict** (isolation imposée au niveau du noyau Linux par AppArmor et seccomp). Elle ne déclare **aucune permission réseau (`0` plug `network`)**, garantissant techniquement une exécution 100 % hors ligne.

💡 **Astuce :** Appuyez sur **`F11`** à tout moment (ou ouvrez le menu hamburger en haut à gauche) pour basculer instantanément entre le **Mode Plein Écran** et le **Mode Fenêtré**.

⚠️ **Note concernant la manette Xbox / Gamepad (permission `joystick`)** : Par sécurité sous confinement strict Snap, l'accès aux périphériques de jeu (`joystick`) n'est pas connecté automatiquement lors de l'installation. Pour jouer avec une manette Xbox ou PC sous Linux, autorisez l'accès **une seule fois** en exécutant cette commande dans votre terminal :

```bash
sudo snap connect python-blackjack:joystick
```

*(Vous pouvez également activer l'autorisation **« Joystick / Manette »** graphiquement depuis l'**Ubuntu App Center** ou dans **Paramètres GNOME → Applications → Python-BlackJack → Permissions**.)*


## Téléchargement

- [Télécharger depuis le Microsoft Store](https://apps.microsoft.com/detail/9pbgqjn7xhld)
- [![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/python-blackjack)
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


## À propos du développeur

**STENS66 | Simple, Private & Offline Software**

Développé par **Gaëtan Sencie**, développeur indépendant et autodidacte basé en Belgique.

STENS66 conçoit des applications de bureau pratiques et respectueuses de la confidentialité pour Windows et Linux. La philosophie de développement met l'accent sur la simplicité, le traitement local et l'indépendance de l'utilisateur, sans complexité superflue ni service cloud obligatoire.

Distribué officiellement sur le **Microsoft Store**, **GitHub** et le **Snap Store**. Découvrez d'autres projets sur [GitHub](https://github.com/STENS66).

Merci de jouer à **"Python-BlackJack"** !
