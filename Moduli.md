# Zion-Core: Orchestratore di BlockRock Hyperion
![Build Status](https://github.com/BlockRockAdmin/BlockRock/actions/workflows/ci.yml/badge.svgields.io/badge/license-MITimg.shields.io/badge/Rustion-Core** è il cuore pulsante di BlockRock, l’orchestratore di Hyperion: una piattaforma per la gestione di territori fisici e digitali in orbita.
Scritto in Rust, integra una rete P2P con libp2p, consenso Proof of Authority (PoA), API REST/gRPC, metriche Prometheus e connessione al Nile Testnet di TRON tramite TronGrid per verificare i saldi TRX.

🚀 Ruolo in Hyperion
Rete P2P: Connessioni sicure tramite libp2p (v0.53.0)

API REST: /blocks, /balances, /tron_balance, /health, /modules

gRPC: Servizio TransactionService per comunicazioni ad alte prestazioni

Metriche: Integrazione con Prometheus

TronGrid: Connessione al Nile Testnet per verificare i saldi TRX

🛠️ Prerequisiti
Rust (nightly): rustup install nightly

Cargo: Usa cargo +nightly

Node.js (opzionale, per frontend): >= 16.x

Android NDK (opzionale, per moduli Android): r26b

Chiave TronGrid: [Richiedi qui](https://www.trongrid.io/)

Docker (opzionale): >= 20.x

grpcurl: Per testare gRPC

Python 3 e base58: pip install base58 in ambiente virtuale

⚡ Installazione Rapida
Clona il repository:

bash
git clone git@github.com:BlockRockAdmin/BlockRock.git
cd BlockRock/zion-core
Configura ambiente Python (per conversione indirizzi TRON):

bash
cd ~/Documents/BlockRock
python3 -m venv venv
source venv/bin/activate
pip install base58
Configura variabili d’ambiente:

Crea .env nella root del progetto:

text
TRONGRIDAPIKEY=la_tua_api_key
TRON_ADDRESS=il_tuo_indirizzo_tron
Ottieni una chiave API su [TronGrid Dashboard](https://www.trongrid.io/dashboard)

Crea indirizzo TRON su [NileEX](https://nileex.io/) o [TronLink](https://www.tronlink.org/)

Richiedi TRX di test dal [faucet](https://nileex.io/faucet)

Carica le variabili:

bash
source ~/Documents/BlockRock/.env
Script di avvio (run_node.sh):

bash
nano ~/Documents/BlockRock/run_node.sh
bash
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
bash
chmod +x ~/Documents/BlockRock/run_node.sh
~/Documents/BlockRock/run_node.sh
Compila manualmente (opzionale):

bash
cargo +nightly build --release --bin node
🧪 Test e API
API REST:

bash
curl http://localhost:8000/health
curl http://localhost:8000/blocks
curl http://localhost:8000/balances
curl http://localhost:8000/tron_balance
curl http://localhost:8000/modules
Output attesi:

/health: OK

/blocks: [] o lista di blocchi JSON

/balances: [] o lista (indirizzo, saldo)

/tron_balance: Saldo TRX (es. 4000.0)

/modules: YAML dei moduli

gRPC:

bash
grpcurl -plaintext -d '{"id": "test"}' localhost:50051 blockrock.TransactionService/GetTransaction
TronGrid (test diretto):

bash
source ~/Documents/BlockRock/.env
curl -H "TRON-PRO-API-KEY: $TRONGRIDAPIKEY" -X POST "https://nile.trongrid.io/wallet/getaccount" -d '{"address": "'$TRON_ADDRESS'", "visible": true}'
Conversione indirizzo TRON:

bash
source ~/Documents/BlockRock/venv/bin/activate
python -c "import base58; print('0x' + base58.b58decode('$TRON_ADDRESS')[1:-4].hex())"
Dashboard Web:

Apri nel browser: http://localhost:8000/static/index.html

🧩 Struttura del Progetto
text
zion-core/
├── Cargo.toml
├── build.rs
├── modules/
│   └── blockchain/
│       └── modules.yaml
├── proto/
│   └── zion.proto
├── src/
│   ├── api/
│   │   ├── mod.rs
│   │   ├── rest.rs
│   │   ├── grpc.rs
│   │   └── prometheus.rs
│   ├── bin/
│   │   └── node.rs
│   ├── config.rs
│   ├── network/
│   │   └── p2p.rs
│   └── main.rs
├── static/
│   └── index.html
🩺 Troubleshooting
Errore “TRONGRIDAPIKEY environment variable not set”

Verifica che .env sia presente e caricato.

Controlla permessi: chmod 644 ~/Documents/BlockRock/.env

Converti in formato Unix se necessario: dos2unix ~/Documents/BlockRock/.env

Esporta manualmente:

bash
export TRONGRIDAPIKEY=la_tua_api_key
export TRON_ADDRESS=il_tuo_indirizzo_tron
Saldo TRON 0.0 o errore su /tron_balance

Verifica la validità dell’indirizzo su [TronScan](https://nile.tronscan.org/)

Debugga la risposta TronGrid (vedi sopra)

Errore “Address already in use”

Trova il processo: lsof -i :8000 oppure lsof -i :50051

Termina: kill -9 <PID>

Errore 404 su /modules

Crea: mkdir -p modules/blockchain && touch modules/blockchain/modules.yaml

Errore “ModuleNotFoundError: No module named 'base58'”

Attiva l’ambiente virtuale e installa: pip install base58

Errore “static non trovato”

Crea: zion-core/static/index.html

Build fallita su Rocket/libp2p/reqwest

Aggiorna Rust: rustup update nightly

Verifica versioni in Cargo.toml:

text
[dependencies]
libp2p = "0.53.0"
rocket = "0.5.1"
reqwest = { version = "0.11", features = ["json"] }
serde_json = "1.0"
📊 Script di Riepilogo
Per generare un riepilogo dello stato del progetto:

bash
nano ~/Documents/BlockRock/summary.sh
bash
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
bash
chmod +x ~/Documents/BlockRock/summary.sh
~/Documents/BlockRock/summary.sh
🤝 Contribuire
Consulta il file CONTRIBUTING.md nella directory principale per le linee guida.
Licenza: MIT (vedi LICENSE.md).

📬 Contatti & Community
Email: [team@blockrock.dev](mailto:team@blockrock.dev)

Sito: https://blockrock.dev/

[GitHub Issues](https://github.com/BlockRockAdmin/BlockRock/issues)

[GitHub Sponsors](https://github.com/sponsors/BlockRockAdmin)

"La fenice di Zion-Core orchestra la sinfonia di Hyperion, brandendo Excalibur per conquistare territori orbitali!"