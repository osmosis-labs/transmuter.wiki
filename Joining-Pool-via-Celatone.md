To join pool, all you need to do is to execute the contract with the following message:

```json
{ "join_pool": {} }
```

and attach funds along with the message.

Currently, Osmosis frontend haven't yet support this. Since it's a smart contract operation, you can easily do this via Celatone UI.

> If you already know contract address, go to
>
> `https://celatone.osmosis.zone/osmosis-1/execute?contract={CONTRACT_ADDRESS}`
>
> then skip to 4.

### 1. Find the pool in Celatone's Pools Page

[pools page](https://celatone.osmosis.zone/osmosis-1/pools).

Note that:
- Select "Pool with unsupported tokens" tab if you can't find the pool you are looking for
- Filter by Pool Type = "CosmWasm Pools"

![Filter Pool](https://github.com/osmosis-labs/transmuter/assets/6301078/bb7d58ac-21cf-4193-9cc0-53ecf6037a4a)

### 2. Expand the pool

Expand the poolby clicking on the arrow and click "View Pool Details", this will take you to the contract page
![Expand Pool](https://github.com/osmosis-labs/transmuter/assets/6301078/333c9473-e7dc-497d-b627-619206748b7c)

### 3. Click "Execute"
![Execute](https://github.com/osmosis-labs/transmuter/assets/6301078/7aa14e71-ca8c-460e-a60d-a3d886eb840d)

### 4. Execute `join_pool`

Put `{ "join_pool": {} }` into "Execute Msg" and attach funds.

Use "Provide JSON Asset List" as "Attach Funds" option if "Select asset and fill amount" does not have your expected asset.

![Provide JSON Asset List](https://github.com/osmosis-labs/transmuter/assets/6301078/3e280594-ba25-40db-831c-cb8983a0b33a)

![image](https://github.com/osmosis-labs/transmuter/assets/6301078/f69dbf00-283a-4097-9041-f2f70ca9a007)


Then hit "Execute" on the bottom right of the page (or "Ctrl + Enter")


Approve your tx, and that's it!

