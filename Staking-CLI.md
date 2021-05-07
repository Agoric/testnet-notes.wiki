if you are doing delegate task, here is the command. In this example, you delegate me (NAD) 5 BLD 

```
ag-chain-cosmos tx staking delegate agoricvaloper1zj3z2w0nm3f79uealy8qa7c5823lfwraar0dg4 5000000ubld --from=<yourkeyName> --chain-id=agorictest-11 --gas=auto --keyring-dir=$HOME/.ag-cosmos-helper
```

## Claim your BLD issuance award

_not sure about this one_

```
ag-chain-cosmos tx distribution withdraw-all-rewards --from=Your key name --chain-id=agorictest-11 --gas=auto --keyring-dir=$HOME/.ag-cosmos-helper
```
