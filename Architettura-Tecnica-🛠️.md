## BlockRock

BlockRock è un ecosistema blockchain open-source, modulare e scalabile, progettato per unire tecnologie avanzate: blockchain P2P, IoT su smartphone, machine learning, gamification e interoperabilità cross-chain. L’infrastruttura è orchestrata da Zion, che coordina moduli come LifeForge (app Android), IoT, ML/AI e dispositivi fisici (myCobot 280, Meta Quest 3).

### 🛠️ Tecnologie Principali

- **Rust**: Blockchain, P2P, orchestrazione (`blockrock-core`, `zion-core`)
- **Kotlin**: App Android (`LifeForge`), nodi IoT
- **Python**: ML/AI, ClearML per tracking esperimenti e modelli
- **Rocket 0.5.x**: Backend API REST (Rust)
- **libp2p 0.53.x**: Networking P2P decentralizzato
- **Chart.js 4.4.x & Tailwind CSS**: Dashboard web e visualizzazione dati
- **Android NDK r26b**: Build e deploy su Samsung S9/S9+/Note9 (Android 13)
- **TronGrid REST API**: Integrazione con Tron Nile Testnet (token BRK, dati IoT)
- **ClearML**: Tracking esperimenti ML, versionamento dataset IoT
- **Prometheus**: Monitoraggio e metriche server Rust

# 🧩 Struttura Modulare

## blockrock-core:
- Logica blockchain
- Consenso Proof of Authority (PoA)
- Validazione transazioni
- Storage decentralizzato
- Hashing SHA-256.

## zion-core:
- Orchestratore
- API REST (Rocket)
- Bridge Tron
- Dashboard web
- P2P (libp2p)
- Endpoint gRPC
- Monitoraggio Prometheus.

## LifeForge:
- App Android gamificata (Kotlin, Jetpack Compose)
- Raccolta dati GPS
- Dialoghi ramificati (Yarn Spinner)
- Missioni narrative.

## IoT:
- Nodi su smartphone (Samsung S9)
- Raccolta dati GPS
- Sensori energia solare (prototipo)
- Comunicazione P2P.

## Neoterra Nexus:
- Layer narrativo-sociale
- Dashboard avatar dinamico
- Automazione domestica
- Autenticazioni continue
- Interfaccia AR/VR futura.

## ML/AI:
- ClearML per tracciamento esperimenti
- Modelli ML (es. DistilBERT su EEG)
- Integrazione con dati IoT.

## Integrazione Tron:
- Premi blockchain
- Token BRK
- Interoperabilità cross-chain (futuro bridge Rubic/Router Nitro).

## Dispositivi Fisici:
- myCobot 280 (ROS2)
- Meta Quest 3 (WebXR)
- Espansione futura per robotica e realtà aumentata.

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

# Stato Attuale (Giugno 2025)

## Ambiente di sviluppo:
- Debian 12 su VirtualBox/WSL2
- Rust 1.76+
- Rocket 0.5.x
- libp2p 0.53.x
- Android Studio 2025
- Android NDK r26b
- ClearML
- Prometheus

## Backend:
- Consenso PoA, validazione transazioni (es. Alice → Bob: 30.0)
- Endpoint REST: `/blocks`, `/balances`, `/tronbalance/<address>`
- Dashboard web con Chart.js/Tailwind, grafici saldi BlockRock+TRON

## IoT:
- Prototipo raccolta GPS su Samsung S9
- Sensori energia solare in sviluppo

## Tron:
- Query saldo Nile Testnet
- Token BRK Q3 2025
- Bridge cross-chain pianificato

## ML/AI:
- ClearML operativo
- Dataset IoT versionati
- Modelli EEG in sviluppo

## Connettività:
- Testata su Starlink per nodi remoti
- Server solari in roadmap

# Difficoltà e Strategie

## Difficoltà elevate:
- Blockchain P2P in Rust: richiede competenze su sistemi distribuiti, networking avanzato, sicurezza, gestione chiavi e firme digitali.
- IoT su smartphone: sviluppo mobile, cross-compilazione Rust per Android, raccolta dati real-time, validazione dati.
- Integrazione Tron: uso di TronGrid REST API, gestione chiavi, smart contract Solidity, sicurezza cross-chain.
- ML/AI: gestione esperimenti, tracciamento dataset, inferenza su dati IoT reali.
- Gamification/Narrativa: design RPG, UI/UX moderna, missioni ramificate, ispirazione anime/videogiochi.
- Dispositivi fisici: comunicazione ROS2, WebXR, gRPC.
- Modularità Zion: coordinamento moduli, versionamento, test di integrazione.

## Strategie consigliate:
1. Sessioni dedicate: 1-2 settimane per modulo (es. Zion Core, LifeForge, IoT).
2. Sessioni di integrazione: ogni 2-3 settimane, test tra moduli (es. LifeForge ↔ Zion ↔ Tron).
3. Check-in settimanali: revisione progressi, aggiornamento roadmap, risoluzione blocchi.
4. Versionamento: branch separati per ogni modulo, pull request e merge su main dopo test.
5. ClearML: tracciamento esperimenti ML, dataset, configurazioni sistema.
6. Prometheus: monitoraggio server, alert su crash o anomalie.
7. Kanban GitHub Project: gestione task, priorità, stato avanzamento.

# Ambienti di Sviluppo consigliati

## Rust/Zion Core:
- Debian 12 (VM o WSL2)
- Rust 1.76+
- Rocket
- libp2p
- tonic
- prometheus
- VS Code con Rust Analyzer

## Kotlin/Android (LifeForge):
- Android Studio 2025
- Android NDK r26b
- Jetpack Compose
- Firebase
- Yarn Spinner
- Samsung S9/S9+/Note9

## Python/ML (ClearML, EEG):
- Anaconda
- ClearML
- PyTorch
- MNE-Python
- ambiente conda dedicato

## Tron/Blockchain:
- Account Nile Testnet
- TronLink (Chrome)
- client REST (reqwest in Rust)
- smart contract Solidity

## Dispositivi:
- Samsung S9 per nodi IoT
- Emotiv Insight (EEG)
- myCobot 280
- Meta Quest 3

# Consigli pratici

## Inizia con MVP:
- Priorità a Zion Core, LifeForge, IoT GPS, Tron
- Dashboard web anche minimale per testare i dati in tempo reale

## Documenta tutto:
- Aggiorna README, Wiki, e Kanban su GitHub a ogni milestone

## Backup frequenti:
- Mantieni backup locali e su cloud prima di ogni reset/push importante

## Automatizza test e build:
- Usa GitHub Actions o script locali per build, test, push e deploy

## Community:
- Partecipa a forum Rust, Android, ML, TRON DAO per supporto e feedback

# Roadmap Tecnica
### Modulo
| Tempo Stimato    | Stato                          |
|------------------|--------------------------------|
| Zion Core        | 2-4 settimane                 | ✅ Completato prototipo        |
| LifeForge        | 4-8 settimane                 | 🟡 In sviluppo                 |
| IoT Nodi        | 2-4 settimane                 | 🟡 Prototipo GPS               |
| Tron Integration  | 2-4 settimane                 | 🟡 In corso                    |
| ML/AI            | 2-4 settimane                 | ⏳ Futuro                      |
| Dispositivi      | 4-6 settimane                 | ⏳ Futuro                      |
| Neoterra Nexus   | 4-6 settimane                 | ⏳ Futuro                      |

### Hardware consigliato
- **Sviluppo:** Surface 6, HP OMEN, Ryzen AI 9 HX 370, PC con 8-16GB RAM, SSD 256GB+
- **Test IoT:** Samsung S9/S9+/Note9 (Android 13)
- **ML/AI:** GPU discreta consigliata per training avanzato (opzionale)
- **Robotica/AR:** myCobot 280, Meta Quest 3 (futuro)

### Integrazione Tron e Bridge Cross-Chain
- **API REST TronGrid:** per query saldi, transazioni, bridge token BRK.
- **TronLink:** gestione chiavi, firma transazioni, interazione frontend.
- **Bridge cross-chain:** pianificato (Rubic, Router Nitro, JustMoney, WinkLink oracolo).
- **Sicurezza:** validazione firme digitali, snapshot regolari, audit smart contract.
