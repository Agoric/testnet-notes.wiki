In [Increase your BLD stake with your RUN rewards](https://validate.agoric.com/7893dc5104c94536a06d8bebc64a2efd)
> To complete the task, you will need to:
>
> - Initialize a wallet client ("ag-solo") and replace its public key with the one you received starting your validator

...

See [Set Up A Wallet (Agoric Solo Machine)](https://agoric.com/documentation/getting-started/beta.html#set-up-a-wallet-agoric-solo-machine)

## How to run commands within the ag-solo docker

```
docker-compose exec ag-solo bash
...
ag-cosmos-helper --home=agorictest-11/ag-cosmos-helper-statedir --keyring-backend=test keys list
...
exit
```

## Checking a balance with the CLI

In case the explorer doesn't show urun.

```
ag-cosmos-helper query bank balances agoric1fa8... --node=tcp://peer0.testnet.agoric.net:26657
balances:
- amount: "122944939"
  denom: urun
pagination:
  next_key: null
  total: "0"
```
