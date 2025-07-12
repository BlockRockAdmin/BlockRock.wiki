# blockrock-core

blockrock-core è il cuore blockchain del progetto BlockRock: un nodo peer-to-peer scritto in Rust, leggero, sicuro ed estendibile. Gestisce la validazione delle transazioni, il consenso Proof of Authority (PoA), la memorizzazione decentralizzata e l’interazione con altri moduli tramite API.

## Funzionalità principali

- **Blockchain P2P:** ogni istanza è un nodo della rete distribuita.
- **Consenso Proof of Authority (PoA):** validazione rapida e sicura delle transazioni.
- **Storage decentralizzato:** dati e blocchi gestiti localmente, sincronizzati tra nodi.
- **Hashing SHA-256:** sicurezza crittografica per blocchi e transazioni.
- **API REST:** endpoint per interagire con la blockchain (es. zion-core, dashboard Nexus).
- **Estendibilità:** pronto per cross-chain, smart contract, bridge Tron.

## Installazione

### Prerequisiti

- Rust 1.76+ (https://rustup.rs/)
- Linux, macOS o Windows (consigliato Linux/Debian 12+)
- (Opzionale) Docker per esecuzione containerizzata

### Setup rapido

1. Clona il repository principale BlockRock:
```
git clone https://github.com/BlockRockAdmin/BlockRock.git
cd BlockRock/blockrock-core
```

2. Compila il nodo blockchain:
```
cargo build --release
```

3. Avvia il nodo:
```
cargo run --release
```
Il nodo si connetterà automaticamente alla rete P2P locale (o testnet, se configurata).

## Configurazione

- Tutte le impostazioni (porta, storage, chiavi, peer) sono configurabili tramite `config.yaml` o variabili d’ambiente.
- Esempio per la chiave TronGrid (se usata in bridge):
```
export TRONGRIDAPIKEY=la_tua_api_key
```
## API & Interfacce
```
- **REST API** (porta configurabile, default 8000):
- `/blocks` – Elenco dei blocchi
- `/balances` – Saldi degli indirizzi
- `/transaction` – Invia una nuova transazione
- `/status` – Stato del nodo
```
- **gRPC:** endpoint avanzati (vedi README di zion-core).
```
## Troubleshooting

- **Errore di build Rocket/libp2p:** usa Rust 1.76+ e versioni corrette in `Cargo.toml`.
- **Nodo non si connette:** verifica peer e porte sul firewall.
- **Crash su startup:** controlla file di configurazione e permessi di scrittura.

# Zion-Core: Orchestratore di Hyperion
zion-core è l’orchestratore di BlockRock Hyperion: gestisce territori fisici e digitali in orbita, integrando P2P, PoA, REST/gRPC, metriche Prometheus e connessione a TronGrid (Nile Testnet) per saldi TRX.

Funzionalità chiave

Rete P2P: libp2p (v0.53.0)

API REST: /blocks, /balances, /tron_balance, /health, /modules

gRPC: servizio TransactionService

Prometheus: metriche

TronGrid: verifica saldi TRX

Installazione

Prerequisiti

Rust (nightly): rustup install nightly

Cargo: usa cargo +nightly

Node.js (opzionale, per frontend): >= 16.x

Android NDK (opzionale): r26b

Chiave TronGrid: https://www.trongrid.io/

Docker (opzionale): >= 20.x

grpcurl: per test gRPC

Python 3 e base58: pip install base58 in ambiente virtuale

Setup rapido

Clona il repository
git clone [git@github.com](mailto:git@github.com):BlockRockAdmin/BlockRock.git
cd BlockRock/zion-core

Configura ambiente Python (conversione indirizzi TRON)
cd ~/Documents/BlockRock
python3 -m venv venv
source venv/bin/activate
pip install base58

Configura variabili d’ambiente
Crea .env nella root del progetto:
TRONGRIDAPIKEY=la_tua_api_key
TRON_ADDRESS=il_tuo_indirizzo_tron

Ottieni una chiave API su TronGrid Dashboard, crea un indirizzo TRON su NileEX o TronLink, richiedi TRX di test dal faucet.

Carica le variabili:
source ~/Documents/BlockRock/.env

Script di avvio (opzionale)
Crea run_node.sh:
#!/bin/bash
set -e
ENV_FILE=~/Documents/BlockRock/.env
if [ ! -f "$ENV_FILE" ]; then
echo "Error: .env file not found at $ENV_FILE"
exit 1
fi
set -a
source "$ENV_FILE"
set +a
echo "TRONGRIDAPIKEY=$TRONGRIDAPIKEY"
echo "TRON_ADDRESS=$TRON_ADDRESS"
cd ~/Documents/BlockRock/zion-core
cargo +nightly run --release --bin node

Rendi eseguibile:
chmod +x ~/Documents/BlockRock/run_node.sh
~/Documents/BlockRock/run_node.sh

Compila manualmente (opzionale):
cargo +nightly build --release --bin node

Test e API

API REST:
curl http://localhost:8000/health
curl http://localhost:8000/blocks
curl http://localhost:8000/balances
curl http://localhost:8000/tron_balance
curl http://localhost:8000/modules

Output attesi:
/health: OK
/blocks: [] o lista di blocchi JSON
/balances: [] o lista (indirizzo, saldo)
/tron_balance: saldo TRX (es. 4000.0)
/modules: YAML dei moduli

gRPC:
grpcurl -plaintext -d '{"id": "test"}' localhost:50051 blockrock.TransactionService/GetTransaction

TronGrid (test diretto):
source ~/Documents/BlockRock/.env
curl -H "TRON-PRO-API-KEY: $TRONGRIDAPIKEY" -X POST "https://nile.trongrid.io/wallet/getaccount" -d '{"address": "'$TRON_ADDRESS'", "visible": true}'

Conversione indirizzo TRON:
source ~/Documents/BlockRock/venv/bin/activate
python -c "import base58; print('0x' + base58.b58decode('$TRON_ADDRESS')[1:-4].hex())"

Dashboard Web:
Apri nel browser: http://localhost:8000/static/index.html

Struttura del Progetto

zion-core/
├── Cargo.toml
├── build.rs
├── modules/
│ └── blockchain/
│ └── modules.yaml
├── proto/
│ └── zion.proto
├── src/
│ ├── api/
│ │ ├── mod.rs
│ │ ├── rest.rs
│ │ ├── grpc.rs
│ │ └── prometheus.rs
│ ├── bin/
│ │ └── node.rs
│ ├── config.rs
│ ├── network/
│ │ └── p2p.rs
│ └── main.rs
├── static/
│ └── index.html

Troubleshooting

TRONGRIDAPIKEY non impostata: verifica .env e permessi (chmod 644), esporta manualmente se necessario.

Saldo TRON 0.0 o errore: verifica indirizzo su TronScan, controlla risposta TronGrid.

Address already in use: trova processo (lsof -i :8000), termina (kill -9 <PID>).

404 su /modules: crea modules/blockchain/modules.yaml.

ModuleNotFoundError: No module named 'base58': attiva ambiente virtuale, installa base58.

static non trovato: crea zion-core/static/index.html.

Build fallita Rocket/libp2p/reqwest: aggiorna Rust, controlla versioni in Cargo.toml:
[dependencies]
libp2p = "0.53.0"
rocket = "0.5.1"
reqwest = { version = "0.11", features = ["json"] }
serde_json = "1.0"

Script di Riepilogo

Per generare un riepilogo dello stato:
nano ~/Documents/BlockRock/summary.sh

#!/bin/bash
echo "BlockRock Project Summary"
echo "------------------------"
echo "Date: $(date)"
echo "Git Branch: $(git rev-parse --abbrev-ref HEAD)"
echo "Git Commit: $(git rev-parse --short HEAD)"
echo "Cargo Version: $(cargo --version)"
echo "Rust Version: $(rustc --version)"
echo "Node Status:"
curl -s http://localhost:8000/health || echo "Node not running"
echo "Tron Balance:"
curl -s http://localhost:8000/tron_balance || echo "Failed to get tron_balance"
echo "Blocks:"
curl -s http://localhost:8000/blocks || echo "Failed to get blocks"
echo "Balances:"
curl -s http://localhost:8000/balances || echo "Failed to get balances"
echo "Modules:"
curl -s http://localhost:8000/modules || echo "Failed to get modules"
echo "------------------------"

chmod +x ~/Documents/BlockRock/summary.sh
~/Documents/BlockRock/summary.sh

Contribuire

Consulta il file CONTRIBUTING.md nella directory principale per le linee guida.
Licenza: MIT (LICENSE.md).

Contatti & Community

Email: [team@blockrock.dev](mailto:team@blockrock.dev)

Sito: blockrock.dev

GitHub Issues: https://github.com/BlockRockAdmin/BlockRock/issues

GitHub Sponsors: https://github.com/sponsors/BlockRockAdmin

La fenice di Zion-Core orchestra la sinfonia di Hyperion, brandendo Excalibur per conquistare territori orbitali!