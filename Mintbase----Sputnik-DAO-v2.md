# How to interact with Mintbase contracts from your DAO

This tutorial assumes you are using the new Sputnik DAO v2.


# 1. Create a "Custom Function" proposal



# 2. Fill the proposal form

## "Enter receiver contract id" 
This is the contract address. For example, `hellovirtualworld.mintspace2.testnet`.

## Enter description
Your description proposal

## Method Name and Args
 
This may vary for different contract calls. I'll list some of the calls here.

### Mint Tokens

Method Name: `mint_tokens`

Args: 

```
{
  "owner_id": "luisf.testnet",
  "metadata": {
    "reference": "SzRF5wcPNHU9qgkGVX3Y92aNpMwxdSjelNdI5pU-hqk",
    "extra": null
  },
  "num_to_mint": 10,
  "royalty_args": null,
  "split_owners": null
}
```




# Grant Minter
Add a minter to a store

- 