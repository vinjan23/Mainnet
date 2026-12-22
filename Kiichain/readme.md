```
cd $HOME
rm -rf kiichain
git clone https://github.com/KiiChain/kiichain.git
cd kiichain
git checkout v6.1.0
make install
```
```
mkdir -p $HOME/.kiichain/cosmovisor/genesis/bin
cp $HOME/go/bin/kiichaind $HOME/.kiichain/cosmovisor/genesis/bin/
```
```
sudo ln -s $HOME/.kiichain/cosmovisor/genesis $HOME/.kiichain/cosmovisor/current -f
sudo ln -s $HOME/.kiichain/cosmovisor/current/bin/kiichaind /usr/local/bin/kiichaind -f
```
### Update
```
cd $HOME
rm -rf kiichain
git clone https://github.com/KiiChain/kiichain.git
cd kiichain
git checkout v8.0.5
make install
```
```
mkdir -p $HOME/.kiichain/cosmovisor/upgrades/v8.0.5/bin
cp $HOME/go/bin/kiichaind $HOME/.kiichain/cosmovisor/upgrades/v8.0.5/bin/
```
```
wget https://kiichain-snapshots-public.s3.us-east-2.amazonaws.com/releases/v8.0.4/kiichaind-v8.0.4-linux-amd64
chmod +x kiichaind-v8.0.4-linux-amd64
sudo systemctl stop kiichaind
mv kiichaind-v8.0.4-linux-amd64 $HOME/.kiichain/cosmovisor/current/bin/kiichaind
```
```
mkdir -p $HOME/.kiichain/cosmovisor/upgrades/v8.0.6/bin 
wget https://github.com/KiiChain/kiichain/releases/download/v8.0.6/kiichaind-v8.0.6-linux-amd64
mv kiichaind-v8.0.6-linux-amd64 $HOME/.kiichain/cosmovisor/upgrades/v8.0.6/bin/kiichaind
chmod +x $HOME/.kiichain/cosmovisor/upgrades/v8.0.6/bin/kiichaind
```
```
$HOME/.kiichain/cosmovisor/upgrades/v8.0.6/bin/kiichaind version --long | grep -e commit -e version
```


```
kiichaind version --long | grep -e commit -e version -e name -e server_name
```
```
kiichaind init Vinjan.Inc --chain-id kiichain_1783-1
```
```
wget -O /home/vinjan/.kiichain/config/genesis.json https://raw.githubusercontent.com/KiiChain/mainnets/refs/heads/main/kiichain/genesis.json
```
```
PORT=199
sed -i -e "s%:26657%:${PORT}57%" $HOME/.kiichain/config/client.toml
sed -i -e "s%:26658%:${PORT}58%; s%:26657%:${PORT}57%; s%:6060%:${PORT}60%; s%:26656%:${PORT}56%; s%:26660%:${PORT}61%" $HOME/.kiichain/config/config.toml
sed -i -e "s%:1317%:${PORT}17%; s%:9090%:${PORT}90%" $HOME/.kiichain/config/app.toml
```
```
seeds="8c5a218a5b63c094e4172d3c674a8627c4f5335e@seed-kiichain.vinjan-inc.com:19956"
sed -i -e "s/^seeds =.*/seeds = \"$seeds\"/" /home/vinjan/.kiichain/config/config.toml
persistent_peers="$(curl -sS https://rpc-kiichain.vinjan-inc.com:443/net_info | jq -r '.result.peers[] | "\(.node_info.id)@\(.remote_ip):\(.node_info.listen_addr)"' | awk -F ':' '{print $1":"$(NF)}' | sed -z 's|\n|,|g;s|.$||')"
sed -i -e "s/^persistent_peers *=.*/persistent_peers = \"$persistent_peers\"/" /home/vinjan/.kiichain/config/config.toml
```
```
sed -i -e "s/^minimum-gas-prices *=.*/minimum-gas-prices = \"333333333akii\"/" $HOME/.kiichain/config/app.toml
sed -i -e "/evm-chain-id =/ s/= .*/= 1783/" $HOME/.kiichain/config/app.toml
```
```
sed -i \
-e 's|^pruning *=.*|pruning = "custom"|' \
-e 's|^pruning-keep-recent *=.*|pruning-keep-recent = "100"|' \
-e 's|^pruning-keep-every *=.*|pruning-keep-every = ""|' \
-e 's|^pruning-interval *=.*|pruning-interval = "20"|' \
$HOME/.kiichain/config/app.toml
```
```
sed -i 's|^indexer *=.*|indexer = "null"|' $HOME/.kiichain/config/config.toml
```
```
sudo tee /etc/systemd/system/kiichaind.service > /dev/null << EOF
[Unit]
Description=kiichain
After=network-online.target
[Service]
User=vinjan
WorkingDirectory=/home/vinjan
ExecStart=/home/vinjan/go/bin/cosmovisor run start
Restart=on-failure
RestartSec=3
LimitNOFILE=65535
Environment="DAEMON_HOME=/home/vinjan/.kiichain"
Environment="DAEMON_NAME=kiichaind"
Environment="UNSAFE_SKIP_BACKUP=true"
[Install]
WantedBy=multi-user.target
EOF
```
```
sudo tee /etc/systemd/system/kiichaind.service > /dev/null <<EOF
[Unit]
Description=Kiichain
After=network-online.target
[Service]
User=$USER
ExecStart=$(which cosmovisor) run start 
Restart=on-failure
RestartSec=3
LimitNOFILE=65535
Environment="DAEMON_NAME=kiichaind"
Environment="DAEMON_HOME=$HOME/.kiichain"
Environment="DAEMON_RESTART_AFTER_UPGRADE=true"
[Install]
WantedBy=multi-user.target
EOF
```
```
sudo systemctl daemon-reload
sudo systemctl enable kiichaind
sudo systemctl restart kiichaind
sudo journalctl -u kiichaind -f -o cat
```
```
sudo systemctl stop kiichaind
kiichaind comet unsafe-reset-all --home $HOME/.kiichain --keep-addr-book
cp $HOME/.kiichain/data/priv_validator_state.json $HOME/.kiichain/priv_validator_state.json.backup
SNAP_RPC="https://rpc.kiivalidator.com"
LATEST_HEIGHT=$(curl -s $SNAP_RPC/block | jq -r .result.block.header.height); \
BLOCK_HEIGHT=$((LATEST_HEIGHT - 1500)); \
TRUST_HASH=$(curl -s "$SNAP_RPC/block?height=$BLOCK_HEIGHT" | jq -r .result.block_id.hash)
sed -i "/\[statesync\]/, /^enable =/ s/=.*/= true/;\
/^rpc_servers =/ s|=.*|= \"$SNAP_RPC,$SNAP_RPC\"|;\
/^trust_height =/ s/=.*/= $BLOCK_HEIGHT/;\
/^trust_hash =/ s/=.*/= \"$TRUST_HASH\"/" $HOME/.kiichain/config/config.toml
mv $HOME/.kiichain/priv_validator_state.json.backup $HOME/.kiichain/data/priv_validator_state.json
sudo systemctl restart kiichaind && sudo journalctl -u kiichaind -fo cat
```
```
kiichaind status 2>&1 | jq .sync_info
```
```
kiichaind keys add wallet --recover --keyring-backend file
```
```
kiichaind q bank balances $(kiichaind keys show wallet -a --keyring-backend file)
```
```
kiichaind comet show-validator
```
```
nano $HOME/.kiichain/validator.json
```
```
{
  "pubkey": ,
  "amount": "9900000000000000000akii",
  "moniker": "Vinjan.Inc",
  "identity": "7C66E36EA2B71F68",
  "website": "https://vinjan-inc.com",
  "security": "",
  "details": "Staking Provider-IBC Relayer",
  "commission-rate": "0.05",
  "commission-max-rate": "1",
  "commission-max-change-rate": "1",
  "min-self-delegation": "1"
}
```
```
kiichaind tx staking edit-validator \
--new-moniker Vinjan.Inc \
--identity "7C66E36EA2B71F68" \
--website "https://vinjan-inc.com" \
--details "Staking Provider-IBC Relayer" \
--from wallet \
--keyring-backend file \
--chain-id kiichain_1783-1 \
--commission-rate 0.1 \
--gas-prices="333333333akii" \
--gas-adjustment=1.5 \
--gas=auto
```
```
kiichaind  tx distribution withdraw-rewards  $(kiichaind keys show wallet --bech val -a --keyring-backend file)  --commission --from wallet --chain-id kiichain_1783-1 --gas-adjustment 1.5 --gas-prices 333333333akii --gas auto --keyring-backend file
```
```
kiichaind tx gov vote 10 yes --from wallet --chain-id kiichain_1783-1 --gas-adjustment 1.5 --gas-prices 333333333akii --gas auto --keyring-backend file
```
```
echo $(kiichaind comet show-node-id)'@'$(curl -s ifconfig.me)':'$(cat $HOME/.kiichain/config/config.toml | sed -n '/Address to listen for incoming connection/{n;p;}' | sed 's/.*://; s/".*//')
```

```
sudo systemctl stop kiichaind
sudo systemctl disable kiichaind
sudo rm /etc/systemd/system/kiichaind.service
sudo systemctl daemon-reload
rm -rf $(which kiichaind)
rm -rf .kiichain
rm -rf kiichain
```

