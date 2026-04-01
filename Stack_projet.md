🎵 LiveRust - Live Coding Music Environment

Crée de la musique en direct en écrivant du code, propulsé par Rust.

🎯 Vision

LiveRust est un environnement de live coding musical permettant de composer et modifier de la musique en temps réel via un langage simple et expressif.

Inspiré de TidalCycles et Sonic Pi, mais construit entièrement en Rust pour des performances maximales et une latence minimale.

✨ Aperçu du langage

```rust // Définir le tempo bpm(128)

// Créer des patterns track "kick" { pattern: "x . . . x . . ." sample: "kick_heavy" volume: 0.9 }

track "synth" { notes: "C4 E4 G4 A4" wave: sine attack: 0.1 reverb: 0.6 }

// Modifier en live → changement instantané track "kick" { pattern: "x . x . x . x ." } ```

🏗️ Architecture

``` ┌─────────────────────────────────────────────┐ │ UI Layer │ │ Éditeur │ Visualiseur │ └───────────────────┬─────────────────────────┘ │ ┌───────────────────▼─────────────────────────┐ │ Core Engine │ │ Lexer → Parser → AST → Interpréteur │ └───────────────────┬─────────────────────────┘ │ ┌────────────┼────────────┐ ▼ ▼ ▼ Sequencer Synthétiseur Effets BPM/Patterns Oscillateurs Reverb/Delay │ │ │ └────────────┼────────────┘ ▼ ┌─────────────────┐ │ Audio Engine │ │ CPAL + Fundsp │ └────────┬────────┘ ▼ 🔊 Carte Son ```

🛠️ Stack Technique
Composant	Technologie	Rôle
Audio I/O	cpal	Accès carte son
Synthèse	fundsp	Oscillateurs & DSP
Samples	rodio	Lecture fichiers audio
Parser	nom ou pest	Parsing du langage custom
UI	tauri + React	Interface éditeur
Visualiseur	egui	Waveform & beats
Concurrence	tokio	Threads audio / UI
Hot Reload	notify	Watch fichiers en live
🗺️ Roadmap
🟢 Phase 1 — Fondations Audio

Durée estimée : 6-8 semaines Objectif : Faire sonner Rust

Milestone 1.1 - Setup & Premier Son
Initialiser le projet Rust
Intégrer cpal
Générer une sine wave basique
Comprendre la gestion des buffers audio
Output son stable sans crackling
Milestone 1.2 - Synthèse Sonore
Intégrer fundsp
Implémenter les oscillateurs
Sine wave
Square wave
Sawtooth wave
Triangle wave
Système d'enveloppes ADSR
Attack
Decay
Sustain
Release
Mixer plusieurs oscillateurs
Milestone 1.3 - Samples & Séquenceur
Charger des fichiers audio (WAV, MP3)
Implémenter rodio pour la lecture
Créer un clock BPM précis
Premier séquenceur basique
Jouer des patterns en boucle
Mixer samples + synthèse
Milestone 1.4 - Stabilité Audio
Gestion des threads audio (priorité haute)
Minimiser la latence
Tests de stabilité longue durée
Aucun crash audio
🟡 Phase 2 — Le Langage Custom

Durée estimée : 6-8 semaines Objectif : Écrire du code qui fait de la musique

Milestone 2.1 - Design du Langage
Définir la syntaxe complète
Documenter toutes les commandes
Définir les types de données
Notes (C4, D#3, etc.)
Patterns rythimiques ("x . x .")
Valeurs numériques (BPM, volume)
Waveforms (sine, square, saw)
Cas limites et gestion d'erreurs
Milestone 2.2 - Lexer
Intégrer nom ou pest
Tokenisation du code source
Identifier tous les tokens
Keywords (track, bpm, wave...)
Literals (nombres, strings, notes)
Symbols ({ } : , ...)
Tests unitaires du lexer
Milestone 2.3 - Parser & AST
Créer les structures AST en Rust
Parser les tokens → AST
Gérer les erreurs de syntaxe
Messages d'erreur clairs
Tests unitaires du parser
Milestone 2.4 - Interpréteur
Walker d'AST
Connecter AST → Audio Engine
Exécuter commandes basiques
bpm()
track {}
pattern:
notes:
Variables et état global
Milestone 2.5 - Hot Reload ⭐
Intégrer notify pour watch fichiers
Re-parser sans couper le son
Transition smooth entre deux versions
Si erreur → garder l'état précédent
Feedback instantané (< 50ms)
🟠 Phase 3 — Interface Utilisateur

Durée estimée : 4-6 semaines Objectif : Un environnement de performance

Milestone 3.1 - Éditeur de Code
Setup Tauri + React ou Egui
Éditeur de code intégré
Syntax highlighting du langage custom
Numérotation des lignes
Affichage des erreurs inline
Raccourcis clavier (eval, stop, etc.)
Milestone 3.2 - Visualiseur
Visualiseur waveform en temps réel
Visualiseur patterns/beats
Grid rythmique
Highlight de la beat courante
VU mètre par track
Visualiseur fréquences (FFT)
Milestone 3.3 - UX Live Performance
Mode plein écran
Thème sombre (essentiel pour la scène)
Font monospace lisible
Taille de police ajustable
Affichage BPM et temps
Indicateur de statut audio
🔴 Phase 4 — Effets & Polish

Durée estimée : 4 semaines Objectif : Un son professionnel

Milestone 4.1 - Effets Audio
Reverb
Delay
Low-pass filter
High-pass filter
Distortion
Compression
Chorus / Flanger
Chaîner les effets
Milestone 4.2 - Langage Avancé
Fonctions personnalisées
Variables globales
Conditions et boucles
Randomisation contrôlée
Autocomplétion dans l'éditeur
Snippets de code
Milestone 4.3 - Optimisation
Profiling des performances
Optimiser le thread audio
Réduire la latence globale
Tests de charge
Milestone 4.4 - Extras (Bonus)
Export audio (WAV/MP3)
Enregistrement de session
Import de samples custom
Partage de patterns
Documentation interactive
📅 Timeline Globale

``` Mois 1-2 ██████████░░░░░░░░░░ Phase 1 - Audio Mois 3-4 ░░░░░██████████░░░░░ Phase 2 - Langage Mois 5 ░░░░░░░░░░░████░░░░░ Phase 3 - UI Mois 6 ░░░░░░░░░░░░░░░████░ Phase 4 - Polish ```

⚠️ Défis Techniques

``` 🔴 Latence Audio → Gestion fine des buffers → Thread audio en priorité maximale → Objectif : < 10ms de latence

🔴 Hot Reload Sans Coupure → Double buffering de l'état → Transition atomique → Jamais crasher le son

🔴 Précision du BPM → Clock haute résolution → Éviter la dérive temporelle → Synchronisation parfaite

🔴 Erreurs en Live → Ne jamais crasher sur erreur → Rollback automatique → Message d'erreur non bloquant ```

🚀 Démarrage Rapide

```bash

Cloner le projet

git clone https://github.com/username/liverust cd liverust

Installer les dépendances

cargo build

Lancer l'application

cargo run

Lancer les tests

cargo test ```

📁 Structure du Projet

``` liverust/ ├── src/ │ ├── main.rs │ ├── audio/ │ │ ├── engine.rs # Moteur audio principal │ │ ├── synth.rs # Oscillateurs & synthèse │ │ ├── sampler.rs # Gestion des samples │ │ ├── sequencer.rs # BPM & patterns │ │ └── effects.rs # Effets audio │ ├── lang/ │ │ ├── lexer.rs # Tokenisation │ │ ├── parser.rs # Parsing → AST │ │ ├── ast.rs # Structures AST │ │ └── interpreter.rs # Exécution │ ├── ui/ │ │ ├── editor.rs # Éditeur de code │ │ └── visualizer.rs # Visualiseur audio │ └── core/ │ ├── state.rs # État global │ └── hotreload.rs # Hot reload engine ├── samples/ # Samples audio par défaut ├── examples/ # Exemples de code LiveRust │ ├── basic_beat.lr │ ├── ambient.lr │ └── techno.lr ├── docs/ # Documentation ├── tests/ # Tests d'intégration ├── Cargo.toml └── README.md ```

🎯 Objectifs de Performance
Métrique	Objectif
Latence audio	< 10ms
Hot reload	< 50ms
CPU en idle	< 5%
CPU en performance	< 30%
RAM	< 200MB
📖 Ressources & Inspiration
TidalCycles - Live coding référence
Sonic Pi - Pour débuter
CPAL Docs - Audio en Rust
Fundsp Docs - DSP en Rust
The Audio Programmer
📜 License

MIT License - Libre d'utiliser, modifier et distribuer.

"Code is music, music is code" 🎵🦀