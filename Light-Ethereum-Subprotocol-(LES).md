The Light Ethereum Subprotocol (LES) proposal describes the protocol used by "light" clients, which only download block headers as they appear and fetch other parts of the blockchain on-demand. They provide full functionality in terms of safely accessing the blockchain, but do not mine and therefore do not take part in the consensus process. Full and archive nodes should also support the LES protocol besides ETH in order to be able to serve light nodes.
Although a major part of the LES protocol is a duplicate of the "new sync model" (PV62/63) of the [Ethereum Wire Protocol](https://github.com/ethereum/wiki/wiki/Ethereum-Wire-Protocol), it has been decided to create a separate sub-protocol in order to avoid interference with the consensus-critical ETH network and make it easier to update during the development phase. Proposed messages for LES/1 protocol version (LPV1) are the following:

### Handshake

**Status**
[`+0x00`: `P`, `protocolVersion`: `P`, `networkId`: `P`, `td`: `P`, `bestHash`: `B_32`, `genesisHash`: `B_32`, `historySince`: `P`] Inform a peer of it's current LES state. This message should be sent _after_ the initial handshake and _prior_ to any LES related messages.
* `protocolVersion` is 1 for the LPV1 protocol version.
* `networkId` should be 0 for testnet, 1 for mainnet.
* `td`: Total Difficulty of the best chain. Integer, as found in block header.
* `bestHash`: The hash of the best (i.e. highest TD) known block.
* `genesisHash`: The hash of the Genesis block.
* `historySince`: Any blockchain data can be retrieved from the node starting from this block number. Zero signals a light node, archive nodes should return 1 (knowing the genesis block is obvious).

### Header synchronisation

**NewBlockHashes**
[`+0x01`: `P`, [`hash_0`: `B_32`, `number_0`: `P`], [`hash_1`: `B_32`, `number_1`: `P`], ...] Specify one or more new blocks which have appeared on the network. To be maximally helpful, nodes should inform peers of all blocks that they may not be aware of. Including hashes that the sending peer could reasonably be considered to know (due to the fact they were previously informed of because that node has itself advertised knowledge of the hashes through `NewBlockHashes`) is considered Bad Form, and may reduce the reputation of the sending node. Including hashes that the sending node later refuses to honour with a proceeding `GetBlockHeaders` message is considered Bad Form, and may reduce the reputation of the sending node.

**GetBlockHeaders**
[`+0x02`: `P`, `block`: { `P` , `B_32` }, `maxHeaders`: `P`, `skip`: `P`, `reverse`: `P` in { `0` , `1` } ] Require peer to return a `BlockHeaders` message. Reply must contain a number of block headers, of rising number when `reverse` is `0`, falling when `1`, `skip` blocks apart, beginning at block `block` (denoted by either number or hash) in the canonical chain, and with at most `maxHeaders` items.

**BlockHeaders**
[`+0x03`, `blockHeader_0`, `blockHeader_1`, `...`] Reply to `GetBlockHeaders`. The items in the list (following the message ID) are block headers in the format described in the main Ethereum specification, previously asked for in a `GetBlockHeaders` message. This may validly contain no block headers if no block headers were able to be returned for the `GetBlockHeaders` query.

### On-demand data retrieval

**GetBlockBodies**
[`+0x04`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] Require peer to return a `BlockBodies` message. Specify the set of blocks that we're interested in with the hashes.

**BlockBodies**
[`+0x05`, [`transactions_0`, `uncles_0`] , `...`] Reply to `GetBlockBodies`. The items in the list (following the message ID) are some of the blocks, minus the header, in the format described in the main Ethereum specification, previously asked for in a `GetBlockBodies` message. This may validly contain no block headers if no block headers were able to be returned for the `GetBlockHeaders` query.

**GetNodeData**
[`+0x06`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] Require peer to return a `NodeData` message. Hint that useful values in it are those which correspond to given hashes.

**NodeData**
[`+0x07`, `value_0`: `B`, `value_1`: `B`, `...`] Provide a set of values which correspond to previously asked node data hashes from `GetNodeData`. Does not need to contain all; best effort is fine. If it contains none, then has no information for previous `GetNodeData` hashes.

**GetReceipts**
[`+0x08`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] Require peer to return a `Receipts` message. Hint that useful values in it are those which correspond to blocks of the given hashes.

**Receipts**
[`+0x09`, [`receipt_0`, `receipt_1`], `...`] Provide a set of receipts which correspond to previously asked in `GetReceipts`.

**GetProofs**
[`+0x0a`, [`roothash`: `B_32`, `key`: `B_32`], `...`] Require peer to return a `Proofs` message, containing one or more Merkle proofs, each proving the value of index `key` from the trie identified by `roothash`.
The accessed trie may be any of the tries referenced anywhere in the blockchain, including state, contract storage, transactions and receipts tries, and also intermediate states/storages.

**Proofs**
[`+0x0b`, [`node_1`, `node_2`...], `...`] Return a set of Merkle proofs, each consisting of a set of nodes that must be processed in order to access the trie entry value (or prove the absence of an entry) requested in `GetProofs`

### Transaction relaying

**SendTransactions**
[`+0x0c`, `txdata_1`, `txdata_2`, ...] Require peer to add a set of transactions into its transaction pool and relay them to the ETH network.

**GetTransactionStatus**
[`+0x0d`, `txhash_0`: `B_32`, `txhash_1`: `B_32`, `...`] Require peer to return a `TransactionStatus` message that contains the status of a set of transactions at the current state of the canonical chain and pending transaction set known to the answering peer.

**TransactionStatus**
[`+0x0e`, [`txhash`, `status`, `blkhash`, `blknum`, `txi`], `...`] Return a set of transaction status records. The `status` can be either `unknown`, `pending` and `executed`. If it is `executed` (included in the current canonical chain), the `blkhash`, `blknum`, `txi` triplet points to its location. If it is `unknown` or `pending`, `blkhash` and `blknum` point to the head of the current canonical chain.