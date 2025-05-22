
# 🚀 Benvenuto nel Wiki di BlockRock!

Questa pagina offre una panoramica approfondita del progetto **BlockRock**: obiettivi, architettura tecnica, stato attuale e come puoi contribuire.  
BlockRock è un ambizioso progetto blockchain open-source che trasforma gli smartphone in nodi IoT, si integra con la blockchain Tron e punta all’interoperabilità cross-chain, il tutto ispirato da epiche narrazioni e elementi di gamification.

---

## 📚 Sommario

- [Cos'è BlockRock?](#cosè-blockrock)
- [Visione e Obiettivi del Progetto](#visione-e-obiettivi-del-progetto)
- [Architettura Tecnica](#architettura-tecnica)
- [Stato Attuale](#stato-attuale)
- [Roadmap](#roadmap)
- [Ispirazione e Narrazione](#ispirazione-e-narrazione)
- [Come Contribuire](#come-contribuire)
- [Licenza](#licenza)

---

## Cos'è BlockRock?

**BlockRock** è una piattaforma blockchain leggera, sicura e decentralizzata, sviluppata da zero in Rust.  
Trasforma smartphone di uso comune (es. Samsung S9) in nodi IoT che raccolgono dati reali come GPS ed energia solare.  
Questi nodi formano una rete peer-to-peer (P2P), contribuendo a un ecosistema sostenibile e guidato dalla community.

**Integrazione:**  
BlockRock si integra con la blockchain Tron (Nile Testnet) tramite l’API REST TronGrid e mira a un’interoperabilità cross-chain futura attraverso ponti come Rubic o Router Nitro.

### ✨ Caratteristiche Principali

- **Blockchain P2P:** Rete decentralizzata dove gli smartphone fungono da nodi IoT.
- **Raccolta Dati IoT:** Raccoglie dati GPS ed energia solare (con piani per ulteriori sensori).
- **Integrazione con Tron:** Tokenizzazione a basso costo e premi futuri tramite il token BRK.
- **Focus sulla Sostenibilità:** Server alimentati a energia solare e connettività Starlink.
- **Gamification & Narrazione:** Ispirato a personaggi come P (Lies of P), Vash (Trigun), Guts (Berserk), Levi ed Eren (Attack on Titan), Sung Jin-Woo (Solo Leveling).

---

## 🌍 Visione e Obiettivi del Progetto

BlockRock mira a rivoluzionare l’intersezione tra IoT e blockchain creando una rete globale e decentralizzata di nodi basati su smartphone.

**Obiettivi:**

- Creare una piattaforma sostenibile e a basso costo dove gli utenti contribuiscono con dati e guadagnano premi.
- Costruire un ecosistema guidato dalla community con governance decentralizzata.
- Raggiungere l’interoperabilità cross-chain (es. Tron, Ethereum, Polygon).
- Espandere le capacità IoT (es. sensori per temperatura e qualità dell’aria).
- Offrire un’esperienza narrativa in cui gli utenti sono “Forgiatori del Destino”, guidati da personaggi epici attraverso missioni gamificate.

---

## 🏗️ Architettura Tecnica

L'architettura di BlockRock è **modulare** e **scalabile**, progettata per supportare diverse tecnologie e future espansioni.

### 🛠️ Tecnologie Principali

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

---

### 🧩 Struttura Modulare

Il progetto è organizzato in diversi moduli chiave:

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

---

## 📊 Stato Attuale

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

---

## 🗺️ Roadmap

Lo sviluppo di BlockRock è strutturato in traguardi trimestrali:

| Trimestre  | Progresso                                | Stato      |
|------------|------------------------------------------|------------|
| Q1 2025    | Validazione transazioni e backend        | ✅ Completato |
| Q2 2025    | Deployment Android e prototipo GPS       | ✅ Completato |
| Q2 2025    | Implementazione rete P2P                 | ✅ Completato |
| Q3 2025    | Integrazione Tron e Raspberry Pi         | 🟡 Pianificato |
| Q4 2025    | Sensori energia solare e token BRK       | ⏳ Futuro      |

---

## 🎭 Ispirazione e Narrazione

BlockRock non è solo un progetto tecnico, ma un'esperienza narrativa ispirata a personaggi epici di anime e videogiochi.  
Queste ispirazioni plasmano la gamification e le interazioni degli utenti:

- **P (Lies of P):** Rappresenta le scelte morali (verità vs procrastinazione)
- **Vash (Trigun):** Promuove equilibrio e benessere
- **Guts (Berserk):** Simbolo di resilienza di fronte alle sfide
- **Levi ed Eren (Attack on Titan):** Ispirano precisione e decisioni radicali
- **Sung Jin-Woo (Solo Leveling):** Incarna crescita e progressione

Attraverso lo strato **Neoterra Nexus**, gli utenti intraprendono missioni, fanno scelte e guadagnano premi, contribuendo a una rete decentralizzata e sostenibile.

---

## 🤝 Come Contribuire

BlockRock è un progetto guidato dalla community e i contributi sono benvenuti!  
Ecco come puoi partecipare:

1. **Fork del Repository:**  
   Crea una copia del progetto.
2. **Crea un Branch:**  
   Usa un nome descrittivo (es. `feature-miglioramenti-gps`).
3. **Commit delle Modifiche:**  
   Scrivi messaggi di commit chiari.
4. **Apri una Pull Request:**  
   Invia le tue modifiche per la revisione.

Per maggiori dettagli, consulta il nostro file [CONTRIBUTING.md](link-al-file-contributing).

---

## 📝 Licenza

BlockRock è rilasciato sotto la **Licenza MIT** ([LICENSE.md](LICENSE.md)).  
Questo progetto è sperimentale e **non raccoglie dati personali**.

---

> _Per domande, suggerimenti o segnalazioni, apri una issue su GitHub!_

