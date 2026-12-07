# menos-code (`menos-code-app-mac`)   **[Releases](https://github.com/FAAB-EXPERT/menos-code-app-mac/releases)** 

> **IDE Desktop léger, rapide et propulsé par l'IA** — Construit avec **Tauri v2** pour macOS.

<img width="2752" height="1536" alt="menos-code" src="https://github.com/user-attachments/assets/b5e821af-0dfb-4388-a2f3-34820059f851" />
---

## Quoi ?

**menos-code** est un environnement de développement intégré (IDE) desktop conçu avec **Tauri v2**, pensé pour offrir une expérience fluide, réactive et à très faible empreinte mémoire :

- **Explorateur de fichiers local** avec glisser-déposer bidirectionnel (Finder / Bureau ↔ Explorateur ↔ Chat IA).
- **Éditeur de code** moderne (Monaco Editor), notebooks Jupyter, prévisualisation LaTeX/PDF et serveur local intégré.
- **Terminal intégré natif** et **pilotage d'agents IA en ligne de commande (CLI)** (Gemini CLI, Mistral Vibe, Codex, Claude Code, Antigravity) sans ralentir la machine.
- **Authentification Google Sign-In requise au premier lancement** : l'accès à l'espace de travail s'active après connexion avec votre compte Google ; une fois authentifié, votre session est persistée localement afin de vous permettre de travailler en local même en cas de coupure Internet temporaire.

> *Ce dépôt public (`menos-code-app-mac`) est dédié uniquement à la distribution du binaire macOS compilé (aucun code source).*

<img width="1680" height="1033" alt="Capture d’écran 2026-12-07 à 01 07 36" src="https://github.com/user-attachments/assets/e58e9c0f-829c-4afa-a9c9-02767c346575" />

---

## Qui ?

### Public cible
- Développeurs et ingénieurs logiciels souhaitant un IDE natif léger assisté par agents IA.
- Analystes data, chercheurs, économistes et étudiants travaillant sur des projets locaux, notebooks ou documents PDF/LaTeX.
- Chefs de projets techniques recherchant un poste de travail rapide, même sur des configurations matérielles anciennes.

### Concepteur, Fondateur & Formateur
- **Nom :** **KOFFIÉ FABIEN MICHAËL** — *Économiste expert en études de développement, audit opérationnel, management stratégique et ingénierie de prompts IA*
- **Téléphone / WhatsApp :** `+225 07 48 08 82 73 9` (`07480882739`)
- **Email :** [fabien.frikupgeneration@gmail.com](mailto:fabien.frikupgeneration@gmail.com)
- **LinkedIn :** [https://www.linkedin.com/in/fabien-michaël-koffié-76a156128/](https://www.linkedin.com/in/fabien-micha%C3%ABl-koffi%C3%A9-76a156128/)
- **GitHub :** [https://github.com/FAAB-EXPERT](https://github.com/FAAB-EXPERT)

---

## Où ?

- **Téléchargement officiel :** disponible directement dans l'onglet **[Releases](https://github.com/FAAB-EXPERT/menos-code-app-mac/releases)** à droite de ce dépôt GitHub (`FAAB-EXPERT/menos-code-app-mac`).
- **Plateforme :** macOS (**macOS 12+** sur Mac **Intel** et compatible **Apple Silicon** via Rosetta 2 / universel).

---
<img width="1680" height="1033" alt="Capture d’écran 2026-12-07 à 01 05 16" src="https://github.com/user-attachments/assets/5f96a271-a9a0-4d51-b5db-467fd930062f" />

## Quand ?

- **Version actuelle :** `v1.0.0` — disponible immédiatement en téléchargement libre.

---

## Comment ? (Guide d'installation sur macOS)

1. Rendez-vous dans l'onglet **[Releases](https://github.com/FAAB-EXPERT/menos-code-app-mac/releases)** et téléchargez le fichier d'installation **`menos-code_1.0.0_x64.dmg`** (ou `.zip`).
2. Double-cliquez sur le fichier `.dmg` téléchargé pour monter l'image disque.
3. Glissez l'application **`menos-code.app`** dans le dossier **`Applications`**.
4. Lors du premier lancement, si macOS affiche une alerte concernant un développeur non identifié :
   - Ouvrez **Réglages Système > Confidentialité et sécurité** ;
   - Cliquez sur **« Ouvrir quand même »** en face du message concernant `menos-code`.
5. Sur l'écran d'accueil, cliquez sur **« Se connecter avec Google »**, sélectionnez votre compte Gmail dans votre navigateur et validez pour débloquer l'IDE.

---

## Pourquoi ?

Offrir toute la puissance d'un environnement de développement moderne assisté par des agents IA directement en local, avec :
- une **empreinte mémoire et CPU minimale** grâce au noyau Rust / WebView de Tauri v2 (accessible même sur des Mac anciens) ;
- un **accès sécurisé** dès le lancement via **Google Sign-In (Firebase Authentication)** et une continuité de travail locale hors-ligne.
<img width="1680" height="1033" alt="Capture d’écran 2026-12-07 à 01 12 13" src="https://github.com/user-attachments/assets/a8072130-c1f0-4539-b566-87ce0f50c828" />
