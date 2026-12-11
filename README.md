# menos-code (`menos-code-app`)

> **IDE Desktop léger, rapide et propulsé par l'IA** — Construit avec **Tauri v2** pour **macOS**, **Windows** et **Linux**.

---

## Quoi ?

**menos-code** est un environnement de développement intégré (IDE) desktop conçu avec **Tauri v2**, pensé pour offrir une expérience fluide, réactive et à très faible empreinte mémoire :

- **Explorateur de fichiers local** avec glisser-déposer bidirectionnel (Finder / Bureau ↔ Explorateur ↔ Chat IA).
- **Éditeur de code** moderne (Monaco Editor), notebooks Jupyter, prévisualisation LaTeX/PDF et serveur local intégré.
- **Terminal intégré natif** et **pilotage d'agents IA en ligne de commande (CLI)** (Gemini CLI, Mistral Vibe, Codex, Claude Code, Antigravity) sans ralentir la machine.
- **Authentification Google Sign-In requise au premier lancement** : l'accès à l'espace de travail s'active après connexion avec votre compte Google ; une fois authentifié, votre session est persistée localement afin de vous permettre de travailler en local même en cas de coupure Internet temporaire.

> *Ce dépôt public (`menos-code-app`) est dédié uniquement à la distribution des binaires compilés (aucun code source).*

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

- **Téléchargement officiel :** disponible directement dans l'onglet **[Releases](https://github.com/FAAB-EXPERT/menos-code-app/releases)** à droite de ce dépôt GitHub (`FAAB-EXPERT/menos-code-app`).
- **Plateformes prises en charge :**
  - **macOS Apple Silicon** (`aarch64-apple-darwin`) : `.dmg`
  - **macOS Intel** (`x86_64-apple-darwin`, macOS 12+) : `.dmg`
  - **Windows 64-bit** (`x86_64-pc-windows-msvc`) : `.exe` (installateur NSIS) et `.msi` (FR / EN)
  - **Linux 64-bit** (`x86_64-unknown-linux-gnu`) : `.deb` et `.AppImage`

---

## Quand ?

- **Version actuelle :** `v1.0.0` — disponible immédiatement en téléchargement libre.

---

## Comment ? (Guide d'installation)

### macOS (Apple Silicon & Intel)
1. Téléchargez **`menos-code_1.0.0_aarch64.dmg`** (Apple Silicon M1/M2/M3/M4) ou **`menos-code_1.0.0_x64.dmg`** (Mac Intel) depuis **[Releases](https://github.com/FAAB-EXPERT/menos-code-app/releases)**.
2. Ouvrez l'image disque `.dmg` et glissez **`menos-code.app`** dans **`Applications`**.
3. Si macOS affiche une alerte développeur non identifié au premier lancement : ouvrez **Réglages Système > Confidentialité et sécurité** et cliquez sur **« Ouvrir quand même »**.

### Windows 64-bit
1. Téléchargez **`menos-code_1.0.0_x64-setup.exe`** (ou **`menos-code_1.0.0_x64_fr-FR.msi`** / **`en-US.msi`**) depuis **[Releases](https://github.com/FAAB-EXPERT/menos-code-app/releases)**.
2. Lancez l'installateur et suivez l'assistant.

### Linux 64-bit
- **Debian / Ubuntu (`.deb`) :** `sudo dpkg -i menos-code_1.0.0_amd64.deb`
- **AppImage (universel) :** `chmod +x menos-code_1.0.0_amd64.AppImage && ./menos-code_1.0.0_amd64.AppImage`

### Première connexion
- Sur l'écran d'accueil, cliquez sur **« Se connecter avec Google »**, choisissez votre compte Gmail dans le navigateur et validez pour débloquer l'IDE.

---

## Pourquoi ?

Offrir toute la puissance d'un environnement de développement moderne assisté par des agents IA directement en local sur **macOS, Windows et Linux**, avec une empreinte mémoire minimale et un accès sécurisé via **Google Sign-In (Firebase Authentication)**.
