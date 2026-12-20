```
git clone https://github.com/luxaecosystem/luxa-chain.git
cd luxa-chain
git checkout v1.0.0
make install
```
```
mkdir -p $HOME/.luxa/cosmovisor/genesis/bin
cp $HOME/go/bin/luxad $HOME/.luxa/cosmovisor/genesis/bin
```
```
ln -s $HOME/.luxa/cosmovisor/genesis $HOME/.luxa/cosmovisor/current -f
sudo ln -s $HOME/.luxa/cosmovisor/current/bin/luxad /usr/local/bin/luxad -f
```
```
mkdir -p $HOME/.luxa/cosmovisor/upgrades/v2.0.0/bin
wget https://github.com/luxaecosystem/luxa-chain/releases/download/v2.0.0/luxad
chmod +x luxad
mv luxad $HOME/.luxa/cosmovisor/upgrades/v2.0.0/bin/
```
```
wget https://github.com/luxaecosystem/luxa-chain/releases/download/v2.0.0/libwasmvm.x86_64.so
sudo mv libwasmvm.x86_64.so /usr/lib/libwasmvm.x86_64.so
sudo ldconfig
```
```
$HOME/.luxa/cosmovisor/upgrades/v2.0.0/bin/luxad version --long | grep -e commit -e version
```
```
luxad version --long | grep -e commit -e version
```
```
luxad init Vinjan.Inc --chain-id luxa-1
```
```
curl -s https://luxaecosystem.xyz/genesis.json > $HOME/.luxa/config/genesis.json
```
```
curl -L https://snapshot.vinjan-inc.com/luxa/genesis.json > $HOME/.luxa/config/genesis.json
```
```
curl -L https://snapshot.vinjan-inc.com/luxa/addrbook.json > $HOME/.luxa/config/addrbook.json
```
```
PORT=149
sed -i -e "s%:26657%:${PORT}57%" $HOME/.luxa/config/client.toml
sed -i -e "s%:26658%:${PORT}58%; s%:26657%:${PORT}57%; s%:6060%:${PORT}60%; s%:26656%:${PORT}56%; s%:26660%:${PORT}60%" $HOME/.luxa/config/config.toml
sed -i -e "s%:1317%:${PORT}17%; s%:9090%:${PORT}90%" $HOME/.luxa/config/app.toml
```
```
peers="c6eb98f7a65a5fd23ef5c9004d792ec9a8e0b803@51.170.130.74:26656"
sed -i -e "s/^persistent_peers *=.*/persistent_peers = \"$peers\"/" $HOME/.luxa/config/config.toml
sed -i -e "s/^minimum-gas-prices *=.*/minimum-gas-prices = \"0.001uluxa\"/" $HOME/.luxa/config/app.toml
```
```
sed -i \
-e 's|^pruning *=.*|pruning = "custom"|' \
-e 's|^pruning-keep-recent *=.*|pruning-keep-recent = "100"|' \
-e 's|^pruning-keep-every *=.*|pruning-keep-every = "0"|' \
-e 's|^pruning-interval *=.*|pruning-interval = "20"|' \
$HOME/.luxa/config/app.toml
```
```
sed -i 's|^indexer *=.*|indexer = "null"|' $HOME/.luxa/config/config.toml
```
```
sudo tee /etc/systemd/system/luxad.service > /dev/null << EOF
[Unit]
Description=luxa
After=network-online.target
[Service]
User=vinjan
WorkingDirectory=/home/vinjan
ExecStart=/home/vinjan/go/bin/cosmovisor run start
Restart=on-failure
RestartSec=3
LimitNOFILE=65535
Environment="DAEMON_HOME=/home/vinjan/.luxa"
Environment="DAEMON_NAME=luxad"
Environment="UNSAFE_SKIP_BACKUP=true"
[Install]
WantedBy=multi-user.target
EOF
```
```
sudo tee /etc/systemd/system/luxad.service > /dev/null << EOF
[Unit]
Description=luxa
After=network-online.target
[Service]
User=$USER
ExecStart=$(which cosmovisor) run start
Restart=on-failure
RestartSec=3
LimitNOFILE=65535
Environment="DAEMON_HOME=$HOME/.luxa"
Environment="DAEMON_NAME=luxad"
Environment="UNSAFE_SKIP_BACKUP=true"
[Install]
WantedBy=multi-user.target
EOF
```
```
sudo systemctl daemon-reload
sudo systemctl enable luxad
sudo systemctl restart luxad
sudo journalctl -u luxad -f -o cat
```
```
luxad status 2>&1 | jq .sync_info
```
```
luxad tx slashing unjail --from wallet --chain-id luxa-1 --gas-adjustment=1.5 --gas=auto --gas-prices=0.0025uluxa --keyring-backend file
```
```
luxad q bank balances $(luxad keys show wallet -a --keyring-backend file)
```
```
luxad tendermint show-validator
```
```
nano $HOME/.luxa/validator.json
```
```
luxad tx staking create-validator $HOME/.luxa/validator.json \
--from wallet \
--keyring-backend file \
--chain-id luxa-1 \
--gas-prices=0.0025uluxa \
--gas-adjustment=1.5 \
--gas=auto
```
```
luxad tx staking edit-validator \
--new-moniker "Vinjan.Inc" \
--identity 7C66E36EA2B71F68 \
--website="https://vinjan-inc.com" \
--from wallet \
--keyring-backend file \
--chain-id luxa-1 \
--commission-rate=0.1 \
--gas-prices=0.0025uluxa \
--gas-adjustment=1.5 \
--gas=auto
```
```
luxad tx distribution withdraw-rewards $(luxad keys show wallet --bech val -a --keyring-backend file) --commission --from wallet --chain-id luxa-1 --gas-adjustment=1.5 --gas=auto --gas-prices=0.0025uluxa --keyring-backend file
```
```
luxad tx gov vote 3 yes --from wallet --chain-id luxa-1 --gas-adjustment=1.5 --gas=auto --gas-prices=0.0025uluxa --keyring-backend file
```
```
sudo systemctl stop luxad
sudo systemctl disable luxad
sudo rm /etc/systemd/system/luxad.service
sudo systemctl daemon-reload
rm -f $(which luxad)
rm -rf .luxa
rm -rf luxa-chain
```
