### Binary
```
curl -LO https://xchaincorex.com/download/xchain-node.tar.gz
tar -xzf xchain-node.tar.gz && cd xchain-node
```
```
sha384sum xchain-node.tar.gz        # must print the line above
```
`a82b5c0b3490acd859dbbba2e6260e5fa73b745e082584eaabae484c8c1c8d800bea1d0676c7e346cfc87fd5959537fb`
```
docker build -t xchain-node .
docker run -d --name xchain --restart unless-stopped \
  -p 9001:9001 \
  -e XCHAIN_ANNOUNCE=YOUR_PUBLIC_IP:9001 \
  -v xchain-data:/app/data -v xchain-keys:/app/keystore \
  xchain-node
docker logs -f xchain
```
```
docker exec xchain node -e "fetch('http://127.0.0.1:9101/chain').then(r => r.text()).then(console.log)"
```
```
docker exec -it xchain node wallet.mjs new wallet
docker exec -it xchain node wallet.mjs restore wallet
docker exec -it xchain node wallet.mjs balance wallet
```
```
docker exec -it xchain node wallet.mjs stake wallet node1 1000
docker exec -it xchain node wallet.mjs unstake wallet 1000
```
```
docker exec xchain node cli.mjs profile Vinjan.Inc --commission 10
docker exec xchain node cli.mjs profile node1 --name "Vinjan.Inc" --commission 10
```
 
### Wallet
```
xpexd keys add wallet
```
```
xpexd q bank balances $(xpexd keys show wallet -a)
```


### WD
```
xpexd tx distribution withdraw-rewards $(xpexd keys show wallet --bech val -a) --commission --from wallet --chain-id xpex-2 --gas-prices=0uxpx --gas=auto
```
### Delegate
```
xpexd tx staking delegate $(xpexd keys show wallet --bech val -a) 1000000000uxpx --from wallet --chain-id xpex-2 --gas-prices=0uxpx --gas=auto
```


### Delete
```
sudo systemctl stop xpexd
sudo systemctl disable xpexd
sudo rm /etc/systemd/system/xpexd.service
sudo systemctl daemon-reload
rm -rf $(which xpexd)
rm -rf .exampleapp
rm -rf xpex-chain
```
