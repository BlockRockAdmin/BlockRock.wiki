L'architettura di BlockRock è **modulare** e **scalabile**, progettata per supportare diverse tecnologie e future espansioni.

# 🛠️ Tecnologie Principali

- **Linguaggi di Programmazione:**  
  - Rust (blockchain e P2P)  
  - Kotlin (app Android)  
  - Python (ML e AI)
- **Blockchain:**  
  - Rete P2P con consenso Proof of Authority (PoA)
- **IoT:**  
  - Smartphone (es. Samsung S9) come nodi, raccolta dati GPS ed energia solare
- **Frontend:**  
  - Dashboard web con [Chart.js 4.4.0](https://www.chartjs.org/) e [Tailwind CSS](https://tailwindcss.com/)
- **Backend:**  
  - [Rocket 0.5.0 (Rust)](https://rocket.rs/) per gli endpoint API
- **Networking:**  
  - [libp2p 0.53.0](https://libp2p.io/) per la comunicazione P2P decentralizzata
- **Android:**  
  - [Android NDK r26b](https://developer.android.com/ndk) per il deployment su dispositivi Android
- **ML/AI:**  
  - [ClearML](https://clear.ml/) per il tracciamento degli esperimenti e l'addestramento dei modelli
- **Integrazione Blockchain:**  
  - Tron (Nile Testnet) tramite [TronGrid REST API](https://nile.trongrid.io)

# 🧩 Struttura Modulare

Il progetto è organizzato in diversi moduli chiave:
---
# PROTOTIPO:
### Zion Core - Prototipo Iniziale
- **Data**: 24 Maggio 2025
- **Stato**: Configurato ambiente con Nano (evidenziazione sintassi Rust), GDB per debug, e Cargo con dipendenze (Rocket 0.5.0-rc.2, libp2p 0.53.0, tonic 0.8, prometheus 0.13). Risolto errore push con chiave SSH ED25519. Aggiunto Zion Core come sottocartella separata nel branch zion-core-prototype. Blockrock-core non modificato.
---

- **BlockRock Core:**  
  La blockchain e la rete P2P (Rust)

- **BlockRock IoT:**  
  Funzionalità dei nodi IoT (Rust/Kotlin)
- **LifeForge:**  
  App Android gamificata (Kotlin)
- **Neoterra Nexus:**  
  Strato sociale e narrativo (integrato nei moduli)
- **Integrazione Tron:**  
  Premi blockchain e funzionalità cross-chain
- **Dispositivi Fisici:**  
  Futura integrazione con dispositivi come myCobot 280 e Meta Quest 3

# 📊 Stato Attuale

Al **26 aprile 2025**, BlockRock ha raggiunto i seguenti traguardi:

- **Ambiente di Sviluppo:**  
  Debian 12 su VirtualBox, Rust 1.76+
- **Deployment Android:**  
  Funzionante su Samsung S9/S9+/Note9 (Android 13) tramite server Rocket
- **Funzionalità Core:**  
  - Hashing SHA-256  
  - Consenso Proof of Authority (PoA)  
  - Validazione delle transazioni (es. Alice → Bob: 30.0)  
  - Backend Rocket con endpoint `/blocks` e `/balances`  
  - Frontend web con grafici a barre Chart.js per i saldi
- **Progressi IoT:**  
  Supporto GPS aggiunto (prototipo), sensori di energia solare in sviluppo
- **Integrazione Tron:**  
  In corso—token BRK e dati IoT sulla blockchain Tron (Q3 2025)
- **Connettività:**  
  Testata con Starlink per P2P remoto
