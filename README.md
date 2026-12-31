# OneLet

**One flat, one rent.** Some agents take rent from several people for the same flat. OneLet names each flat by its electricity meter (or its spot on the map if it has none), holds the rent until the tenant has the keys, and refuses a second payment for the same days.

![Two tenants pay for one flat at the same moment. One payment is accepted and the other is refused.](docs/rent-it-twice.png)

**[Try it in your browser](https://heisinfinityy.github.io/onelet/)** and press **Rent it twice**. Or **[watch the demo video](https://youtu.be/g_yZm8e-nB8)**.

It runs on the Stellar testnet with play money. The contract has not been audited.

## How to run

You need Node.js 22.12 or newer. You do not need Rust, a wallet or any keys.

```sh
npm ci && npm run demo
```

In about 20 seconds this creates two agents and two tenants on the testnet. Both agents list the same flat, and both tenants pay at the same moment. One payment goes through and the other is refused, with links to both transactions.

For the web page, run `npm start`. The **Rent it twice** button does the same thing, and the forms below it let you list, check and rent flats yourself.

| Command | What it does |
| --- | --- |
| `npm test` | Tests the JavaScript |
| `cargo test` | Tests the contract |
| `npm run build:contract` | Rebuilds the contract (needs [Stellar CLI](https://developers.stellar.org/docs/tools/cli) 30 or newer and the `wasm32v1-none` Rust target) |
| `npm run deploy` | Puts a new copy on the testnet |

## Who it is for

People who rent through agents they don't know. In one Lagos case, a victim said [over 120 people paid for 14 flats](https://www.legit.ng/nigeria/1476831-lagos-developers-14-flats-collect-rents-100-prospective-tenants-disappear). In another, [more than 15 tenants](https://www.nigeriahousingmarket.com/news/lagos-tenants-apartment-rental-fraud) said they had paid one landlord for the same apartments.

Every one of those receipts can be genuine. What each tenant lacks is a view of the other payments. An agency's own database cannot give them that, because rival agents won't share it and its owner can edit it.

## How it works

1. **List.** A landlord or agent lists a flat with its [name](#how-a-home-is-named), days and rent. Several agents may list the same flat.
2. **Pay.** The tenant enters what they see at the viewing, such as the number on the meter. If it isn't the home on the listing, or the flat is taken on any of those days, nothing is paid. Otherwise the contract holds the rent and marks the days as taken.
3. **Get the keys.** At the door, the tenant confirms on their phone, the landlord sees the money arrive, and the keys change hands.
4. **Or get the money back.** If the tenant hasn't confirmed by three days after the first day, the rent can be returned to them. The landlord can also return it at any time before that.

### How a home is named

The first of these that is true is the one to use:

| The home | Its name | Protection |
| --- | --- | --- |
| Has its own prepaid meter | The meter number | Strongest: the number is on the meter |
| Shares a prepaid meter with other rooms | The meter number and the room number | A second payment for that room is refused |
| Has no prepaid meter | Its spot on the map (a [Plus Code](https://maps.google.com/pluscodes/)) and the room number | A second payment for that room at that spot is refused |

Room numbers and map codes can vary, so someone could list room 3 again as room 13. Before a tenant pays, OneLet looks up the other rooms in the house, and in the squares around a map code, and shows the ones already taken. That is a warning, not a refusal: the tenant has to notice that one of them is the same room. If both tenants pay at the same moment under different room numbers, there is nothing to show yet.

Prepaid meters that follow the STS standard have a number that is [unique worldwide and ends in a check digit](https://www.sts.org.za/wiki/what-is-a-meter-number/). OneLet uses the check digit to catch typing mistakes before any money moves.

## On the testnet

| What | Link |
| --- | --- |
| Contract | [`CAGM5FC5YGTOGEAO7ILV2JBU3ACTMXZHCGA6PPKSODIU2TO2BJY5L45Y`](https://lab.stellar.org/smart-contracts/contract-explorer?$=network$id=testnet&label=Testnet&horizonUrl=https:////horizon-testnet.stellar.org&rpcUrl=https:////soroban-testnet.stellar.org&passphrase=Test%20SDF%20Network%20/;%20September%202015;&smartContracts$explorer$contractId=CAGM5FC5YGTOGEAO7ILV2JBU3ACTMXZHCGA6PPKSODIU2TO2BJY5L45Y;;) |
| Two agents list one flat, and Ada pays | [transaction](https://horizon-testnet.stellar.org/transactions/0e2981165e91bc6c63329864e544210dc78eef92aabeffda3f35bfcfa78f5930) |
| Bola pays at the same moment and is refused | [transaction](https://horizon-testnet.stellar.org/transactions/994b1b46b9e1c1dac130cf97702aa7aa05a8cc489590517d4be5f3df88c5a7cb) |
| Ada confirms the keys and the agent is paid | [transaction](https://horizon-testnet.stellar.org/transactions/713af4cab9b5565b56fd45662a4fc5ac0e88cc1d4611102fe3664f50639f1b18) |

The refused transaction shows `"successful": false`. Both payments were signed while the flat was free, so the ledger made the decision, not this program.

## What it does not do

- **It does not prove ownership.** Anyone can list any meter number.
- **It only sees rent paid through it.** Cash and bank transfers are invisible to it.
- **Someone could block a flat** by listing it and paying themselves. Limits on how far ahead (180 days) and how long (two years) a listing can run reduce this, but don't stop it.
- **It is less sure about homes without their own meter.** The contract refuses the same name twice, but a home listed under a second room number or map code only gets a warning.
- **It covers 20 rooms** on one shared meter or at one spot.
- **Homes are not secret.** The ledger stores a fingerprint of the meter number or map code, but there are few enough of them that someone could work it out.
- **It relies on the handover at the door.** A tenant who takes the keys without confirming could later get a refund, so landlords should wait for the payment before letting go of the keys.

## Not finished

- Rent is paid in test XLM. The contract accepts any one Stellar token chosen when it is deployed, so a real version would use a stablecoin.
- The web page creates its own test accounts and keeps their keys in the browser. It does not connect to a wallet yet.
- No tenant or agent has tried it yet.

## Where things are

| Path | Contents |
| --- | --- |
| `contracts/onelet` | The Soroban contract and its tests |
| `src` | The JavaScript client, the ways to name a home, and the demo's steps |
| `scripts` | The `demo` and `deploy` commands |
| `web` | The web page |

## Similar work

[Payper](https://www.risein.com/blog/stellar-pro-hackathon-153-builders-85-projects-and-a-path-to-enterprise) helps stop one invoice being financed twice, which inspired this. [UrbanRentisha TrustLayer](https://dorahacks.io/buidl/46341) tackles rental scams by proving that a viewing fee was paid.

MIT licence. Built during Stellar Hacks: Full Orbit with the help of Claude, an AI assistant.
