# ckb-cli(1)

## NAME

ckb-cli — query a Nervos CKB node, manage accounts, and build, sign, or submit transactions

## SYNOPSIS

```text
ckb-cli [OPTIONS]
ckb-cli [OPTIONS] COMMAND [SUBCOMMAND ...] [ARGUMENTS ...]
ckb-cli help [COMMAND [SUBCOMMAND ...]]
```

## DESCRIPTION

With a command, `ckb-cli` runs once and exits. With no command, it opens the
`CKB>` prompt. Chain queries and transaction submission require a reachable
CKB node. Cell searches require an indexer. From the repository root, install
the executable with `cargo install --path . --locked`.

## OPTIONS

| Option | Effect |
| --- | --- |
| `--url URL` | Select the node's HTTP RPC endpoint. Place this before the command. Precedence is command line, `API_URL`, saved URL, then `http://127.0.0.1:8114`. |
| `--output-format yaml\|json` | Select the format of structured one-shot output. Default is `yaml`. Use `json` when piping results to a JSON parser. |
| `--no-color` | Disable syntax highlighting in command output. |
| `--debug` | Print request details for commands that support debugging. |
| `--local-only` | Skip startup checks for alerts and network type. A command can still make its own RPC calls. |
| `-h`, `--help` | Print help at the current command level. The `help` command also takes a space-separated command path. |
| `-V`, `--version` | Print the CLI version. |

## COMMAND REFERENCE

Each synopsis below starts **after** the command group in its heading. For
example, `get_block --hash HASH` under RPC means `ckb-cli rpc get_block --hash HASH`.
Uppercase words stand for values. Brackets mark optional arguments, braces
group alternatives separated by `|`, and `...` accepts multiple values.
Quote text and paths containing spaces. Global options are described once above.

| Group | Use |
| --- | --- |
| [rpc](#rpc) | Query the chain, control a node, and subscribe to events. |
| [account](#account) | Manage keys and derive addresses. |
| [wallet](#wallet) | Query balances and live cells, or transfer CKB. |
| [tx](#tx) | Build and sign single-signature or multisig transactions in a file. |
| [mock-tx](#mock-tx) | Collect transaction dependencies and verify scripts locally. |
| [dao](#dao) | Deposit in NervosDAO and manage withdrawals. |
| [sudt](#sudt) | Issue, transfer, and query simple user-defined tokens. |
| [deploy](#deploy) | Deploy contract binaries and dependency groups. |
| [util](#util) | Inspect addresses, sign data, hash bytes, and generate completions. |
| [molecule](#molecule) | Convert between CKB JSON types and Molecule binary data. |
| [plugin](#plugin) | Manage installed plugins. |
| [server](#server) | Serve wallet operations over HTTP JSON-RPC. |
| [tui](#tui) | Monitor a node in a full-screen terminal. |

### Common argument formats

- `HASH` is 32 bytes in hex. `HEX` encodes two hex digits per byte. A leading `0x` is accepted. A cell out-point is `TX_HASH-INDEX`, with a decimal, zero-based output index.
- `ADDRESS` is a CKB address. Use the node's network for on-chain operations. A sighash address uses the standard single-signature lock. `--lock-arg ID` usually takes the first 20 bytes of the CKB Blake2b hash of the compressed public key.
- `--from-account ACCOUNT` selects a keystore signer by its 20-byte lock argument or sighash address. `--privkey-path FILE` reads the first whitespace-delimited value in a file as an unencrypted 32-byte hex private key. Commands using a keystore can prompt for its password.
- `--capacity CKB` takes decimal CKB, e.g. `123.335`. One CKB is 100,000,000 shannons. `--fee-rate RATE` takes integer shannons per 1,000 bytes and defaults to `1000`.
- On wallet, DAO, and SUDT transactions, `--max-tx-fee CKB` allows leftover capacity too small for a change cell to become the fee, up to this total fee. `tx send` uses the option as a fee ceiling.
- `--multisig-code-hash SCRIPT` accepts `v2`, `legacy`, or the corresponding full hash. The v2 hash is `0x36c971b8d41fbd94aabca77dc75e826729ac98447b46f91e00796155dddb0d29` and the legacy hash is `0x5c5069eb0857efc65e1bca0c07df34c31663b3622fd3876c876320fc9634e2a8`. Supply a value wherever the synopsis requires it.

### rpc

Use `ckb-cli rpc [--raw-data] METHOD ...`. For methods that support it,
`--raw-data` preserves node RPC representations such as hex quantities.
Combine it with `--output-format json` for JSON serialization.

#### Chain and proof queries

| Method and arguments | Result |
| --- | --- |
| `get_block --hash HASH [--with-cycles] [--packed]` | Block with the given block hash. |
| `get_block_by_number --number HEIGHT [--with-cycles] [--packed]` | Block at the given decimal height. |
| `get_block_hash --number HEIGHT` | Block hash at that height. |
| `get_current_epoch` | Current epoch information. |
| `get_epoch_by_number --number EPOCH` | Information for the given decimal epoch number. |
| `get_header --hash HASH [--packed]` | Block header by block hash. |
| `get_header_by_number --number HEIGHT [--packed]` | Block header by height. |
| `get_tip_block_number` | Height of the chain tip. |
| `get_tip_header [--packed]` | Header at the chain tip. |
| `get_live_cell --tx-hash HASH --index N [--with-data] [--include-tx-pool]` | Status of output `N` of the specified transaction. Include the cell's data bytes with `--with-data`. Include the node's pending transactions in the lookup with `--include-tx-pool`. |
| `get_transaction --hash HASH [--packed]` | Transaction and its status by transaction hash. |
| `get_fork_block --hash HASH [--packed]` | Fork block with the given block hash. |
| `get_consensus` | Node consensus parameters. |
| `get_block_median_time --hash HASH` | Median time for the block sequence ending at the given block hash. |
| `get_block_economic_state --hash HASH` | Issuance, miner reward, and transaction fees for the specified block. |
| `estimate_cycles --json-path FILE` | Estimated execution cycles for a node-format transaction JSON file. |
| `get_fee_rate_statistics [--target N]` | Fee-rate statistics over `N` confirmed blocks. Range 1–101, default 21. An even count rounds up to the next odd count. |
| `get_fee_rate_statics [--target N]` | Deprecated spelling with the same target range and default. |
| `get_deployments_info` | Consensus deployment information. |
| `get_transaction_proof [--tx-hash HASH...] [--block-hash HASH]` | Merkle inclusion proof for transaction hashes from one block. The optional block hash selects the containing block. |
| `verify_transaction_proof --tx-proof-path FILE` | Verify the JSON proof produced by `get_transaction_proof` and return the committed transaction hashes. Use the same raw-data setting when generating and verifying the proof. |
| `get_transaction_and_witness_proof [--tx-hash HASH...] [--block-hash HASH]` | Inclusion proof covering the specified transactions and their witnesses in the same block. |
| `verify_transaction_and_witness_proof --json-path FILE` | Verify a transaction-and-witness proof in JSON and return the committed transaction hashes. |

Where offered, `--packed` requests the serialized object as `0x`-prefixed
hex, and `--with-cycles` includes transaction execution cycle counts.

#### Network, node, and pool operations

| Method and arguments | Action |
| --- | --- |
| `get_blockchain_info` | Read chain and node status. |
| `get_peers` | List connected peers. |
| `local_node_info` | Read this node's identity and network information. |
| `sync_state` | Read synchronization status. |
| `ping_peers` | Request a latency probe for each connected peer. |
| `add_node --peer-id ID --address MULTIADDR` | Connect to the peer ID at a multiaddress such as `/ip4/127.0.0.1/tcp/8115`. |
| `remove_node --peer-id ID` | Disconnect the specified peer. |
| `get_banned_addresses` | List banned IP addresses and subnets. |
| `set_ban --address IP_OR_CIDR --command ACTION [--ban_time DURATION] [--reason TEXT]` | Use `insert` to add a ban or `delete` to remove it. A duration is an integer followed by `s`, `m`, `h`, or `d`, default `24h`. The optional reason records why the address was banned. |
| `clear_banned_addresses` | Remove all bans. |
| `set_network_active --state STATE` | Set peer-to-peer networking to `enable` or `disable`. |
| `tx_pool_info` | Read transaction-pool statistics. |
| `tx_pool_ready` | Check whether the pool accepts requests. |
| `get_raw_tx_pool [--verbose]` | List transaction IDs. Add `--verbose` for detailed pool entries. |
| `test_tx_pool_accept --tx-file FILE` | Test whether the pool would accept a transaction from a `ckb-cli tx` JSON file. |
| `remove_transaction --tx-hash HASH` | Remove a transaction and its dependants from the pool. |
| `clear_tx_verify_queue` | Clear the pool's pending verification queue. |
| `clear_tx_pool` | Remove all transactions from the pool. |
| `send_alert --json-path FILE` | Submit a CKB alert object from a JSON file. |
| `notify_transaction --json-path FILE` | Notify a test node of a transaction supplied in node JSON format. |
| `truncate --tip-hash HASH` | Truncate a test chain to the block with this hash. |
| `generate_block` | Generate an empty block on a test node. |
| `generate_epochs --num-epochs N` | Generate the given number of epochs on a test node. |

The last four methods require the node's integration-test RPC module.

#### Indexer

| Method and arguments | Result |
| --- | --- |
| `get_indexer_tip` | Latest block indexed by the node. |
| `get_cells --json-path FILE --order ORDER --limit N [--after CURSOR]` | Page of live cells matching the search key. |
| `get_transactions --json-path FILE --order ORDER --limit N [--after CURSOR]` | Page of transactions matching the search key. |
| `get_cells_capacity --json-path FILE` | Total capacity of cells matching the search key. |

`--json-path` reads an indexer search key. Include a `script` object with
`code_hash`, `hash_type`, and hex `args`, and set `script_type` to `lock` or
`type`. For example, this key searches by type script and requests output data.

```json
{
  "script": {
    "code_hash": "0xbbad126377d45f90a8ee120da988a2d7332c78ba8fd679aab478a19d6c133494",
    "hash_type": "data1",
    "args": "0x"
  },
  "script_type": "type",
  "script_search_mode": "prefix",
  "with_data": true
}
```

`--order` is `asc` or `desc`. `--limit` sets the maximum entries per page.
Pass the previous response's hex `last_cursor` as `--after` for the next page.

#### Subscriptions

```text
subscribe new_tip_header       --tcp HOST:PORT
subscribe new_tip_block        --tcp HOST:PORT
subscribe new_transaction      --tcp HOST:PORT
subscribe proposed_transaction --tcp HOST:PORT
subscribe rejected_transaction --tcp HOST:PORT
subscribe list                 --tcp HOST:PORT -t TOPIC...
```

Use the node's TCP subscription listener, e.g. `--tcp 127.0.0.1:18114`.
The first two commands stream new tip headers or full blocks. The next three
stream new, proposed, or rejected pool transactions. With `list`, supply one
or more of those five topic names to `-t`. Each event includes its topic.

### account

| Command and arguments | Action |
| --- | --- |
| `list [--only-mainnet-address] [--only-testnet-address]` | List local and plugin accounts. Use one of the two flags to print just that network's addresses. |
| `new` | Prompt for a password, create an encrypted account, and print its addresses and lock argument. |
| `import {--privkey-path FILE \| --extended-privkey-path FILE}` | Import a plain hex key or an extended key. The extended file contains two whitespace-separated 32-byte hex values, the master private key followed by the chain code. |
| `import-from-plugin --account-id ID` | Import account metadata from a keystore plugin using the hex ID from `account list`. |
| `import-keystore --path FILE` | Import an encrypted JSON keystore file. |
| `update --lock-arg ID` | Change the account password. |
| `upgrade --lock-arg ID` | Upgrade the account's keystore JSON format. |
| `export --lock-arg ID --extended-privkey-path FILE` | Write the decrypted master private key and chain code as two hex lines. The destination must be a new file. |
| `remove --lock-arg ID` | Print instructions for removing the account. |
| `bitcoin-xpub --lock-arg ID --path PATH` | Print a Base58Check extended public key for a BIP-32 derivation path. |
| `extended-address --lock-arg ID [--path PATH]` | Derive an address at the given path. Defaults to the account's root key path. |
| `bip44-addresses --lock-arg ID [--from-receiving-index N] [--receiving-length N] [--from-change-index N] [--change-length N] [--network NET]` | Derive receiving and change addresses. Both start indexes default to 0. The counts default to 20 receiving and 10 change. Choose `mainnet` (default) or `testnet`. |

Quote derivation paths containing apostrophes in the shell, e.g.
`--path "m/44'/309'/0'/0/0"`. A locally stored account's `lock_arg` identifies
it in commands taking `--lock-arg`.

### wallet

```text
transfer {--from-account ACCOUNT | --privkey-path FILE} --to-address ADDRESS --capacity CKB
         [--fee-rate RATE] [--max-tx-fee CKB] [--to-data HEX | --to-data-path FILE]
         [--from-locked-address ADDRESS] [--derive-receiving-address-length N]
         [--derive-change-address ADDRESS] [--skip-check-to-address] [--type-id]
get-capacity {--address ADDRESS | --pubkey PUBKEY | --lock-arg ID}
             [--derived] [--derive-receiving-address-length N] [--derive-change-address-length N]
get-live-cells --address ADDRESS [--from HEIGHT] [--to HEIGHT] [--limit N]
```

- `transfer` signs and submits a transfer. `--to-address` is the recipient, and `--capacity` is the amount in CKB. `--to-data` sets the output cell's bytes in hex, while `--to-data-path` reads a raw binary file. The default is empty data. `--type-id` attaches a Type ID script to the output. `--skip-check-to-address` allows recipients beyond the standard sighash and multisig locks.
- `--from-locked-address` also searches a time-locked 1-of-1 multisig address for inputs. With a keystore signer, `--derive-receiving-address-length` sets the receiving address search length (default 1000). `--derive-change-address` supplies the last derived change address to search for, up to 10,000 candidates. It requires the keystore password and conflicts with `--privkey-path`.
- `get-capacity` sums capacity for an address, compressed hex public key, or lock argument. `--derived` includes derived receiving and change addresses and can prompt for the keystore password. The two search lengths each default to 1000.
- `get-live-cells` lists unspent outputs for the address. The block range starts at `--from` (inclusive, default 0) and ends at `--to` (exclusive, default through the tip). `--limit` caps results, default 15.

### tx

```text
init --tx-file FILE
add-input --tx-file FILE --tx-hash HASH --index N [--since-absolute-epoch EPOCH] [--skip-check]
add-output --tx-file FILE --capacity CKB
           {--to-sighash-address ADDRESS | --to-short-multisig-address ADDRESS | --to-long-multisig-address ADDRESS}
           [--to-data HEX | --to-data-path FILE]
add-multisig-config --tx-file FILE --sighash-address ADDRESS... --multisig-code-hash SCRIPT
                    [--require-first-n N] [--threshold M]
build-multisig-address --sighash-address ADDRESS... --multisig-code-hash SCRIPT
                       [--require-first-n N] [--threshold M] [--since-absolute-epoch EPOCH]
clear-field --tx-file FILE --field FIELD
info --tx-file FILE
sign-inputs --tx-file FILE {--from-account ACCOUNT | --privkey-path KEYFILE} [--add-signatures] [--skip-check]
add-signature --tx-file FILE --lock-arg HEX --signature HEX
send --tx-file FILE [--max-tx-fee CKB] [--skip-check] [--zero-lock]
```

- `--tx-file` names the CLI transaction JSON. `init` creates or truncates it. `add-input` spends output `--index` of transaction `--tx-hash`. `--since-absolute-epoch` sets an absolute epoch lock. `info` displays inputs, outputs, capacities, and fee.
- `add-output` appends a cell with the given capacity, destination lock, and optional data supplied as hex or a raw binary file. Choose a sighash address, a short multisig address, or a long multisig address with a 28-byte lock argument including its timelock. The current parser declares `--to-long-multisig-address` as requiring `--multisig-code-hash`, which this subcommand does not accept. In the debug build, argument parsing for `add-output` panics even with `--help`.
- `add-multisig-config` saves a signing configuration. `build-multisig-address` prints its address, optionally with an absolute epoch lock. Supply the signers' sighash addresses in order. `--threshold` is the minimum signature count (default 1). `--require-first-n` makes the first N signers mandatory (default 0).
- `clear-field` removes all entries in the selected field. Choose `inputs`, `outputs`, or `signatures`. `sign-inputs` prints signatures for the selected signer. `--add-signatures` also saves them to the file. `add-signature` attaches a 65-byte recoverable signature to a 20- or 28-byte input lock argument.
- `send` builds and submits the transaction. Its fee ceiling defaults to 1.0 CKB. `--skip-check` bypasses the command's local validation, including the fee check on `send`. `--zero-lock` permits an unspendable all-zero lock on an output, permanently locking that cell.

### mock-tx

| Command and arguments | Action |
| --- | --- |
| `template [--lock-arg ID] [--output-file FILE]` | Create a sample using the specified 20-byte lock argument, default all zeros. |
| `complete --tx-file FILE [--output-file FILE]` | Complete the mock transaction, including dependencies and signatures. |
| `dump {--tx-hash HASH \| --tx-file FILE} --output-file OUT` | Collect on-chain input cells, cell dependencies, and header dependencies into a mock transaction. Supply either a committed transaction hash or a node-format transaction or CLI transaction JSON file. |
| `verify --tx-file FILE` | Run verification against the mock inputs and report cycles. |
| `send --tx-file FILE` | Verify the supplied mock transaction and submit its core transaction to the node. |

For `complete`, `verify`, and `send`, `--tx-file` reads mock transaction JSON
or YAML. `--output-file` writes JSON. Commands with an optional output path
print the result when the path is omitted.

### dao

```text
deposit --capacity CKB SIGNER [--fee-rate RATE] [--max-tx-fee CKB]
prepare --out-point TX_HASH-INDEX... SIGNER [--fee-rate RATE] [--max-tx-fee CKB]
withdraw --out-point TX_HASH-INDEX... SIGNER [--fee-rate RATE] [--max-tx-fee CKB]
query-deposited-cells --address ADDRESS
query-prepared-cells --address ADDRESS
```

Replace `SIGNER` with `--from-account ACCOUNT` or `--privkey-path FILE`.
`deposit` locks the specified CKB in NervosDAO. `prepare` submits the first
withdrawal step for the specified deposited cells. `withdraw` spends mature
prepared cells. Each `--out-point` must be distinct. The two query commands
list deposited or prepared cells for a sighash address. The latter also
reports maximum withdrawal amounts.

### sudt

```text
issue --owner ADDRESS --udt-to ADDRESS:AMOUNT... --cell-deps FILE
      [--to-acp-address | --to-cheque-address] [--privkey-path KEYFILE...] [--fee-rate RATE] [--max-tx-fee CKB]
transfer --owner ADDRESS --sender ADDRESS --udt-to ADDRESS:AMOUNT... --cell-deps FILE
         [--to-acp-address | --to-cheque-address] [--capacity-provider ADDRESS]
         [--privkey-path KEYFILE...] [--fee-rate RATE] [--max-tx-fee CKB]
get-amount --owner ADDRESS --address ADDRESS --cell-deps FILE
new-empty-acp --owner ADDRESS --to ADDRESS --cell-deps FILE [--capacity-provider ADDRESS]
              [--privkey-path KEYFILE...] [--fee-rate RATE] [--max-tx-fee CKB]
cheque-claim --owner ADDRESS --sender ADDRESS --receiver ADDRESS --cell-deps FILE
            [--capacity-provider ADDRESS] [--privkey-path KEYFILE...] [--fee-rate RATE] [--max-tx-fee CKB]
cheque-withdraw --owner ADDRESS --sender ADDRESS --receiver ADDRESS --cell-deps FILE [--to-acp-address]
               [--capacity-provider ADDRESS] [--privkey-path KEYFILE...] [--fee-rate RATE] [--max-tx-fee CKB]
build-acp-address --sighash-address ADDRESS --cell-deps FILE
build-cheque-address --receiver ADDRESS --sender ADDRESS --cell-deps FILE
```

- `--owner` is the issuing account's sighash address. It identifies the token in all balance and transaction commands. `get-amount` sums that token at the holder's `--address`.
- `issue` mints tokens. `transfer` moves existing tokens from `--sender`, a sighash or anyone-can-pay (ACP) address. Each `--udt-to` value pairs a recipient address with an unsigned 128-bit integer token amount, e.g. `"$ADDRESS:100"`. Transfer recipients must share the same lock script ID.
- By default the recipient address supplies the output lock. `--to-acp-address` treats issue or transfer recipients as existing ACP addresses. `--to-cheque-address` treats them as sighash cheque receivers and requires the cheque dependency. The issuer is the cheque sender on issue.
- `new-empty-acp` creates a zero-token ACP cell using the sighash address in `--to`. `build-acp-address` derives the ACP address for `--sighash-address`. `build-cheque-address` derives the cheque lock address for the given sender and receiver.
- `cheque-claim` claims matching cheques for the receiver. `cheque-withdraw` returns eligible cheques to the sender. Both take the sender's and receiver's sighash addresses. On withdrawal, `--to-acp-address` deposits into the sender's existing ACP cell.
- `--capacity-provider` selects a sighash address to fund capacity and fees. It defaults to the sender on transfer and withdrawal, the receiver on claim, and the target on ACP creation. A claim's explicit provider must differ from the cheque sender. Supply signing keys through the keystore or one or more `--privkey-path` files.
- `--cell-deps` reads script deployments for the selected network. Use a `.json` file for JSON, or YAML otherwise. Under `items`, key each required dependency by `sudt`, `acp`, or `cheque`. Each entry contains a `script_id` object with `code_hash` and `hash_type`, and a `cell_dep` object with `dep_type` and an `out_point` containing `tx_hash` and hex `index`.

### deploy

| Command and arguments | Action |
| --- | --- |
| `init-config --deployment-config TOML` | Write a commented deployment template to a new file. Edit it to identify the contract cells and dependency groups to deploy. |
| `gen-txs --deployment-config TOML --from-address ADDRESS --migration-dir DIR --info-file JSON [--fee-rate RATE] [--sign-now] [--zero-lock]` | Generate the transactions using capacity from the specified sighash address and the previous deployment snapshot in the existing migration directory. Write transactions and metadata to a new JSON info file. Add `--sign-now` to sign during generation. |
| `explain-txs --info-file JSON` | Read the generated info file and display the planned changes. |
| `sign-txs --info-file JSON {--from-account ACCOUNT \| --privkey-path FILE} [--add-signatures] [--zero-lock]` | Produce signatures for transactions in the info file. Add `--add-signatures` to store them in that file. |
| `apply-txs --info-file JSON --migration-dir DIR [--zero-lock]` | Submit the signed transactions and save the deployment snapshot in the migration directory. |

Where offered, `--zero-lock` permits deployment to cells with an unspendable
zero lock. Their contents become permanent. Keep the migration directory
between deployments so the next generation can identify previous cells.

### util

| Command and arguments | Action |
| --- | --- |
| `key-info {--privkey-path FILE \| --pubkey PUBKEY \| --address ADDRESS \| --lock-arg ID}` | Show public key or address information and block assembler settings. Use a compressed hex public key, sighash address, or 20-byte lock argument for public inputs. |
| `sign-data SIGNER {--binary-hex HEX \| --utf8-string TEXT} [--no-magic-bytes] [--recoverable]` | Sign bytes or UTF-8 text. By default the CLI prepends `Nervos Message:` and hashes the result with CKB Blake2b. `--no-magic-bytes` omits the prefix. The output includes the digest and signature. |
| `sign-message SIGNER --message HASH [--recoverable]` | Sign an already-computed 32-byte hex digest. |
| `verify-signature {--pubkey PUBKEY \| SIGNER} --message HASH --signature HEX` | Verify a compact signature against a compressed public key or the public key of a signer. The message is a 32-byte digest. Read the boolean `verify-ok` in the result. |
| `eaglesong --binary-hex HEX` | Compute the Eaglesong hash of the supplied bytes. |
| `blake2b {--binary-hex HEX \| --binary-path FILE} [--prefix-160]` | Compute Blake2b-256 with CKB personalization on hex bytes or a raw file. `--prefix-160` returns the first 20 bytes. |
| `compact-to-difficulty --compact-target TARGET` | Convert a 32-bit compact target to difficulty. Give a decimal integer or hex such as `0x1d00ffff`. |
| `difficulty-to-compact --difficulty HEX` | Convert a hexadecimal 256-bit difficulty to a compact target. |
| `address-info --address ADDRESS` | Decode the address and display its network, encoding, and lock script. |
| `to-genesis-multisig-addr --sighash-address ADDRESS --locktime DATE` | Derive the time-locked multisig address for a mainnet genesis address. Supply a UTC date such as `2022-05-01`. |
| `to-multisig-addr --sighash-address ADDRESS --multisig-code-hash SCRIPT --locktime TIMESTAMP` | Derive a time-locked multisig address from a single-signature address. Supply an RFC 3339 timestamp such as `2027-01-01T00:00:00Z`. |
| `cell-meta --tx-hash HASH --index N [--with-data]` | Read metadata for output `N` of the specified transaction. Include data bytes with `--with-data`. |
| `genesis-scripts` | Show genesis script code hashes and cell dependencies. |
| `completions SHELL` | Print a completion script. The positional shell name is `bash`, `zsh`, `fish`, `elvish`, or `powershell`. |

For the three signature commands, replace `SIGNER` with `--privkey-path FILE`
or `--from-account ACCOUNT [--extended-address ADDRESS]`. The latter can select
a derived sighash address, searching up to 2000 receiving and 2000 change
addresses. Signatures default to 64-byte compact format. `--recoverable`
appends the recovery ID as byte 65. Verification accepts both encodings.

### molecule

| Command and arguments | Action |
| --- | --- |
| `default --type TYPE [--json-path FILE]` | Print the type's default JSON structure or write it to a new file. |
| `encode --type TYPE --json-path FILE [--output-type FORMAT]` | Encode the JSON file. Choose `binary` (default) for serialized hex bytes, or `hash` for their CKB Blake2b digest. |
| `decode --type TYPE {--binary-hex HEX \| --hex-binary-path FILE}` | Decode serialized Molecule bytes supplied inline or in a text file containing only hex, with no trailing newline. |

Type names are case-sensitive. All three commands support `Script`, `OutPoint`,
`CellInput`, `CellOutput`, `CellDep`, `RawTransaction`, `Transaction`, `RawHeader`,
`Header`, `UncleBlock`, `Block`, `CellbaseWitness`, `WitnessArgs`, and `OutPointVec`.
Decode additionally accepts `Uint32`, `Uint64`, `Uint128`, `Bytes`, `BytesVec`,
`Byte32Vec`, `UncleBlockVec`, `TransactionVec`, `ProposalShortIdVec`,
`CellDepVec`, `CellInputVec`, and `CellOutputVec`.

### plugin

| Command and arguments | Action |
| --- | --- |
| `list` | List installed plugin names, descriptions, and activation states. |
| `info --name NAME` | Show the installed plugin's roles and daemon status. |
| `install --binary-path FILE [--inactive]` | Install the executable at the given path. It activates immediately unless `--inactive` is supplied. |
| `active --name NAME` | Activate the named plugin. Only one keystore or indexer provider can be active per role. |
| `deactive --name NAME` | Deactivate the plugin and keep it installed. |
| `uninstall --name NAME` | Deactivate the plugin and remove its installed executable. |

`NAME` is the registered name shown by `plugin list`. Active plugins can
contribute additional commands to the interactive prompt.

### server

```text
ckb-cli server [--listen IP:PORT] [--privkey-path FILE]
```

Start the HTTP JSON-RPC wallet service. `--listen` selects its local bind
address, default `127.0.0.1:3000`. Use the global `--url` before `server` to
select the upstream CKB node. Supplying a private key file enables the
`transfer` method and requires the listen IP to be `127.0.0.1`.

### tui

```text
ckb-cli tui [-r URL] [-t HOST:PORT] [-i MILLISECONDS] [--theme-file FILE]
```

| Option | Effect |
| --- | --- |
| `-r`, `--rpc-url URL` | Select the node's HTTP RPC endpoint. Overrides the global URL for the monitor. |
| `-t`, `--tcp-url HOST:PORT` | Connect to the node's TCP listener for live and rejected transaction updates. |
| `-i`, `--refresh-interval MILLISECONDS` | Set the display refresh period, default 300 ms. |
| `--theme-file FILE` | Load a Cursive theme from a TOML file. |

## INTERACTIVE MODE

At `CKB>`, omit `ckb-cli`, e.g. `rpc get_tip_header`. Use `help` to list
commands available in this session, including active plugin commands. Run
`server`, `tui`, and `rpc subscribe` from the system shell.

| Command or option | Effect |
| --- | --- |
| `info` | Display the endpoint, network, chain tip, working directory, and current settings. |
| `config [--url URL] [--output-format FORMAT] [--color] [--debug] [--completion_style] [--edit_style]` | Apply and save the interactive settings. `--url` changes the endpoint. `--output-format` accepts `yaml` (the command default) or `json`. Supply the desired format when saving other changes. |
| `config --color`, `config --debug` | Toggle output highlighting or diagnostic output, respectively. |
| `config --completion_style`, `config --edit_style` | Toggle list/circular completion or Emacs/Vi key bindings, respectively. |
| `exit`, `quit` | End the session. Ctrl-D also exits. |

## ENVIRONMENT AND FILES

`API_URL` selects the node endpoint unless overridden with `--url`.
`CKB_CLI_HOME` selects the data directory, default `~/.ckb-cli`. Paths below
are relative to that directory.

| Path | Contents |
| --- | --- |
| `config` | JSON settings persisted by the interactive `config` command. |
| `history` | Interactive command history. |
| `env_vars` | Optional JSON object for prompt substitutions. For example, with `{"wallet":"ckt1..."}`, `wallet get-capacity --address ${wallet}` expands the saved value. Dot-separated keys can select nested values. |
| `keystore/` | Encrypted local account keys. |
| `plugins/` | Installed plugin executables. Inactive binaries are stored under `plugins/inactive/`. |

## EXAMPLES

List accounts as JSON without startup RPC checks.

```sh
ckb-cli --local-only --output-format json account list
```

Read the tip header and query capacity for an address on the same network.

```sh
ckb-cli --url http://127.0.0.1:8114 --output-format json rpc get_tip_header
ckb-cli wallet get-capacity --address "$ADDRESS"
```

Save a proof for a committed transaction and verify it against the node.

```sh
ckb-cli --output-format json rpc get_transaction_proof --tx-hash "$TX_HASH" > proof.json
ckb-cli rpc verify_transaction_proof --tx-proof-path proof.json
```

Create a local Molecule input template, then hash its serialized bytes.

```sh
ckb-cli --local-only molecule default --type Script --json-path script.json
ckb-cli --local-only molecule encode --type Script --json-path script.json --output-type hash
```

## EXIT STATUS

One-shot commands exit with 0 on success. Command processing errors print a
diagnostic to standard error and exit with 1. Read structured results from
standard output. Commands that only acknowledge success can write
`status: success` to standard error. For signature verification, inspect
`verify-ok` to determine whether the signature matched.

## SEE ALSO

[API server methods](docs/API-Server.md), [plugin interface](docs/Plugin.md)
